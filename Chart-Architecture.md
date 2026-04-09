# EVUI Chart 아키텍처 문서

## 1. 개요

EVUI Chart는 **Canvas 2D API** 기반의 Vue 3 차트 컴포넌트이다. 6가지 차트 타입을 지원하며, Mixin 패턴으로 플러그인을 조합하는 구조를 갖는다.

| 차트 타입 | 클래스 | 설명 |
|-----------|--------|------|
| Line | `element.line.js` | 선형 차트 (Bezier/linear 보간) |
| Bar | `element.bar.js` | 막대 차트 (수직/수평, 스택) |
| TimeBar | `element.bar.time.js` | 시간 기반 막대 차트 |
| Pie | `element.pie.js` | 원형/도넛 차트 |
| Scatter | `element.scatter.js` | 산점도 (실시간 모드 지원) |
| HeatMap | `element.heatmap.js` | 히트맵 |

**기술 스택**: Vue 3 Composition API, Canvas 2D, lodash-es, dayjs

---

## 2. 디렉토리 구조

```
src/components/chart/
├── index.js                    # Vue 플러그인 등록
├── Chart.vue                   # Vue 컴포넌트 (props, watchers, lifecycle)
├── ChartToolbar.vue            # 줌 툴바 UI
├── chart.core.js               # 코어 렌더링 엔진 (EvChart 클래스)
├── chartZoom.core.js           # 줌 기능
├── uses.js                     # Composables (useModel, useWrapper, useZoomModel)
│
├── element/                    # 차트 타입별 렌더러
│   ├── element.line.js         #   Line 시리즈
│   ├── element.bar.js          #   Bar 시리즈
│   ├── element.bar.time.js     #   TimeBar 시리즈
│   ├── element.pie.js          #   Pie 시리즈
│   ├── element.scatter.js      #   Scatter 시리즈
│   ├── element.heatmap.js      #   HeatMap 시리즈
│   └── element.tip.js          #   선택/최대값 표시 인디케이터
│
├── scale/                      # 축 스케일
│   ├── scale.js                #   Base Scale 클래스
│   ├── scale.linear.js         #   숫자 축 (1, 2, 5, 10 간격)
│   ├── scale.time.js           #   시간 축 (dayjs)
│   ├── scale.time.category.js  #   시간 카테고리 축
│   ├── scale.step.js           #   카테고리(이산) 축
│   └── scale.logarithmic.js    #   로그 축
│
├── model/                      # 데이터 처리
│   ├── index.js                #   Store + Series 내보내기
│   ├── model.store.js          #   데이터 정규화, min/max 계산
│   └── model.series.js         #   시리즈 인스턴스 생성 팩토리
│
├── plugins/                    # 부가 기능 모듈
│   ├── plugins.interaction.js  #   마우스 이벤트, hit detection
│   ├── plugins.legend.js       #   범례
│   ├── plugins.legend.gradient.js  # 히트맵용 그래디언트 범례
│   ├── plugins.tooltip.js      #   툴팁
│   ├── plugins.scrollbar.js    #   스크롤바
│   ├── plugins.title.js        #   타이틀
│   └── plugins.pie.js          #   파이/도넛 전용 렌더링
│
├── helpers/                    # 유틸리티
│   ├── helpers.canvas.js       #   좌표 변환, 도형 그리기
│   ├── helpers.util.js         #   색상 변환, 텍스트 측정
│   └── helpers.constant.js     #   기본 옵션, 색상 팔레트, 상수
│
└── style/
    └── chart.scss              # 차트 스타일
```

**관련 컴포넌트:**
- `src/components/chartGroup/` — 멀티 차트 동기화 (provide/inject)
- `src/components/chartBrush/` — 범위 선택 미니맵

---

## 3. 핵심 아키텍처

### 3.1 시스템 구성도

```mermaid
graph TB
    subgraph "Vue 레이어"
        CV[Chart.vue<br/>props, watchers, lifecycle]
        USES[uses.js<br/>useModel, useWrapper, useZoomModel]
    end

    subgraph "코어 엔진 (chart.core.js)"
        CORE[EvChart 클래스]
        CORE --> MODEL[Model<br/>Store + Series]
        CORE --> PLUGINS[Plugins<br/>Legend, Tooltip,<br/>Interaction, Scrollbar,<br/>Title, Pie]
        CORE --> TIP[Tip<br/>인디케이터]
    end

    subgraph "렌더링"
        SCALE[Scale 시스템<br/>Linear, Time, Step,<br/>Log, TimeCategory]
        ELEMENT[Element 시스템<br/>Line, Bar, Pie,<br/>Scatter, HeatMap]
        CANVAS[3중 캔버스<br/>buffer → display ← overlay]
    end

    CV --> USES
    CV -->|new EvChart| CORE
    CORE --> SCALE
    CORE --> ELEMENT
    SCALE --> CANVAS
    ELEMENT --> CANVAS
```

### 3.2 Mixin 패턴

EvChart 클래스는 상속 대신 `Object.assign()`으로 기능을 합성한다.

```javascript
// chart.core.js:27-37
class EvChart {
  constructor(target, data, options, listeners, ...) {
    // Model의 모든 메서드를 this에 합성
    Object.keys(Model).forEach((key) => Object.assign(this, Model[key]));

    // 브러시 모드가 아닐 때만 플러그인 합성
    if (!options.brush) {
      Object.assign(this, Tooltip);
      Object.assign(this, Interaction);
      Object.assign(this, Tip);
      Object.assign(this, Legend);
      Object.assign(this, Pie);
      Object.assign(this, Title);
      Object.assign(this, Scrollbar);
    }
  }
}
```

**왜 Mixin인가?**
- 브러시(미니맵) 모드에서는 인터랙션/툴팁이 불필요 → 조건부 합성으로 경량화
- 히트맵 + 그래디언트 범례처럼 조건부 조합이 자유로움
- 각 플러그인이 독립 모듈로 관리되어 수정 범위가 격리됨

---

## 4. 데이터 파이프라인

데이터가 Vue props에서 캔버스 픽셀로 변환되는 전체 흐름이다.

```mermaid
flowchart TD
    A["Vue Props<br/>(data, options)"] --> B["getNormalizedData()<br/>uses.js — 기본값 병합"]
    B --> C["createSeriesSet()<br/>model.series.js — 시리즈 인스턴스 생성"]
    C --> D["addGroupInfo()<br/>그룹/스택 정보 설정"]
    D --> E["createDataSet()<br/>model.store.js — 데이터 정규화"]
    E --> F["getStoreMinMax()<br/>축별 min/max 계산"]
    F --> G["createAxes()<br/>Scale 인스턴스 생성"]
    G --> H["drawChart()"]
    
    subgraph "drawChart() 내부"
        H --> H1["initScale() — DPI 스케일링"]
        H1 --> H2["getAxesRange() — 축 범위 계산"]
        H2 --> H3["calculateSteps() — 틱 간격 결정"]
        H3 --> H4["adjustXAndYAxisWidth() — 라벨 폭 보정"]
        H4 --> H5["drawAxis() — 축/격자 렌더링"]
        H5 --> H6["drawSeries() — 시리즈 렌더링"]
        H6 --> H7["drawTip() — 인디케이터"]
        H7 --> H8["displayCtx.drawImage(bufferCanvas)<br/>버퍼 → 화면 복사"]
    end
```

### 4.1 데이터 정규화 상세

`createDataSet()` (`model.store.js:13`)은 차트 타입별로 다르게 처리한다:

| 타입 | 처리 메서드 | 데이터 구조 |
|------|------------|------------|
| line, bar | `addSeriesDS()` / `addSeriesStackDS()` | `[{x, y, xp, yp, o, b}, ...]` |
| scatter | `addSeriesDSforScatter()` | `[{x, y}, ...]` |
| heatMap | `addSeriesDSForHeatMap()` | `[{x, y, value}, ...]` |
| pie | `createPieDataSet()` | `[{value, ratio}, ...]` |

각 시리즈는 `series.minMax`를 갖게 되며, 이후 `getStoreMinMax()`에서 전체 축별 min/max로 합산된다.

---

## 5. 캔버스 레이어 시스템

EvChart는 **3개의 캔버스**를 사용하여 성능과 인터랙션을 분리한다.

```
┌─────────────────────────────┐
│  overlayCanvas (z-index: 2) │  ← 마우스 이벤트 캡처, 선택 영역 표시
│  position: absolute         │
├─────────────────────────────┤
│  displayCanvas              │  ← 실제 화면에 보이는 최종 결과
│  display: block             │
└─────────────────────────────┘
   bufferCanvas (숨김)          ← 오프스크린에서 전체 렌더링 수행
```

**더블 버퍼링 원리:**

1. 모든 그리기(축, 시리즈, 격자)는 **bufferCanvas**에 수행
2. 렌더링 완료 후 `displayCtx.drawImage(bufferCanvas, 0, 0)`으로 한 번에 복사
3. 화면 깜빡임(flickering) 없이 부드러운 렌더링 보장

```javascript
// chart.core.js:326-328
if (this.bufferCanvas?.width > 1 && this.bufferCanvas?.height > 1) {
  this.displayCtx.drawImage(this.bufferCanvas, 0, 0);
}
```

**overlayCanvas의 역할:**
- 마우스 이벤트 리스너가 부착되는 캔버스
- 호버 인디케이터, 드래그 선택 영역 등 임시 그래픽 표시
- 메인 차트를 다시 그리지 않고 오버레이만 갱신 가능
- 브러시(미니맵) 모드에서는 생성하지 않음

**DPI 스케일링:**
```javascript
// chart.core.js:64
this.pixelRatio = window.devicePixelRatio || 1;
```
고해상도(Retina) 디스플레이에서 선명한 렌더링을 위해 캔버스 크기와 CSS 크기를 분리하여 `pixelRatio`만큼 확대 렌더링한다.

---

## 6. 라이프사이클

### 6.1 초기화 (Init)

```mermaid
sequenceDiagram
    participant CV as Chart.vue
    participant EC as EvChart
    participant M as Model
    participant S as Scale
    participant E as Element

    CV->>CV: onMounted()
    CV->>EC: new EvChart(target, data, options, ...)
    Note over EC: Object.assign()으로 플러그인 합성<br/>3중 캔버스 생성, DOM 구성

    CV->>EC: init()
    EC->>M: createSeriesSet() — 시리즈 인스턴스 생성
    EC->>M: createDataSet() — 데이터 정규화
    EC->>EC: getStoreMinMax() — min/max 계산
    EC->>EC: initRect() — 타이틀/범례 레이아웃
    EC->>S: createAxes('x'/'y') — Scale 인스턴스
    EC->>EC: drawChart()
    EC->>E: 각 시리즈.draw() — 캔버스 렌더링
    EC->>EC: createTooltipDOM()
    EC->>EC: createEventFunctions() — 이벤트 리스너
```

### 6.2 업데이트 (Update)

props 변경 시 `Chart.vue`의 `watch`가 감지하여 `evChart.update(updateInfo)`를 호출한다.

```javascript
// Chart.vue:184 — options 변경 시
evChart.update({
  updateSeries: false,
  updateSelTip: { update: false, keepDomain: false },
  updateLegend: isUpdateLegendType,
  updateTooltip: isUpdateTooltip,
});

// Chart.vue:217 — data 변경 시
evChart.update({
  updateSeries: isUpdateSeries,
  updateSelTip: { update: true, keepDomain: false },
  updateData: isUpdateData,
});
```

`update()` (`chart.core.js:929`)는 플래그에 따라 선택적으로 재구성한다:

| 플래그 | 동작 |
|--------|------|
| `updateSeries` | `seriesList` 초기화 → `createSeriesSet()` → 범례 갱신 |
| `updateData` | 그룹 정보 갱신 → `createDataSet()` → 범례 테이블 값 갱신 |
| `updateSelTip` | 선택 상태/팁 초기화 |
| `updateLegend` | 범례 강제 갱신 |
| `updateTooltip` | 툴팁 DOM 재생성 |
| `lightUpdate` | 데이터/범례 재구성 건너뛰기 (경량 업데이트) |

최종적으로 `render(hitInfo)` → `clear()` → `getChartRect()` → `drawChart(hitInfo)` 순서로 다시 그린다.

### 6.3 리사이즈 (Resize)

```javascript
// Chart.vue:388 — debounce된 리사이즈 핸들러
const onResize = debounce(() => {
  if (evChart && 'resize' in evChart) {
    evChart.resize();
  }
}, props.resizeTimeout);
```

`resize()` (`chart.core.js:1152`):
1. `clear()` — 3개 캔버스 모두 클리어
2. `bufferCtx.restore() / save()` — 컨텍스트 상태 리셋
3. `initRect()` — 타이틀/범례 레이아웃 재계산
4. `initScale()` + `getChartRect()` — 새 크기 반영
5. `drawChart()` — 다시 렌더링

### 6.4 소멸 (Destroy)

```javascript
// Chart.vue:349
onBeforeUnmount(() => {
  if (evChart && 'destroy' in evChart) {
    evChart.destroy();  // 이벤트 리스너, DOM 정리
  }
});
```

---

## 7. Scale 시스템

축(axis)을 담당하는 클래스 계층이다. `createAxes()` (`chart.core.js:555`)에서 옵션의 `type`에 따라 적절한 Scale을 생성한다.

### 7.1 클래스 계층

```
Scale (scale.js) — Base 클래스
├── LinearScale (scale.linear.js) — type: 'linear'
├── TimeScale (scale.time.js) — type: 'time'
├── TimeCategoryScale (scale.time.category.js) — type: 'time' + categoryMode
├── StepScale (scale.step.js) — type: 'step'
└── LogarithmicScale (scale.logarithmic.js) — type: 'log'
```

### 7.2 Scale 선택 로직

```javascript
// chart.core.js:562-578
return axes.map((axis) => {
  switch (axis.type) {
    case 'linear':  return new LinearScale(dir, axis, ctx, options);
    case 'time':
      if (axis.categoryMode) {
        return new TimeCategoryScale(dir, axis, ctx, labels, options);
      }
      return new TimeScale(dir, axis, ctx, options);
    case 'log':     return new LogarithmicScale(dir, axis, ctx);
    case 'step':    return new StepScale(dir, axis, ctx, labels, options);
  }
});
```

### 7.3 주요 메서드

| 메서드 | 위치 | 역할 |
|--------|------|------|
| `calculateScaleRange()` | `scale.js:71` | 데이터 min/max에서 축 범위 결정 (autoScaleRatio, startToZero 적용) |
| `calculateLabelRange()` | `scale.js:39` | 화면 크기 기준 표시 가능한 라벨 수 계산 |
| `calculateSteps()` | 각 서브클래스 | 범위를 interval로 나눠 틱 위치 결정 |
| `getInterval()` | 각 서브클래스 | "보기 좋은" 간격 계산 (Linear: 1,2,5,10 / Time: minute,hour,day 등) |
| `draw()` | `scale.js:265` | 축 선, 틱, 격자, 라벨, plotBand/plotLine 렌더링 |

---

## 8. Element 시스템

각 차트 타입의 실제 렌더링을 담당한다.

### 8.1 시리즈 생성 흐름

```
사용자 데이터의 series 객체
    ↓
createSeriesSet() (model.series.js:18)
    ↓ 각 시리즈의 type 확인
addSeries() (model.series.js:66)
    ↓ type에 따라 분기
new Line() / new Bar() / new Pie() / new Scatter() / new HeatMap() / new TimeBar()
```

### 8.2 공통 draw() 패턴

모든 Element 클래스는 `draw(param)` 메서드를 가지며, 동일한 파라미터를 받는다:

```javascript
draw(param) {
  const {
    ctx,              // bufferCtx — 오프스크린 캔버스 컨텍스트
    chartRect,        // {x1, x2, y1, y2, chartWidth, chartHeight}
    labelOffset,      // {left, right, top, bottom}
    axesSteps,        // [{graphMin, graphMax, interval, steps}, ...]
    selectLabel,      // 라벨 선택 정보
    selectSeries,     // 시리즈 선택 정보
    legendHitInfo,    // 범례 호버 정보 {sId}
    unSelectedOpacity,// 비선택 시리즈 투명도
    isBrush,          // 브러시 모드 여부
    displayOverflow,  // 영역 밖 표시 허용 여부
  } = param;
}
```

### 8.3 타입별 렌더링 요약

| 타입 | 핵심 Canvas API | 특징 |
|------|----------------|------|
| Line | `bezierCurveTo()` / `lineTo()` | 보간(linear/zero/none), 영역 채우기, 포인트 마커 |
| Bar | `fillRect()` | 스택, 겹침(overlapping), 수평, 둥근 모서리 |
| Pie | `Path2D` + `arc()` | 슬라이스 회전, 도넛 홀, 선버스트 |
| Scatter | `drawPoint()` | circle/rect/diamond 스타일, 실시간 스트리밍 |
| HeatMap | `fillRect()` + 색상 매핑 | 2D 그리드, 데이터 라벨, 색상 범위 |

### 8.4 drawSeries() 렌더링 순서

`chart.core.js:374-527`에서 차트 타입별 순서로 렌더링한다:

```
bar → line → pie → scatter → heatMap
```

각 타입 내에서 시리즈 목록(`seriesInfo.charts[type]`)을 순회하며 `series.draw()`를 호출한다.

---

## 9. Plugin 시스템

플러그인은 `Object.assign()`으로 EvChart에 합성되는 독립 모듈이다.

| 플러그인 | 파일 | 주요 메서드 |
|----------|------|------------|
| **Interaction** | `plugins.interaction.js` | `createEventFunctions()`, `onMouseMove()`, `onClick()`, `findHitItem()` |
| **Legend** | `plugins.legend.js` | `initLegend()`, `setLegendPosition()`, `updateLegend()` |
| **Tooltip** | `plugins.tooltip.js` | `createTooltipDOM()`, `setTooltipLayoutPosition()`, `drawTooltip()` |
| **Scrollbar** | `plugins.scrollbar.js` | `initScrollbar()`, `updateScrollbarPosition()` |
| **Title** | `plugins.title.js` | `initTitle()`, `showTitle()`, `hideTitle()` |
| **Pie** | `plugins.pie.js` | `drawPie()`, `drawSunburst()`, `drawDoughnutHole()` |
| **GradientLegend** | `plugins.legend.gradient.js` | 히트맵 전용 그래디언트 범례 |

### 9.1 Interaction 플러그인 상세

차트의 모든 마우스 이벤트를 처리하는 핵심 플러그인이다.

```
overlayCanvas
  ├── mousemove → onMouseMove() → findHitItem() → 툴팁/하이라이트 표시
  ├── click → onClick() → emit('click') → selectedItem/Label/Series 업데이트
  ├── dblclick → onDblClick() → emit('dbl-click')
  ├── mousedown/up → 드래그 선택 → emit('drag-select')
  └── mouseleave → 툴팁 숨김, 오버레이 클리어
```

`findHitItem()`은 마우스 좌표를 기반으로 가장 가까운 데이터 포인트를 찾아 반환한다.

---

## 10. Model 레이어

### 10.1 Store (`model.store.js`)

| 메서드 | 역할 |
|--------|------|
| `createDataSet(data, labels)` | 타입별 분기 → 정규화된 데이터 배열 생성 |
| `addSeriesDS(sData, label)` | 일반 시리즈 데이터 → `[{x, y, xp, yp, o, b}, ...]` |
| `addSeriesStackDS(sData, label, bsIds, stackIndex)` | 스택 시리즈 — base 값 누적 |
| `addSeriesDSforScatter(sData)` | scatter용 `[{x, y}, ...]` |
| `addSeriesDSForHeatMap(sData)` | heatmap용 |
| `createPieDataSet(data, seriesIDs)` | 파이 데이터 정규화 |
| `createRealTimeScatterDataSet(datas)` | 실시간 scatter — circular buffer 관리 |
| `getStoreMinMax()` | 전체 축별 min/max 합산 |
| `getSeriesMinMax(data, passingValue)` | 개별 시리즈 min/max |

### 10.2 Series (`model.series.js`)

시리즈 인스턴스를 생성하는 팩토리이다.

| 메서드 | 역할 |
|--------|------|
| `createSeriesSet(series, type, horizontal, groups)` | 전체 시리즈 순회 → `addSeries()` 호출 |
| `addSeries({type, id, opt, index, isHorizontal})` | 타입별 Element 클래스 인스턴스 반환 |
| `getOverlappingSeriesKeys(series, defaultType, groups)` | overlapping 모드 시 렌더링 순서 조정 |

---

## 11. 사용자 인터랙션 흐름

### 11.1 클릭으로 데이터 선택

```
사용자가 차트 클릭
  ↓
overlayCanvas의 click 이벤트
  ↓
plugins.interaction.js — onClick()
  ↓
findHitItem({x, y}) — 가장 가까운 데이터 포인트 탐색
  ↓
eventListeners.click(hitInfo)  ← uses.js에서 정의
  ↓
emit('update:selectedItem', {seriesID, dataIndex})
  ↓
부모 컴포넌트가 selectedItem prop 갱신
  ↓
Chart.vue watch → evChart.selectItemByData()
  ↓
evChart.update() → render() — 선택 상태 반영하여 다시 렌더링
```

### 11.2 3가지 선택 모드

| 모드 | 옵션 | 단위 |
|------|------|------|
| selectItem | `options.selectItem` | 개별 데이터 포인트 |
| selectLabel | `options.selectLabel` | 라벨(X축 인덱스) 단위 |
| selectSeries | `options.selectSeries` | 시리즈 전체 |

---

## 12. 관련 컴포넌트

### 12.1 ChartGroup (`src/components/chartGroup/`)

여러 EvChart를 묶어 인터랙션을 동기화하는 컨테이너이다.

**provide/inject로 공유하는 상태:**

| inject 키 | 타입 | 용도 |
|-----------|------|------|
| `isChartGroup` | Boolean | 그룹 소속 여부 |
| `groupSelectedLabel` | Ref | 그룹 전체 선택 라벨 동기화 |
| `groupHoveredLabel` | Ref | 그룹 전체 호버 동기화 |
| `brushSeries` | Object | 브러시 시리즈 정보 |
| `brushIdx` | Object | `{start, end}` 브러시 범위 |
| `evChartPropsInGroup` | Ref<Array> | 그룹 내 차트 props 수집 |

### 12.2 ChartBrush (`src/components/chartBrush/`)

전체 데이터의 미니맵을 표시하고, 드래그로 줌 범위를 선택한다.

- EvChart를 `brush: true` 옵션으로 생성 (플러그인 미합성 → 경량)
- 드래그 핸들로 `brushIdx.start / end`를 변경
- ChartGroup을 통해 메인 차트에 줌 범위 전달

---

## 13. 파일별 요약

| 파일 | 줄 수 | 역할 |
|------|------|------|
| `chart.core.js` | ~1473 | 코어 엔진 — 초기화, 렌더 사이클, 축/시리즈 관리 |
| `Chart.vue` | ~417 | Vue 레이어 — props, watchers, lifecycle hooks |
| `uses.js` | ~717 | Composables — 이벤트 리스너, 줌 모델, 래퍼 스타일 |
| `plugins/plugins.interaction.js` | ~1699 | 마우스 이벤트, hit detection, 드래그 선택 |
| `plugins/plugins.legend.js` | ~1617 | 범례 DOM 생성, 위치 배치, 클릭 토글 |
| `plugins/plugins.tooltip.js` | ~1107 | 툴팁 DOM, 포지셔닝, 커스텀 포맷터 |
| `scale/scale.js` | ~993 | Base Scale — 범위/스텝 계산, 축 렌더링 |
| `element/element.heatmap.js` | ~770 | 히트맵 렌더링, 색상 매핑 |
| `plugins/plugins.scrollbar.js` | ~755 | 스크롤바 UI, 스크롤 이벤트 |
| `element/element.tip.js` | ~719 | 선택/최대값 인디케이터 |
| `element/element.bar.js` | ~703 | 막대 차트 렌더링 |
| `element/element.line.js` | ~651 | 선형 차트 렌더링 |
| `plugins/plugins.legend.gradient.js` | ~611 | 히트맵 그래디언트 범례 |
| `scale/scale.step.js` | ~521 | 카테고리 축 |
| `scale/scale.linear.js` | ~498 | 숫자 축 |
| `chartZoom.core.js` | ~400 | 줌 기능 |
| `element/element.scatter.js` | ~391 | 산점도 렌더링 |
| `scale/scale.time.category.js` | ~345 | 시간 카테고리 축 |
| `plugins/plugins.pie.js` | ~260 | 파이/도넛/선버스트 렌더링 |
| `element/element.pie.js` | ~192 | 파이 시리즈 클래스 |
| `scale/scale.time.js` | ~170 | 시간 축 |
| `element/element.bar.time.js` | ~169 | 시간 막대 시리즈 |
| `scale/scale.logarithmic.js` | ~135 | 로그 축 |
| `plugins/plugins.title.js` | ~61 | 타이틀 |

---

## 14. 설계 결정 사항

### Mixin vs 상속
- 조건부 기능 합성이 필요하기 때문에 Mixin 채택
- `brush: true`일 때 인터랙션 플러그인을 제외하여 경량 차트 생성
- 단점: `this`에 모든 메서드가 평면적으로 합쳐져 네임 충돌 가능성

### 더블 버퍼링 (buffer → display)
- 매 프레임 buffer에 그린 뒤 display로 한 번에 복사
- 렌더링 중 화면 깜빡임 방지
- overlay 캔버스로 인터랙션 그래픽 분리 → 메인 차트 재렌더링 없이 오버레이만 갱신

### 정규화 후 렌더링
- 데이터를 먼저 `{x, y, xp, yp, o, b}` 형태로 정규화
- 렌더링 시점에는 이미 정규화된 데이터만 참조
- 데이터 변환과 렌더링 로직이 분리되어 각각 독립적으로 테스트 가능

### Composable 분리 (uses.js)
- `useModel()`: 데이터 정규화 + 이벤트 리스너 매핑
- `useWrapper()`: DOM 크기 관리
- `useZoomModel()`: 줌 상태 관리
- Vue 반응성과 Canvas 명령형 코드 사이의 다리 역할

---

## 15. 부록: FAQ

### 새로운 차트 타입을 추가하려면?

1. `element/element.{type}.js` 생성 — `draw(param)` 메서드 구현
2. `model/model.series.js`의 `addSeries()`에 분기 추가
3. `model/model.store.js`의 `createDataSet()`에 데이터 정규화 로직 추가
4. `seriesInfo.charts`에 새 타입 키 추가 (`chart.core.js:92`)
5. `chart.core.js`의 `drawSeries()`에 렌더링 분기 추가

### 새로운 플러그인을 추가하려면?

1. `plugins/plugins.{name}.js` 생성 — 메서드들을 객체로 export
2. `chart.core.js` 상단에서 import
3. 생성자에서 `Object.assign(this, NewPlugin)` 추가
4. `init()` 또는 `drawChart()`에서 적절한 시점에 호출

### 차트가 다시 그려지는 경우는?

- `props.data` 변경 → `watch` → `update({updateData: true})` → `render()`
- `props.options` 변경 → `watch` → `update({...})` → `render()`
- 브라우저 리사이즈 → `onResize` (debounced) → `resize()`
- 범례 클릭 → `toggleSeries()` → `update({updateSeries: true})`
- 사용자 인터랙션 → `onClick()` → `update()` → `render(hitInfo)`

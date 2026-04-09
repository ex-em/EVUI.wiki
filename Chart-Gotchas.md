# Chart Gotchas & Tips

EVUI Chart를 사용하면서 자주 헤매는 함정과 팁을 모아둔 문서입니다.

---

## 1. syncHover indicator 위치 불일치 (time축 + categoryMode)

### 증상

ChartGroup에서 `syncHover`를 사용할 때, synced indicator의 위치가 실제 data point와 어긋난다.

### 원인

- EVUI line 차트는 data point를 `graphMin`/`graphMax` 기준 **시간 비례**로 배치한다.
- 그런데 `categoryMode: true`일 때 syncHover의 synced indicator는 **균등 분배**(`(index + 0.5) / count`)로 위치를 계산한다.
- 이 두 방식의 차이로 인해 위치가 불일치한다.

### 해결

time축 line 차트에서 syncHover를 사용할 때는 `categoryMode`를 사용하지 않는다.

---

## 2. categoryMode는 Bar + time축 조합에서 사용

`categoryMode: true`는 **Bar 차트를 time축에 표시할 때** 사용을 권장합니다.

Line 차트에서는 시간 비례 배치가 기본이므로 `categoryMode`를 켜면 위 1번과 같은 부작용이 발생할 수 있습니다.

---

## 3. time축 라벨이 너무 촘촘할 때

### 증상

time축의 라벨(날짜/시간)이 겹치거나 너무 빽빽하게 표시된다.

### 해결

`labelStyle`에 `padding` 값을 부여하면 라벨 간격을 조절할 수 있습니다.

```js
options: {
  axesX: [{
    type: 'time',
    labelStyle: {
      padding: 20, // 라벨 간 여백 확보
    },
  }],
}
```

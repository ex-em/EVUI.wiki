## Chart Spec

### 1. Input Data Structure  
```javascript
// Data Form example
var chartData = {
    series: {
        'series1': { name: 'series#1', show: true, type: 'line', ...},
        'series2': { name: 'series#2', show: true, type: 'line', ...},
    },
    groups: [
        ['series1', 'series2'],
    ],
    data: [
        ['x', '2018/01', '2018/02', '2018/03', '2018/04', '2018/05'],
        ['series1', 100, 200, 300, 400, 500],
        ['series2', 200, 100, 250, 300, 400],
    ],
}
```
- Data 추가 방법  
  - Vue 객체 생성 시 Insert
   ````html
   <template>
       <chart
           ref="defaultChart"
           :data="defaultData"
           :options="defaultOptions"
       />  
   </template>
   <script>
       export default {
           component: { chart },
           data() {
               return {
                   defaultData: {
                       series: {
                           series1: { name: 'series#1', show: true, ... }
                           series2: { name: 'series#2', show: true, ... }
                       },
                       data: [
                           ['x',
                           '2018/01/01 00:00:00', '2018/01/01 00:01:00',
                           '2018/01/01 00:02:00', '2018/01/01 04:00:00',
                           ],
                           ['series1', 100, 200, 300, 400],
                           ['series2', 100, 200, 300, 400],
                       ]
                   }
               };
           },
       }
   </script>
   ````
  - Vue Component 생성 후 store 함수 이용
   ````html
   <template>
       <chart
           ref="defaultChart"
           :data="defaultData"
           :options="defaultOptions"
       />  
   </template>
   <script>
       export default {
           component: { chart },
           data() {
                return {
                    defaultData: {
                        series: {},
                        data: []
                    }
                };
           },
           mounted: {
                // method1. set data 입력
                this.addSeries();
                this.addDataSet();
                // method2. data 입력
                this.addData();
           },
           methods: {
                addSeries() {
                     const store = this.$refs.defaultChart.chart.store;
                     store.addSeries('series1', { name: 'series#1', show: true, ... });
                     store.addSeries('series2', { name: 'series#2', show: true, ...  });
                }
                addDataSet() {
                     const store = this.$refs.defaultChart.chart.store;
                     const axis = [
                         '2018/01/01 00:00:00', '2018/01/01 00:01:00',
                         '2018/01/01 00:02:00', '2018/01/01 04:00:00',
                     ];
                     store.addAxisDataSet('x', axis);
                     store.addGraphDataSet('series1', [100, 200, 300, 400, 500]);
                }
                addData() {
                    const store = this.$refs.defaultChart.chart.store;

                    store.addAxisData('x', '2018/01/01 00:00:00', 0);
                    store.addAxisData('x', '2018/01/01 00:01:00', 0);
                    store.addAxisData('x', '2018/01/01 00:02:00', 0);
                    store.addAxisData('x', '2018/01/01 00:03:00', 0);

                    store.addGraphData('series1', '2018/01/01 00:00:00', 100);
                    store.addGraphData('series1', '2018/01/01 00:01:00', 200);
                    store.addGraphData('series1', '2018/01/01 00:02:00', 300);
                    store.addGraphData('series1', '2018/01/01 00:03:00', 400);
                }
           }
       }
   </script>
   ````
### 2. Chart Axis
- labelType
    - time: 'fix','auto','step' scaleType 사용 가능
    - category: 'step' 사용 가능
    - linear: 'fix', 'auto' scaleType 사용 가능
- scaleType
    - auto:  
        range props가 있더라도 무시.  
        nice algorithm을 이용하여 max를 계산.  
        labelType이 'linear'인 경우 
        autoScaleRatio값의 유무에 따라 nice algorithm 처리.
    - fix: range props를 검색 or axis data의 min, max를 계산하여 interval에 따라 N분할.
    - step: label이 category일 경우에만 사용. axis data를 참조.
- position: 'top','right','bottom','left' 선택 (미완성))
- autoScaleRatio: 0.1 ~ 0.9
- showGrid: X Axis와 Y Axis에 따라 Grid Layout Line을 그린다.
- axisLineColor: Axis Line의 색상
- gridLineColor: Grid Line의 색상
- tickFormat: moment에서 제공하는 format 이용
- range: Axis의 min/max value [min, max] range prop 사용 시 data의 x축은 생략 가능
- labelStyle: label font style { fontSize, color, fontFamily }
- interval: labelType - 'fix', scaleType - 'time'일 경우 사용 (constant - TIME_INTERVALS 참고)
- isSetMinZero: minValue를 0부터 시작함 (labelType이 linear의 경우 처리 가능), stacked chart 시 true 필요.

### 2.1 Axis Using Example
- Fix Axis
    ```javascript
    // example 1. fix-time axis
    // scale이 fix일 경우 interval 필수.
    // label이 time일 경우 tickFormat 필수.
    var axisX = {
        scaleType: 'fix',
        labelType: 'time',        
        interval: 'minute', // (require)
        range: ['2018/01/01 00:00:00', '2018/01/01 00:03:00'], // (optionable)
        tickFormat: 'HH:mm:ss', // (require)
    };
    ```
    ```javascript
    // example2. fix-linear axis
    var axisY = {
        scaleType: 'fix',
        labelType: 'linear',        
        interval: 100, // (require)
        range: [0, 500], // (optionable)
        autoScaleRatio: 0.1, // (optionable)
    };
    ```
- Auto Axis
    ```javascript
    // example1. auto-time axis
    // axis data의 min, max를 추출한 후 nice algorithm을 이용하여 최대값을 변경 (최소값은 min)
    var axisX = {
        sacleType: 'auto',
        labelType: 'time',
        tickFormat: 'HH:mm:ss',
    };
    ```
    ```javascript
    // exmale2. auto-linear axis 
    var axisY = {
        scaleType: 'auto',
        labelType: 'linear',
        autoScaleRatio: 0.1, // (optionable)
    };
    ```
- Step Axis
    ```javascript
    // example1. step-time
    var axisX = {
        scaleType: 'step',
        labelType: 'time',
    };
    ```
    ```javascript
    // example2. step-linear
    var axisX = {
        scaleType: 'step',
        labelType: 'linear',
    };
    ```
    ```javascript
    // example3. step-category
    // bar chart에서 사용
    var axisX = {
        scaleType: 'step',
        labelType: 'category',
    };
    ```

### 3. Series
- Common Props

    | Props Name | DataType | Description | default |
    | ---------- | -------- | ----------- | ------- |
    | name       | string   | Series Name | uid     |
    | color      | string   | Series Color (HexCode) | default color set |
    | show       | boolean  | Series Show/Hide | true |
    | highlight  | boolean  | Series Mouse Over시 Highlight 유무 | true |

- Line Chart (Extended Properties)

    | Props Name | DataType | Description | default |
    | ---------- | -------- | ----------- | ------- |
    | point      | boolean  | Line Data Point 표현 유무 | false |
    | pointSize  | number   | Line Data Point Size | 4 |
    | pointFill  | string   | Point 내부 Color값 | default color set |
    | pointStyle | string   | 'circle', 'triangle', 'rect',  'rectRounded', 'rectRot', <br> 'cross', 'crossRot', 'star', 'line', 'dash' | 'circle'
    | lineWidth  | number   | Stroke Width | 2 |
    | fill       | boolean  | Chart의 Line 및 영역을 채운다. | false |
    | fillColor  | string   | Chart Area의 Color | default color set |
    | fillOpacity | number  | Chart Area의 Color 투명도 (0.0 ~ 1.0) | 0.4 |

- Scatter Chart (Extended Properties)

    | Props Name | DataType | Description | default |
    | ---------- | -------- | ----------- | ------- |
    | point      | boolean  | Line Data Point 표현 유무 | true |
    | pointSize  | number   | Line Data Point Size | 4 |
    | pointFill  | string   | Point 내부 Color값 | default color set |
    | pointStyle | string   | 'circle', 'triangle', 'rect', 'rectRounded', 'rectRot', <br> 'cross', 'crossRot', 'star', 'line', 'dash' | 'circle'
    | lineWidth  | number   | Stroke Width | 2 |

### 5. Chart Options
- Primitive Type Properties

    | Props Name | DataType | Description | default |
    | ---------- | -------- | ----------- | ------- |
    | type       | string   | Legend 표시 유무 | true |
    | width      | string/number   | %, px, number 처리 가능 | '100%' |
    | height     | string/number   | %, px, number 처리 가능 | '100%' |
    | itemHighlight | boolean | Chart Graph의 Item Highlight | true |
    | seriesHighlight | boolean | Chart Legend Mouse over 시 Series Highlight | true |
    | horizontal | boolean | Bar Chart의 Horizontal 여부 | false |
    | thickness | number | 0.0 ~ 1.0 Bar Chart 막대의 넓이 | 1 |
    | bufferSize | number | 차트의 전체 데이터 갯수 | null |
    | padding    | number/object | Chart Padding | { top: 5, left: 5, right: 5, bottom: 5 } or 5 |

- Object Type Properties
  - Legend

    | Props Name | DataType | Description | default |
    | ---------- | -------- | ----------- | ------- |
    | show       | boolean  | Legend 표시 유무 | true |
    | position   | string   | 'top', 'left', 'right', 'bottom' | 'right' |
    | color      | string   | Legend Text Color (Active) | '#000' |
    | inactive   | string | Legend Text Color (Inactive) | '#aaa' |

  - title

    | Props Name | DataType | Description | default |
    | ---------- | -------- | ----------- | ------- |
    | show       | boolean  | Title 표시 유무 | false |
    | height     | number   | Title Height | 40 |
    | text       | string   | Title Text Value | '' |
    | style      | object   | fontSize: number <br> color: hexCode <br> fontFamily: string | { <br> fontSize: 15 <br> color: '#000' <br> fontFamily: 'Droid Sans' <br>} |


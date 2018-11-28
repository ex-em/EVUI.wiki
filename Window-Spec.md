
# Window Spec

 > - icon 과 text 는 slot 으로 처리
 > - 직접 버튼의 style 조절 가능

## Props

  |      이름      |        타입       | 디폴트 |           설명          |               종류                    |
  |--------------- |----------------- | ------ | ----------------------- | -------------------------------------- |
  | name           | String           | ''     | 식별을 위한 이름 | '' |
  | width          | [String, Number] | 250    | width | '' |
  | height         | [String, Number] | 250    | height | '' |
  | minWidth       | [String, Number] | 150    | 최소 width | '' |
  | minHeight      | [String, Number] | 150    | 최소 height | '' |
  | clsType        | String           | 'rtm'  | 해당하는 class 추가 | '', 'rtm', 'pa', 'config' |
  | title          | String           | ''     | header 의 title | '' |
  | content        | String           | ''     | body 의 component 태그 is 속성으로 들어갈 내용 | |
  | bodyProps      | Object           | null   | body 의 component 태그 v-bind 될 내용 | '' |
  | initCenterBase | String           | 'body' | window 를 띄울 때의 center 기준을 body 로 할 것인지 window 를 품고 있는 parent 로 할 것인지 선택 | 'body', 'parent' |
  | closeType      | String           | 'hide' | close 시, 어떻게 처리할 것인지 선택 | 'destroy', 'hide' |
  | hidden         | Boolean          | false  | 숨김 여부 | '' |
  | resizeable     | Boolean          | true   | window 크기 변경 가능 여부 | '' |


## Event
 - onmousemove
>#### 이동 및 크기 조정 진행 중일 때의 마우스 이동 감지

 | 파라미터 |  타입  | 설명 |
 | ------- | ------ | ---- |
 | event   | Object | Event object |
 
 - onmouseup
>#### 이동 및 크기 조정 진행이 끝나고 마우스 클릭을 풀었을 때 호출

 - onmouseout
>#### 마우스가 window 밖으로 벗어날 때 호출

 - onheaderdblclick
>#### header 를 더블 클릭 시 호출

 - resize
>#### header 를 더블 클릭 시 호출

 | 파라미터 | 설명 |
 | ------- | ---- |
 | positionInfo | |

 - onbeforeclose

 - eventInfo.name, eventInfo.payload


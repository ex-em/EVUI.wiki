 > body 의 component 는 slot 으로 처리

## Props

  |    이름    |        타입       | 디폴트 |  종류 |           설명          |
  |----------- |----------------- | ------ | ----- | ---------------------- |
  | width      | [String, Number] | 250    |  | |
  | height     | [String, Number] | 250    |  | |
  | minWidth   | [String, Number] | 150    |  | 최소 width |
  | minHeight  | [String, Number] | 150    |  | 최소 height |
  | title      | String           | ''     |  | header 의 title |
  | closeType  | String           | 'hide' | 'destroy', 'hide' | close 시, <br> 어떻게 처리할 것인지 선택 |
  | resizeable | Boolean          | true   |  | window 크기 변경 가능 여부 |


## Event
 - onmousemove( event )
>#### 이동 및 크기 조정 진행 중일 때의 마우스 이동 감지

                         | 파라미터 |  타입  | 설명 |
                         | ------- | ------ | ---- |
                         | event   | Object | Event object |
 
 - onmouseup( event )
>#### 이동 및 크기 조정 진행이 끝나고 마우스 클릭을 풀었을 때 호출

 | 파라미터 |  타입  | 설명 |
 | ------- | ------ | ---- |
 | event   | Object | Event object |

 - onmouseout( event )
>#### 마우스가 window 밖으로 벗어날 때 호출

 | 파라미터 |  타입  | 설명 |
 | ------- | ------ | ---- |
 | event   | Object | Event object |

 - onheaderdblclick( event )
>#### header 를 더블 클릭 시 호출

 | 파라미터 |  타입  | 설명 |
 | ------- | ------ | ---- |
 | event   | Object | Event object |

 - resize( event, positionInfo )
>#### header 를 더블 클릭 시 호출

 |   파라미터    |  타입  | 설명 |
 | ------------ | ------ | ---- |
 | event        | Object | Event object      |
 | positionInfo | Object | Position 관련 정보 |

 - onbeforeclose
>#### close 가 실행되기 전 호출

 | 파라미터 |  타입  | 설명 |
 | ------- | ------ | ---- |
 | this    | Object | window scope |

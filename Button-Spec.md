
# Button Spec

>### Desc
 - icon 과 text 는 slot 으로 처리
 - 직접 버튼의 style 조절 가능

>### Props
  |    이름     |  타입    |   디폴트  |          설명            |                    종류                           |
  | ----------- | ------- | --------- | ----------------------- | ------------------------------------------------- |
  | html-type &emsp;&emsp;&emsp; | String  | 'button'  | html 의 button 기본 타입 &emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | 'button', 'submit', 'reset'                |
  | type        | String  | 'default' | 타입 설정                | 'default', 'primary', 'ghost', 'dashed', 'text'   |
  | size        | String  | 'medium'  | 크기 설정                | 'small', 'medium', 'large'                        |
  | shape       | String  | 'square'  | 모양 설정                | 'square', 'radius', 'circle'                      |
  | disabled    | Boolean | false     | 비활성화                 | true, false                                       |

>### Event
 | 이름  | 파라미터 | 설명 |
 | ----- | ------- | ---- |
 | click | event   | 버튼 클릭 시 호출 |
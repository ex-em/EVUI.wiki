
# Button Spec

>### Desc
 - icon 과 text 는 slot 으로 처리
 - 직접 버튼의 style 조절 가능

>### Props
  |    이름     |   디폴트   |  타입   |          설명            |                    종류                           |
  |------------ |-----------|---------|-------------------------|---------------------------------------------------|
  | html-type   | 'button'  | String  | html 의 button 기본 타입 | 'button', 'submit', 'reset'                       |
  | type        | 'default' | String  | 타입 설정                | 'default', 'primary', 'ghost', 'dashed', 'text'   |
  | size        | 'medium'  | String  | 크기 설정                | 'small', 'medium', 'large'                        |
  | shape       | 'square'  | String  | 모양 설정                | 'square', 'radius', 'circle'                      |
  | disabled    | false     | Boolean | 비활성화                 | true, false                                       |

>### Event
 | 이름 | 파라미터 | 설명 |
 | ---- | ------- | ---- |
 | click | event | 버튼 클릭 시 호출 |
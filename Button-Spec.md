Button Spec
=============================

### 1. Props

    | Props Name | DataType | Description | default |
    | ---------- | -------- | ----------- | ------- |
    | name       | string   | Series Name | uid     |
    | color      | string   | Series Color (HexCode) | default color set |
    | show       | boolean  | Series Show/Hide | true |
    | highlight  | boolean  | Series Mouse Over시 Highlight 유무 | true |


    |    이름   |   디폴트   |  타입   |           설명           |                      종류                         |
    |-----------|-----------|---------|-------------------------|---------------------------------------------------|
    | type      | 'default' | String  | 타입 설정                | 'default', 'primary', 'ghost', 'dashed', 'text'   |
    | html-type | 'button'  | String  | html 의 button 기본 타입 | 'button', 'submit', 'reset'                       |
    | size      | 'normal'  | String  | 크기 설정                | 'small', 'normal', 'large'                        |
    | shape     | ''        | String  | 모양 설정                | '', 'circle'                                      |
    | disabled  | false     | Boolean | 비활성화                 | true, false                                       |
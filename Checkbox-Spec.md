
>### Desc
 - 태그는 &lt;ev-checkbox&gt;(이하 <체크박스>), &lt;ev-checkbox-group&gt;(이하 <체크박스그룹>)으로 정의

```
<ev-checkbox-group>
  <ev-checkbox/>
  <ev-checkbox/>
  <ev-checkbox/>
</ev-checkbox-group>
```

 - <체크박스그룹>과 <체크박스> 태그는 부모-자식 관계로 사용해야 함
 - <체크박스그룹>.vue파일에서 <슬롯>을 사용하여 <체크박스>태그가 안에 들어가는 로직

>### Props
>> <체크박스그룹>

  |    이름     |   디폴트   |  타입   |          설명            |                    종류                           |
  |------------ |-----------|---------|-------------------------|---------------------------------------------------|
  | v-model     |           | Array   | <체크박스그룹>에서 최초 선택되는 <체크박스> id 입력, 해당 값은 바인딩되어 동적으로 변함 | <체크박스> 변수 : id |
>> <체크박스>

  |    이름     |   디폴트   |  타입   |          설명            |                    종류                           |
  |------------ |-----------|---------|-------------------------|---------------------------------------------------|
  | id          |           | String  | HTML element id (required)    |  |
  | label       |           | String  | HTML element label (required) |  |
  | groupName   |           | String  | HTML element name             |  |
  | checked     |   false   | Boolean | 체크 유무, <체크박스그룹> v-model 값이 현재 <체크박스> :id 값과 일치할 경우 true |  |

>### Event
>> <체크박스그룹>

 | 이름 | 파라미터 | 설명 |
 | ---- | ------- | ---- |
 | changeEvent | event | <체크박스그룹> 내 <체크박스> 변화 이벤트 감지 |
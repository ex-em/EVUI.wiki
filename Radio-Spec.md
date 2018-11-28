
>### Desc
 - 태그는 &lt;ev-radio&gt;(이하 <라디오>), &lt;ev-radio-group&gt;(이하 <라디오그룹>)으로 정의

```
<ev-radio-group>
  <ev-radio/>
  <ev-radio/>
  <ev-radio/>
</ev-radio-group>
```

 - <라디오그룹>과 <라디오> 태그는 부모-자식 관계로 사용해야 함
 - <라디오그룹>.vue파일에서 <슬롯>을 사용하여 <라디오>태그가 안에 들어가는 로직

>### Props
>> <라디오그룹>

  |    이름     |   디폴트   |  타입   |          설명            |                    종류                           |
  |------------ |-----------|---------|-------------------------|---------------------------------------------------|
  | v-model     |           | String  | <라디오그룹>에서 최초 선택되는 <라디오> id 입력, 해당 값은 바인딩되어 동적으로 변함 | <라디오> 변수 : id |
>> <라디오>

  |    이름     |   디폴트   |  타입   |          설명            |                    종류                           |
  |------------ |-----------|---------|-------------------------|---------------------------------------------------|
  | id          |           | String  | HTML element id (required)    |  |
  | label       |           | String  | HTML element label (required) |  |
  | groupName   |           | String  | HTML element name             |  |
  | disabled    |   false   | Boolean | 사용불가 유무                  |  |
  | checked     |   false   | Boolean | 체크 유무, <라디오그룹> v-model 값이 현재 <라디오> :id 값과 일치할 경우 true |  |

>### Event
>> <라디오그룹>

 | 이름 | 파라미터 | 설명 |
 | ---- | ------- | ---- |
 | changeEvent | event | <라디오그룹> 내 <라디오> 변화 이벤트 감지 |
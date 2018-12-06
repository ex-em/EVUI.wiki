# API
## Props
| Property | Description | Type | Default |
| -------- | ----------- | ---- | ------- |
| v-model | list of tab. <br/> Use v-model to enable a two-way binding. | Array | - |
| active-tab-value | Activates the name of the tab panel | String | first tab |
| use-tab-moving | Whether to use the tab moving. | Boolean | false |
| min-tab-width | minimum width of tab. Unit is px. | Number | 100 |
## Events
| Event Name | Description | Return Value |
| ---------- | ----------- | ------------ |
| change-tab | Emitted when tab is changed. | arg[0] - before change value of tab <br/> arg[1] - after change value of tab |
## Tab-Panel Props
| Property | Description | Type | Default |
| -------- | ----------- | ---- | ------- |
| title | text of tab | Boolean | false |
| value | the name of the tab panel being activated | String | - |
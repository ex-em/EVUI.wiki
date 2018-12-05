# API
## Props
| Property | Description | Type | Default |
| -------- | ----------- | ---- | ------- |
| value | Activates the name of the tab panel. <br/> Use v-model to enable a two-way binding. | String | first tab |
| use-tab-moving | Whether to use the tab moving. | Boolean | false |
| min-tab-width | minimum width of tab. Unit is px. | Number | 100 |
## Events
| Event Name | Description | Return Value |
| ---------- | ----------- | ------------ |
| change-tab | Emitted when tab is changed. | arg[0] - before change value of tab <br/> arg[1] - after change value of tab |
| remove-tab | Emitted when tab is removed. | value of tab
## Tab-Panel Props
| Property | Description | Type | Default |
| -------- | ----------- | ---- | ------- |
| title | text of tab | Boolean | false |
| value | the name of the tab panel being activated | String | - |
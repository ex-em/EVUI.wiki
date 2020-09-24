
### 1. 표기법
 - #### kebab-case : tag, $on, $emit
 - #### camelCase : 변수명, 함수명
 - #### PascalCase : vue파일명, components: {} 내부 객체의 키

```
ex 1)

<window @before-close="beforeClose"/>
```

```
ex 2)

this.$emit('before-close', e)
```

```
ex 3)

<ev-select> ... </ev-select>
```

```
ex 4)

import MarkdownView from '../../MarkdownView';

export default {
  components: {
    MarkdownView,
  }
}
```

### 2. 이벤트함수 앞에 on 을 붙이지 않는다.

<br><br>
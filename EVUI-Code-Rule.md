
#### 1. 맨 앞에 on 을 붙이지 않는다.

#### 2. Kebab Case 로 통일 ( tag, $on, $emit )
```
ex 1)

<window @before-close=".."/>
```

```
ex 2)

this.$emit('beforeClose')
```
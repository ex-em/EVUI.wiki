
#### 1. 맨 앞에 on 을 붙이지 않는다.

#### 2. Kebab Case 사용 ( tag )
```
ex)

<window @before-close=".."/>
```

#### 3. Camel Case 사용 ( $on, $emit )
```
ex)

this.$emit('beforeClose')
```
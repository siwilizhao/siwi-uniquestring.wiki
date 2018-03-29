生成指定长度的随机字符串

# Example

```js
const uniqueString = require('siwi-uniquestring')

class Example {
    constructor() {
        this.init()
    }

    async init() {
        const str = await uniqueString.random(32)
        console.log(str)
    }
}

module.exports = new Example()
```

> 89c1fe8cb987d41140f254a296f4ab59
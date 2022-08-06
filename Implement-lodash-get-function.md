Lodash `get`

`_.get(object, path, [defaultValue])`

```js
function myGet(obj, path, defaultValue) {
  const pathArray = typeof path === 'string' ? path.split('.') : path
  
  while (pathArray.length) {
    obj = obj[pathArray[0]]
    if (!obj) {
      return defaultValue
    }
    pathArray.shift()    
  }
  
  return obj
}

const myObj = {
  a: {
    b: {
      c: 'hello'
    }
  }
}

// Usage
myGet(myObj, 'a.b.c', 'nope') // 'hello'
```
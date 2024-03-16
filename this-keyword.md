I always forget what `this` keyword points to so here's a note for me.

## With regular functions
The value of the `this` keyword is the object on which the function is __invoked__.

```js
function logThis() {
  console.log(this)
}

const obj = {
  logThis
}

logThis() // window
obj.logThis() // obj
```

## With arrow functions
The value of the `this` keyword in an arrow function is determined by the lexical environment in which the arrow function was __defined.__

```js
const logThis = () => {
  console.log(this)
}

const obj = {
  logThis
}

logThis() // window
obj.logThis() // window <- where the function was defined
```
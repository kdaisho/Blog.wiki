Remembering the behavior of the `this` keyword can be tricky, so here's a quick reference:

## Regular functions
In regular functions, the value of `this` is determined by the object on which the function is __invoked__.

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
## Arrow functions
For arrow functions, `this` is determined by the lexical environment in which the arrow function is __defined__.

```js
const logThis = () => {
  console.log(this);
};

const obj = {
  logThis
}

logThis() // window (where the function was defined)
obj.logThis() // window (where the function was defined)
```

## Classes
The value of the `this` keyword is constructor functions or classes is the value of __the newly created instance__.

```js
class User {
  getThis() {
    return this
  }
}

const user1 = new User()
const user2 = new User()

user1.getThis() // user1
user2.getThis() // user2
```

## Strict mode
The value of the `this` keyword is `undefined` on Window object by default. The behavior from "use strict" keyword automaitcally applies in modules. So if you're using ESM, `this` will be undefined on Window by default.

```js
"use strict"

function logThis() {
  console.log(this)
}

const obj = {
  logThis,
  logThis2() {
    logThis()
  }
}

logThis() // undefined
obj.logThis() // obj
obj.logThis2() // undefined
```

## Event handlers
### With regular functions
The value of the `this` keyword is event handlers using a regular function is __the element that received the event__.

```js
button.addEventListener("click", function() {
  console.log(this)
})

button.click() // <button>...</button>
```
### With arrow functions
The value of the `this` is determined by the lexical environment in which the arrow function is __defined__.

```js
button.addEventListener("click", () => {
  console.log(this)
})

button.click() // window
```

### `.call()`
Calls a function with a given `this` value. (Invokes the function)

### `.bind()`
Creates a new function with a specified `this` value and optional initial arguments. (Doesn't invoke the function)

### `.apply()`
Calls a function with a given `this` value and arguments provided as an array. (Invokes the function)

```js
function greet(text = "Welcome") {
  console.log(`${text}, ${this.username}`)
}

greet.call({ username: "John" }) // Welcome, John

greet.bind({ username: "John2" })() // Welcome, John2

greet.apply({ username: "John3" }, ["Hey"]) // Hey, John3
```
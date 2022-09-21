When you want to see what `error` object contains, but `console.log(error)` doesn't work.

Even `console.log(error.toString())` or `console.log(JSON.stringify(error))` don't work.

But this works.

```js
console.log(JSON.stringify(error, Object.getOwnPropertyNames(error)))
```
Say we want an array of numbers.

```js
Array.from(Array(10).keys()) // [0,1,2,3,4,5,6,7,8,9]

Array.from({ length: 10 }, (_, i) => i) // [0,1,2,3,4,5,6,7,8,9]

[...Array(10).keys()] // [0,1,2,3,4,5,6,7,8,9]
```
Say we want an array with the same value.

```js
Array(10).fill('a') // ['a','a','a','a','a','a','a','a','a','a']
```
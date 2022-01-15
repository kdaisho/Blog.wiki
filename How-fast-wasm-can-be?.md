Recently I started learning Rust finally. I love this language so much.

And I recently did a little experiment on WebAssembly code that Rust produces to see how efficient it can be as opposed to JavaScript.

I used a function that calculates the Fibonacci sequence as it can drastically do CPU-intensive operations.

Here's the function.

```js
// JS
function fibonacciJs(n) {
  if (n < 2) {
    return n;
  }
  return fibonacciJs(n - 1) + fibonacciJs(n - 2);
}
```
```rust
// Rust
pub fn fibonacci(n: u32) -> u32 {
  if n < 2 {
    return n;
  }
  return fibonacci(n - 1) + fibonacci(n - 2);
}
```
I built a pkg using `wasm-pack` library, then import it into js file using webpack.

```js
const t0 = performance.now()
const f1 = wasm.fibonacci(10)
const t1 = performance.now()
console.log(f1, (t1 - t0) / 1000) //
```
Case: `n = 10`
```js
// Rust (wasm)
Fibonacci sequence: 55
time (sec): 0.00019999998807907106
```

```js
// JS
Fibonacci sequence: 55
time (sec): 0 // technically it shouldn't be 0, but the console doesn't print decimal numbers.
```
Ok, both fast, no difference.

```js
// Rust (wasm)
Fibonacci sequence: 2886509027
time (sec): 159.61110000002384
```
```js
// JS
Fibonacci sequence: 32951280099
time (sec): 226.35719999998807
```

Case: `n = 52`
```js
// Rust (wasm)
Fibonacci sequence: 2886509027
time (sec): 159.61110000002384
```
```js
// JS
Fibonacci sequence: 32951280099
time (sec): 226.35719999998807
```
There is about 66 seconds gap. Wasm is a lot faster.





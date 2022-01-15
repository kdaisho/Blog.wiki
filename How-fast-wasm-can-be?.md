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
I built a pkg using `wasm-pack` library, then import it into JS file using webpack.

```js
const t0 = performance.now()
const f1 = wasm.fibonacci(10)
const t1 = performance.now()
console.log(f1, (t1 - t0) / 1000) // seconds
```

## Case: n = 10
Result: 55

```js
// wasm (Rust)
0.00019999998807907106
```
```js
// JS
0 // technically it shouldn't be 0, but the console doesn't print decimal numbers.
```
Both fast. There are practically no differences between them.

## Case: n = 20
Result: 6765

```js
// wasm (Rust)
0.00019999998807907106
```
```js
// JS
0.0017000000476837158
```
The results started showing the difference. JS took 0.00170 sec whereas wasm took 0.00019.

wasm is 9x faster than JS.

## Case: n = 30
Result: 832040

```rust
// wasm (Rust)
0.006199999988079071
```
```js
// JS
0.013400000035762787
```
wasm is about 2x faster.

Case: n = 40
Result: 102334155

```rust
// wasm (Rust)
0.4855
```
```js
// JS
0.9456000000238418
```
Still, wasm is about 2x faster.

Case: n = 50
Result: 3996334433

```rust
// wasm (Rust)
60.89530000001192
```
```js
// JS

```

The calculation got CPU-intensive after 43. It took one minute for wasm.

Case: n = 52
Result: 2886509027

```js
// wasm (Rust)
Fibonacci sequence: 2886509027
time (sec): 159.61110000002384
```
```js
// JS
Fibonacci sequence: 32951280099
time (sec): 226.35719999998807
```
There is about 66 seconds gap. Wasm is a lot faster.





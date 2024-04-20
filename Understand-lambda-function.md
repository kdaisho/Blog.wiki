function `double` in Haskell

```hs
double x = (\x -> (\x -> (\x -> x*2) x) x) x

double 2 
-- 4
```

is equivalent to this in JavaScript

```js
function double(x) {
  return ((x) => ((x) => ((x) => x * 2)(x))(x))(x)
}

double(2)
// 4
```
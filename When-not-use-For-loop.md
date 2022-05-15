I'm currently working on [frontend-master-script](https://github.com/kdaisho/frontend-masters-script), and it requires performing a text search against a large JSON file. The current file size is already 2KB, and it expects to grow 10x larger soon.

I initially used `for in` and `for of` loop, and I didn't have any problem. At some point, I started concerned about the performance, especially since I would have to run it against a humongous file.

So I tried to switch from `for of/in` loop to a standard `for` loop to see what happens.

[node v16.13.1]

### For of/in

```js
for (const course in ctx) {
  for (const session in ctx[course]) {
    for (const [key, value] of Object.entries(ctx[course][session])) {
      if (value.search(searchRegex) >= 0) {
        result.search = search
        result.list.push(key)
      }
    }
  }
}
```
### For

```js
for (let i = 0; i < Object.keys(ctx).length; i++) {
  const sessionArray = Object.keys(ctx[ctxArray[i]])
  for (let j = 0; j < sessionArray.length; j++) {
    const timeFrameArray = Object.keys(ctx[ctxArray[i]][sessionArray[j]])
    for (let k = 0; k < timeFrameArray.length; k++) {
      const text = ctx[ctxArray[i]][sessionArray[j]][timeFrameArray[k]]
      if (text.search(searchRegex) >= 0) {
        result.search = search
        result.list.push(timeFrameArray[k])
      }
    }
  }
}
```
Here's the result.

```
[FOR OF/IN] took 0.7621250152587891 milliseconds
[FOR] took 0.5291671752929688 milliseconds
Compare: [FOR] is faster by -1.0013308408670127 times

[FOR OF/IN] took 0.7049169540405273 milliseconds
[FOR] took 0.5679998397827148 milliseconds
Compare: [FOR] is faster by -1.0009141160408035 times

[FOR OF/IN] took 1.828667163848877 milliseconds
[FOR] took 1.2977919578552246 milliseconds
Compare: [FOR] is faster by -1.0033284611999989 times

[FOR OF/IN] took 2.9648752212524414 milliseconds
[FOR] took 1.3658747673034668 milliseconds
Compare: [FOR] is faster by -1.0079105517361313 times

[FOR OF/IN] took 2.8544578552246094 milliseconds
[FOR] took 1.715834140777588 milliseconds
Compare: [FOR] is faster by -1.0070762290852144 times

[FOR OF/IN] took 1.4600410461425781 milliseconds
[FOR] took 0.9588327407836914 milliseconds
Compare: [FOR] is faster by -1.0009134237188846 times
```

Not because of `for loop` but because I have to run `Object.keys` for each iteration, the loop becomes slower than `for of/in` loop.

## TL;DR

Don't blindly apply `for` loop whenever you can. It is usually faster than other options, but some cases are not ideal for it.

Apply it only when the performance becomes a bottleneck or when you know the part of the application is performance-critical.

But if it's not the case, stick with `for of/in` loop. Readability always comes first. We write for humans.

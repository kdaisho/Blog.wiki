Okay, let's review where we've been so far, we started with > A pure function needs to take some inputs and return an output, so where we started, the very, very beginning. That was good but not good enough.
And then we said, well no, actually it needs to have a relationship between the inputs and the outputs, which was better but still not good enough.
And then we said, well no, actually they need to be direct inputs and direct outputs, which was good but not good enough.
And then we said, well no, actually they don't have to be direct inputs, they can be indirect at long as they're not changing. Remember, we can close over stuff as long as not changing, which was even better definition, but still not good enough.
And they we said, well, actually the real thing is, it's the function call that every time I call the function with the same inputs, I should get the same output. If that's true, then I have a pure function call, right? Even better definition, but still not complete.

Here's the full, canonical, complete definition for a pure function, and specifically for a pure function call, remember, we're focused on the function call.
```javascript
function repeater (count) {
    return memoize(function allTheAs () {
        return ''.padStart(count, 'A');
    });
}

const A = repeater(10);

A(); //'AAAAAAAAAA'
A(); //'AAAAAAAAAA'
```

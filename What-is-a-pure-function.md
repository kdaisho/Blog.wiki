Okay, let's review where we've been so far, we started with; a pure function needs to take some inputs and return an output, so where we started, the very, very beginning. That was good but not good enough.
And then we said, well no, actually it needs to have a relationship between the inputs and the outputs, which was better but still not good enough.
And then we said, well no, actually they need to be direct inputs and direct outputs, which was good but not good enough.
And then we said, well no, actually they don't have to be direct inputs, they can be indirect at long as they're not changing. Remember, we can close over stuff as long as not changing, which was even better definition, but still not good enough.
And they we said, well, actually the real thing is, it's the function call that every time I call the function with the same inputs, I should get the same output. If that's true, then I have a pure function call, right? Even better definition, but still not complete.

Here's the full, canonical, complete definition for a pure function, and specifically for a pure function call, remember, we're focused on the function call.
```javascript
1  function repeater (count) {
2     return memoize(function allTheAs () {
3         return ''.padStart(count, 'A');
4     });
5  }
6
7  const A = repeater(10);
8
9  A(); //'AAAAAAAAAA'
10 A(); //'AAAAAAAAAA'
```
Line 9 is a pure function called because or if. I could take the return value of that function call, and replace the function call with the return. In other words if A was somehow being used somewhere in the program, like it was part of some other expression, which always returns the string, If I take the string AAAAA and literally just replace the function call with that value... If I could do that and not affect any of the rest of the program, then I have a pure function call. There's a very special term, again, if you say this to your co-workers after the course, you're gonna sound much smarter, so use it, use it with your boss.                                                        

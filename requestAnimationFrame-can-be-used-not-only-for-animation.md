While I was working on drag & drop sort, I discovered `requestAnimationFrame` can replace `setTimeout` function in particular situation.

When you want a function to be called at the last stack, you probably end up using `setTimeout` with delay `0`. , This does perfect job for this purpose.

But sometimes, especially when DOM is involved, there could be the cases that a function call fails to update DOM such as `<element>.removeAttribute("style")` and it's problematic. So you probably add another call after the first call then put it in `setTimeout` with some delay like `100` millisecond as a fallback in case first call fails. You really want it to updates DOM with no fail.
````javascript
dd.touchEnd = function () {
    this.removeAttribute("style");  //this fails sometimes
    setTimeout(() => {
        this.removeAttribute("style"); //fallback
    }, 100);
};
````

This approach is a bit problematic as well because there are 2 calls for the same function for doing one thing.

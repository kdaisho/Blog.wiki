Today, I learned how to create a function that runs only once without using global variables, thanks to [Will Sentence](https://frontendmasters.com/courses/functional-js-fundamentals/closure-clarifications/).

```javascript
const oncify = fn => {
    let counter = 0;
    const inner = input => {
        if (counter === 0) {
            const output = fn(input);
            counter++;
            return output;
        }
        return false;
    };
    return inner;
};

const add3 = num => num + 3;
const oncifyAdd3 = oncify(add3);

oncifyAdd3(5); //Returns 8
```
Something similar to that can be achieved by declaring the variable `counter` in global scope. But if you want to keep global as clean as possible, use this method described above, AKA Closure.
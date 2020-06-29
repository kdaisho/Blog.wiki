I'm starting with a warm-up exercise.

## Create a function to reverse a string

### My answer
```javascript
// reverse('Hello'); // olleH
const testString = "Hello";

function reverse(str) {
    const len = str.length;
    let newstr = "";

    for (let i = (len - 1); i >= 0; i--) {
        newstr += str[i];
    }
    return newstr;
}

reverse(testString);
```

### Example answer
```javascript
// reverse('Hello'); // olleH
const testString = "Hello";

function reverse(str) {
    return str.split("").reverse().join("");
}

reverse(testString);
```
## Create a function that takes a string and returns a new string with duplicates removed.

### Example anser
```javascript
```

### My answer
```javascript
const str = "This is is a test test string";

function removeDuplicates(str) {
    const arr = str.split(" ");

    return arr.filter(item => {
        for (let i = 0; i < arr.length; i++) {
            if (item === arr[i]) {
                return = item === arr[i] ? false : true;
            }
        }
    }).join(" ");
}

removeDuplicates(str);
```
### Example answer
```javascript
const str = "This is is a test test string";

function removeDuplicates(str) {
  const arr = str.split(" ");

  const set = new Set(arr);
  const newString = [...set].join(" ");

  return newString;
}

console.log(removeDuplicates(str));
```


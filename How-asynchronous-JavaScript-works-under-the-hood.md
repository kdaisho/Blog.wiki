Hi,
Today, I watched an amazing tutorial video about JavaScript asynchronous feature and learned how it works under the hood. 

### Exercise 1
````javascript
function printHello () {
    console.log('Hello');
}

function blockFor1Sec () {
    //assume looping on huge array and it takes approximately 1 second to complete
}

setTimeout(printHello, 0);

blockFor1Sec();

console.log('Me first!');
````



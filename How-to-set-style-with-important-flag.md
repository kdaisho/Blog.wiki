If you do this,

````javascript
element.style.display = 'none ! important';
````
But if you write this way,

````javascript
element.style.setProperty('display', 'none', 'important');
````
This should work but IE9<.

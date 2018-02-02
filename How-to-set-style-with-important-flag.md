If you do this,

````javascript
element.style.display = 'none ! important';
````
Not going to work.
But if you write this way,

````javascript
element.style.setProperty('display', 'none', 'important');
````
It should work but IE9<.

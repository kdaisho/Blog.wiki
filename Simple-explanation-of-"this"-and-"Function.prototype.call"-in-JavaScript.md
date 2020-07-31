The this keyword lets you refer to an object from within that object.

Example:
```javascript
function add(x) {
  return this + x;
}

Number.prototype.add = add;

(10).add(4); // 14
```
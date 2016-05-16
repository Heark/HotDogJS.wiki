Returns ```true``` or ```false``` whether an object is an array or not.

Format:
``` javascript
Object.prototype.isArray(Object);
```

Example Usage:
``` javascript
var x = [1, 2, 3]
var y = "I am a string!"
console.log(x.isArray());
console.log(y.isArray());
```

Output:
``` javascript
true
false
```
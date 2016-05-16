Returns ```true``` or ```false``` if an array or string contains a value.

Format:
``` javascript
Object.prototype.contains( VALUE )
``` 
Example:
``` javascript
var arr = ["foo", "bar", "tree"];

console.log(arr.contains("foo"));

```

Output:
``` javascript
true
```

Example:
``` javascript
var str = "I had fun in mexico!"
console.log(str.contains("metropolis"));
```

Output:
``` c++
false
```
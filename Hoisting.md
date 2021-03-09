# Hoisting
This means that even though the written code declares the variable later in the code, JavaScript already has declared all variables.

## Example
The code that is written:
```js
console.log(name);
//Output: name is undefined

var name = "Joris";
```

How the code is being read:
```js
var name;
console.log(name);
//Output: name is undefined

name = "Joris";
```
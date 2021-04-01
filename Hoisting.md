# Hoisting
This means that even though the written code declares the variables and functions later in the code, JavaScript already has declared all variables and functions. This is also why you can call a function earlier than it's declaration and it still works. In JavaScript only the declaration is hoisted, not the assignment.

## Example
The code that is written (the variable gets declared later in the code):
```js
console.log(name);
//output: name is undefined

var name = "Joris";
```

How the code is being read (the variable gets declared at the top):
```js
var name;
console.log(name);
//output: name is undefined

name = "Joris";
```

## Working around hoisting
If hoisting gets in the way an easy way to work around it is by using `let` or `const` for variables, so the code does what the you'd expect:
```js
console.log(name);
//output: ReferenceError: name is not defined

let name = "Joris";
```
Or just make sure you declare variables in your code before you assign them.

### Resources
* 5-Minute Web Dev. (2018, January 29). Hoisting in JavaScript Explained in (About) 5 Minutes [Video]. YouTube. https://www.youtube.com/watch?v=AplVrrwY1TI

* Colt Steele. (2018, December 6). WTF Is JavaScript Variable Hoisting [Video]. YouTube. https://www.youtube.com/watch?v=j-9_15QBW2s
# Closure
JavaScript functions can have closures, this means that the variables, values and functions inside a function are enclosed and they can only be read or manipulated within the scope of a function.



## Lexical scope
This means that variables outside of the function can still be read and manipulated inside of the function.
```
var myKnowledge = 0;

function readBook (pagesAmount){
myKnowledge = Math.round(pagesAmount / 10);
}

readBook(50)
```
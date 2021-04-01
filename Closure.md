# Closure
JavaScript functions can have closures, this means that the variables, values and functions inside a function are enclosed and they can only be read or manipulated within the scope of a function (inside of it's own 'bubble'). 

```js
function saySomething (){
    //inside of this function a variable is declared and has been given a value
    var sentence = "Can't catch me, I'm the Gingerbreadman!";
    return sentence;
}
saySomething();

//outside of this function the variable can not be read or changed
console.log(sentence);
//output: ReferenceError: sentence is not defined
```

## Lexical scope
This means that variables and/or functions outside of the function can still be read and manipulated or used inside of the function.

```js
//outside of the function a variable is declared and has been given a value of 0
let myKnowledge = 0;

function readBook (pagesAmount){
    //inside of this function a variable is read and can be changed
    myKnowledge = Math.round(pagesAmount / 10);
    return myKnowledge;
}
readBook(50);
console.log(myKnowledge);
//output: 5
```

## Using closure
Closure is really handy, it gives the possibility to reuse functions and giving each use it's own processes within even though a certain variable was changed before in the last use of the function.
```js
let myKnowledge = 0;
let robertsKnowledge = 100;

function readBook (pagesAmount, knowledge){
    //inside of this function a parameter is given read and can be changed
    //and even though the knowledge variable is being changed here, the next time this function is used the variable's change in the last use won't affect it's value here
    knowledge = Math.round(pagesAmount / 10) + knowledge;
    return knowledge;
}
readBook(50, myKnowledge);
console.log(myKnowledge);
//output: 5

readBook(100, robertsKnowledge);
console.log(robertsKnowledge);
//output: 110
```

### Resources
* The Coding Train. (2015, December 4). 9.6: JavaScript Closure - p5.js Tutorial [Video]. YouTube. https://www.youtube.com/watch?v=-jysK0nlz7A

* techsith. (2015, November 18). Javascript Closure tutorial ( Closures Explained ) [Video]. YouTube. https://www.youtube.com/watch?v=71AtaJpJHw0
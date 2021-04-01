# Scope & Context
On this page I will explain what scope and context is within JavaScript, they both determine the range of accessibility within code for variables or objects.

## Scope
This is the scope of where the variables can be used inside or outside functions.
Variables outside of functions have a _global_ scope, they can be used and changed within any scope.
You also have variables with a _local_ scope, this means they can only be used and changed within function it is created in.
ES6 introduced `let` and `const` these can only be used within the block scope they are created in unlike `var` which can be used everywhere within the function scope even though it's created within a code block. The difference between `let` and `const` is that `let` has a value that can be altered further in the code and `const` can't. When the value of a `const` variable is first assigned no code can change the value afterwards, the value can only be read.

Difference between block-scoped (`let` and `const`) and function-scoped (`var`) variables:
```js
function tryToUseMe(){
    if (true){
        var tryMe = "I'm function-scoped, you can assign or read me anywhere within the function.";
        let noTryMe = "I'm block-scoped, you can't assign or read me anywhere outside of this block.";
        const noMeTryMe = "I'm block-scoped too, but you can't give me another value.";
    }

    console.log(tryMe);
    // output: "I'm function-scoped, you can assign or read me anywhere within the function."
    console.log(noTryMe);
    // output: Error: noTryMe is not defined
    console.log(noMeTryMe);
    // output: Error: noMeTryMe is not defined
}
```

Difference between `let` and `const`:
```js
const theRock = "Set in stone";
let paper = "Written with pencil";

theRock = "Do the impossible";
// gives error: Error: Assignment to constant variable.
paper = "Erased and rewritten";
console.log(paper);
// output: Erased and rewritten
```

Why use `const` over `let` and `var` if you can't change it:
* When it's being called, it can clarify that it won't be changed
* Potential improvement in speed
* Makes sure the programmer doesn't change it accidentally

## Context
This is the value of the `this` keyword which references the object of that part of the code. When you write code in a method of an object and use `this` it uses the object where the method is based in. When you use `this` outside of a created object it uses the global context or the `window` object. If `this` is used in a _strict_ function it won't reference a object so the value becomes `undefined`.

Example
```
const giveName = {
  name: "Johnny",
  func: function() {
    // the this below is referencing the giveName object
    return this.name;
  },
};

const name = "Donny"

console.log(giveName.func());
// output: "Johnny"

// the this below is referencing the window object
console.log(this.name)
// output: "Donny"
```


### Resources
* Morr, R. (2013, August 16). Understanding Scope and Context in JavaScript | Ryan Morr. RyannMorr.Com. http://ryanmorr.com/understanding-scope-and-context-in-javascript/

* Grammar and types - JavaScript | MDN. (2021, February 19). MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types

* TheLQ. (2013, July 11). When and for what purposes should the const keyword be used in C for variables? Software Engineering Stack Exchange. https://softwareengineering.stackexchange.com/questions/204500/when-and-for-what-purposes-should-the-const-keyword-be-used-in-c-for-variables/204511#204511

* this - JavaScript | MDN. (2021, February 19). MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
# Scope & Context
On this page I will explain what scope and context is within JavaScript, they both determine the range of accessibility within code for variables or objects.

## Scope
This is the scope of where the variables can be used inside or outside functions.
Variables outside of functions have a _global_ scope, they can be used and changed within any scope.
You also have variables with a _local_ scope, this means they can only be used and changed within function it is created in.
ES6 introduced `let` and `const` these can only be used within the block they are created in unlike `var` which can be used everywhere even though it's created inside a function. The difference between `let` and `const` is that `let` has a value that can be altered further in the code and `const` can't. When the value of a `const` variable is first assigned no code can change the value afterwards, the value can only be read.

## Context
This is the value of the `this` keyword which references the object of that part of the code. When you write code in a method of an object and use `this` it uses the object where the method is based in. When you use `this` outside of a created object it uses the global context or the `window` object. If `this` is used in a _strict_ function it won't reference a object so the value becomes `undefined`.

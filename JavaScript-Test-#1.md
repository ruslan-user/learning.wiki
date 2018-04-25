1. Create variable `count` with value of `4` and log it into the console
2. Create array variable `users` and fill it with 5 different names (strings)
3. Create a `for` loop and log each `user` into the console
5. Put your `for` loop into the function called `logUsers`
6. Create an empty object called `actions`
7. Assign a property `logUsers` with value `logUsers` (function that we created earlier) to `actions` object
8. Create a function `logUserByIndex` as a property of `actions` object
9. In `logUsersByIndex` function body write logic for logging user by index using function argument `index` and our `users` array.
10. Create a function `logLastUser` as a property of `actions` object
11. In `logLastUser` function body write logic for logging last user using variable `count`
12. Write `if` condition where you check if the length of array (`users.length`) equals `count`.
13. In condition body assign `actions` object to `window.actions` property.

What is a variable? <br>
Variable is a storage for data types like `Number` or `String` or `Object`
```javascript
var name = 'Peter'
var log = function (argument) { console.log(argument) }
```

What is loop? <br>
Loop is a block of code that is executed a number of times
```javascript
for (var index = 0; i < 10; i++) {
// for loop body ...
}
``` 

What is function? <br>
Function is a block of code that is executed when we call a function like `functionName()`
```javascript
var functionName = function (arguments) {
// function body ... 
}
```
What is an object and how to assign a property? <br>
Object is a data type that holds its data as a key-value pairs `key: value`
```javascript
var runner = {} // empty object
runner.number = 1 // we assigning 1 as a value to a property 'number' of an object 'runner'
```
What is a condition? <br>
It is a block of code that is executed if a condition statement returns `true`
```javascript
if ('Bob' === 'Bob') { // condition statement
// condition body ...
}
```

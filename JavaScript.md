# My Review
JavaScript is visually similar to Java, but it feels more like using Python. JavaScript is dynamically typed and interpreted, while still keeping the familiar syntax of Java. It can be run on the command line using Node.js or in the browser embedded in HTML. JavaScript is incredibly versatile, making it perfect for web programming. I enjoyed my time using JavaScript, but I feel like the assignments didn't highlight its strengths very well. I would have loved to see some code written and executed in the browser, where many developers exclusively use JavaScript.

JavaScript offers a ton of versatility compared to other languages and there is a plethora of resources, guides, and information available online. This can be a good thing and a bad thing. On one hand, it makes it easy to learn and rapidly iterate on an application. On the other hand, it makes JavaScript resources quite varied, and it is often tough to figure out why code works the way that it does.

Overall, I enjoyed JavaScript a lot. I have already used it during my co-ops and on my own time. I found this section of the course to be a good refresher, but I will still stick to TypeScript when given the option.

## Pros
* Highly versatile
* Good support for async programming
* Large amount of resources
* Easy to use
* Great library support
* Great package managers

## Cons
* Too many ways to do the same thing
* Tends toward messy or poorly structured code
* Some statements can be hard to read/follow (esp. if there are a lot of arrow functions).

# Syntax and Semantics
## Variables ([Source](https://www.w3schools.com/js/js_variables.asp))
JavaScript variables can be declared in three ways.
```js
let a = 1;
var a = 1;
const a = 1;
```
## Comments ([Source](https://www.w3schools.com/js/js_comments.asp))
JavaScript comments are the same as in Java. _Single-line_ comments begin with //. _Multi-line_ comments use /* */.
```js
// regular comment

someCodeHere();

/* for example,
   this is a multi-line comment
*/
```

## Printing ([Source](https://www.w3schools.com/js/js_output.asp))
JavaScript can print to the web console/terminal.
```js
console.log('hello world')
```

## Whitespace & Semicolons ([Source](https://www.w3schools.com/js/js_statements.asp))
JavaScript ignores _whitespace_. It does not require _semicolons_, but they can be used to end a statement;
```js
// all of these statements are the same
// 1
someFuncHere()
anotherFuncHere()

// 2
someFuncHere()

anotherFuncHere()

// 3
someFuncHere(); anotherFuncHere()
```

## Functions ([Source](https://www.telerik.com/blogs/four-ways-to-create-a-function-in-javascript))
There are a few ways to create functions in JavaScript.

### Statement
JavaScript uses the _function_ keyword to denote a function statement. The function code goes inside curly brackets.
```js
function codeBlock() {
    // insert code here
}
```

### Expression
Functions can be created as expressions to be assigned to variables. The function can be named or anonymous.
```js
// anonymous function
let subtract = function(a, b) {
    return a - b;
}

// named function can be referenced inside the function
let sum = function s(n) {
    return n + s(n - 1);
}
```

### Arrow
Functions can be created using an _arrow_. This is a shorter syntax for creating functions, but functions similar to _expressions_.
```js
// parameters are passed in through the ()
let print = (value) => console.log(value);

// the () is optional with one parameter
let print = value => console.log(value);

// parameters do not need to be passed
let print = () => console.log('hello, world');

// code blocks can be used to create bigger functions
let print = (a, b) => {
    if(a > b) {
        console.log(a);
    }
    else {
        console.log(b);
    }
}
```
## Loops ([Source](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration))
JavaScript offers both Java-like and Python-like loops.
### For
```js
// regular for loop
for(let i=0; i<5; i++) {}
```
### For In
```js
// loops through the keys in an object
for(key in object) {}
```
### For Of
```js
// loops through each item in an array
for(key in object) {}
```
### While
```js
// while loop
while(condition) {}
```
### For Each
```js
// loops through each item in an array
array.forEach(item => {});
```

## Operators ([Source](https://www.w3schools.com/js/js_operators.asp))
JavaScript has all of the typical operators
```js
a + b; // addition
a - b; // subtraction
a * b; // multiplication
a / b; // division

a--; a-= 1; // decrement
a++; a+= 1; // increment

'Hello, ' + 'World' // string concatenation

a == b // equal
a === b // equal value and type
a != b // not equal
a !== // not equal value or not equal type

a || b // a or b
a && b // a and b
```

## Classes ([Source](https://www.w3schools.com/js/js_classes.asp))
JavaScript provides functionality for Classes as of ES6.
```js
class Person {
    constructor(firstName, lastName, age) {
        this._firstName = firstName ; // private variables are prefixed with _, privacy is not enforced
        this._lastName = lastName;
        this._age = age;
    }

    // get provides a way to access values without using ()
    // e.g. person1.name
    get name() { 
        return this._firstName + ' ' + this._lastName;
    }

    toString() {
        return `My name is: ${this.name}\nI am age: ${this._age}`;
    }
}
```
# Data Structures and Libraries

## Primitives ([Source](https://developer.mozilla.org/en-US/docs/Glossary/Primitive))
Primitives are immutable values. Here are a few of the most common primitive values.
### String
```js
'string with one quote'
"string with double quotes"
`string using backtick`

// backticks can be used for string formatting
var a = 5;
`the variable is ${a}` // evaluates to 'the variable is 5'
```

### Number
```js
7
7.3
```

### Boolean
```js
true
false
```

### Null
```js
null
```

### Undefined
```js
undefined
```

## Arrays & Stacks ([Source](https://www.w3schools.com/js/js_arrays.asp))
JavaScript arrays are declared in a Java-like way. They are zero-indexed and can be accessed using []. Array elements can be of any type. There are many methods provided for Arrays. I will discuss a few here.
```js
// declare array
let a = [ 1, 'two', 3.0 ]

// access array
a[1] // returns 'two'

// get length
a.length // returns 3

// stack operations
a.push(1); a.pop(0);
```

## Objects ([Source](https://www.w3schools.com/js/js_objects.asp))
JavaScript objects are similar to Python dictionaries, but they have more functionality. They can have both properties and methods. Which can be accessed using . or [].
```js
// declare object
let person = {
  firstName: "James",
  lastName : "Israelson",
  fullName : function() {
    return this.firstName + " " + this.lastName;
  }
};

// access property
person.firstName // returns 'James'
person['firstName'] // same

// call method
person.fullName // returns 'James Israelson'
```

## Modules
Node.js has some built-in modules. Here are a few that I used in the assignment questions.
### [Readline](https://www.geeksforgeeks.org/node-js-readline-module/)
> Readline Module in Node.js allows the reading of input stream line by line.
### [File System](https://www.w3schools.com/nodejs/nodejs_filesystem.asp)
> The Node.js file system module allows you to work with the file system on your computer.

## Libraries
JavaScript has many libraries that provide extra functionality. Here are a few popular ones.
### [Axios](https://axios-http.com/docs/intro)
> Axios is a promise-based HTTP Client for node.js and the browser. It is isomorphic (it can run in the browser and nodejs with the same codebase).
### [React](https://reactjs.org/)
> A JavaScript library for building user interfaces.
### [jQuery](https://jquery.com/)
> jQuery is a fast, small, and feature-rich JavaScript library. It makes things like HTML document traversal and manipulation, event handling, animation, and Ajax much simpler with an easy-to-use API that works across a multitude of browsers.

# Supported Paradigms ([Source](https://dev.to/alamin__yusuf/paradigms-in-javascript-1m31))
JavaScript supports two main paradigms: Functional and Object Oriented.

## Functional
Functional programming focuses on the use of JavaScript functions. Question 2 would be an example of this.
```js
function test(a) {
    console.log(a);
}

test(a);
```

## Object Oriented
Object oriented programming centers around the use of JavaScript objects or classes. Question 1 would be an example of this.

### Objects
```js
const j = {
    name: 'James',
    age: 23,
    birthday: function birthday() {
        this.age++;
    }
}

console.log(j.age); // prints 23
j.birthday();
console.log(j.age); // prints 24
```
### Classes
```js
class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }

    birthday() {
        this.age++;
    }
}

const j = new Person('James', 23);
console.log(j.age); // prints 23
j.birthday();
console.log(j.age); // prints 24
```
# Under the Hood
## Interpretation ([Source](https://developer.mozilla.org/en-US/docs/Web/JavaScript))
Like Python, Javascript is an interpreted language. It does not need to be compiled before running as a script or in the browser. This makes JavaScript great for web development as the code can be edited and tested in real time.

## Weak Typing ([Source](https://www.w3schools.com/js/js_variables.asp))
JavaScript is weakly-typed. Unlike Java, the programmer does not need to provide the type of the variable when defining it. This is a common feature in interpreted scripting languages.

## Event Loop, Call Stack, Event & Job Queue ([Source](https://medium.com/@Rahulx1/understanding-event-loop-call-stack-event-job-queue-in-javascript-63dcd2c71ecd))
### Heap
> This is where all the memory allocation happens for your variables, that you have defined in your program.
### Callback Queue
> This is where your asynchronous code gets pushed to, and waits for the execution.
### Event Loop
>  Then comes the Event Loop, which keeps running continuously and checks the Main stack, if it has any frames to execute, if not then it checks Callback queue, if Callback queue has codes to execute then it pops the message from it to the Main Stack for the execution.
### Job Queue
> Apart from Callback Queue, browsers have introduced one more queue which is "Job Queue", reserved only for `new Promise()` functionality. So when you use promises in your code, you add `.then()` method, which is a callback method. These "thenable" methods are added to Job Queue once the promise has returned/resolved, and then gets executed.

## Async Programming ([Source](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Introducing))
> Asynchronous programming is a technique that enables your program to start a potentially long-running task and still be able to be responsive to other events while that task runs, rather than having to wait until that task has finished. Once that task has finished, your program is presented with the result.

# My Review


## Pros
* Integrated IDE
* Good official documentation
* Great for math calculations
* Built-in support for graphs

## Cons
* Array implementations are frustrating and foreign
* Need a license to use
* Lack of online resources

# Syntax and Semantics
## Comments ([Source](https://www.mathworks.com/help/matlab/matlab_prog/comments.html))
MATLAB has a single-line and multi-line comments.
```matlab
% this is a single-line comment

%{
this is a mult-line comment
second line
%}
```

## Variables ([Source](https://www.mathworks.com/help/matlab/matlab_env/create-and-edit-variables.html))
MATLAB variables are created in the same way as JavaScript. If the semi-colon is omitted, the result is printed out to the console.

```matlab
a = 1
b = "printed out to console"

c = '3'; 
d = "not printed out to console";
```

## Printing ([Source]())
MATLAB can print to the terminal in a few ways.

##D fprintf() ([Source](https://www.mathworks.com/help/matlab/ref/fprintf.html))
Essentially the same as fprintf() in C. It can print to a file or the console with string formatting.

```matlab
fprintf('hello world')

x = 15;
y = 50;
fprintf("x: %d, y: %d", x, y)
```

### disp() ([Source](https://www.mathworks.com/help/matlab/ref/disp.html))
Displays the value of variable without printing the variable name.

```matlab
disp("hello world")
disp([15 50])
```

## Functions ([Source](https://www.mathworks.com/help/matlab/ref/function.html))
Functions are defined using the _function_ keyword.

```matlab
function a = add(x, y)
    a = x + y; % the return value is "a"
end
```

## Loops ([Source](https://www.mathworks.com/help/matlab/matlab_prog/loop-control-statements.html))
MATLAB has while loops and for loops.

### While
```matlab
while i < 100
    i = i + 1;
    disp(i)
end
```

### For
```matlab
for i = 1:100
    disp(i)
end
```

## Operators ([Source](https://www.mathworks.com/help/matlab/matlab_prog/matlab-operators-and-special-characters.html))
MATLAB has all the typical operators, although some have different symbols than C-style languages. Here are a few examples.
```matlab
% these can be used on numbers OR matrices
a + b % addition
a - b % subtraction
a * b % multiplication
a / b % division
a ^ b % power

a == b % equals
a ~= b % not equals
a >= b % greater than or equal to
a <= b % less than or equal to
a > b % greater than
a < b % less than

a & b % logical AND
a | b % logical OR
a ~ b % logical NOT
```

## Conditional Statements ([Source](https://www.mathworks.com/help/matlab/matlab_prog/conditional-statements.html))
MATLAB has If, If-Else, If-ElseIf-Else, and Switch statements.

### If
```matlab
if a < b
    disp('a < b')
elseif a > b
    disp('a > b')
else
    disp('a == b')
end
```

### Switch
```matlab
switch dayString
   case 'Monday'
      disp('Start of the work week')
   case 'Tuesday'
      disp('Day 2')
   case 'Wednesday'
      disp('Day 3')
   case 'Thursday'
      disp('Day 4')
   case 'Friday'
      disp('Last day of the work week')
   otherwise
      disp('Weekend!')
end
```

## Plotting ((Source)[https://www.mathworks.com/help/matlab/ref/plot.html])
MATLAB can create a variety of plots. Here is a simple example.

```matlab
x = 0:pi/100:2*pi;
y = sin(x);
plot(x,y)
```
![Line Plot](https://www.mathworks.com/help/examples/graphics/win64/CreateLinePlotExample_01.png)

# Data Structures and Libraries

## Built-In Datatypes ([Source](https://www.mathworks.com/help/matlab/data-types.html))
MATLAB provides a variety of data types. I will go over a few common ones here.

### Logical ([Source](https://www.mathworks.com/help/matlab/ref/logical.html))
MATLAB uses 1 and 0 to represent true and false.

```matlab
1 % true
0 % false
```

### Numbers ([Source](https://www.mathworks.com/help/matlab/numeric-types.html))
MATLAB has integers, floating point numbers, complex numbers, infinity, and not a number.
```matlab
1 % integer
1.2 % floating point
2 + 3i % complex number with "i" as the imaginary part
inf % infinity
NaN % not a number
```

### String & Character Arrays ([Source](https://www.mathworks.com/help/matlab/characters-and-strings.html))
A character array is a sequence of characters, just as a numeric array is a sequence of numbers.

A string array is a container for pieces of text. String arrays provide a set of functions for working with text as data.

```matlab
'character array'
"string array"
```

### Matrices & Arrays ([Source](https://www.mathworks.com/help/matlab/characters-and-strings.html))
Matrices and arrays are the fundamental representation of information and data in MATLAB. They have all the typical functionality of arrays in other programming languages, with the added bonus of matrix operations (similar to what you would see in Python's numpy). There are so many things that can be done with matrices in MATLAB, so it is hard to summarize here. Any operation that one might perform on a matrix comes built-in with MATLAB.

```matlab
A = [12 62 93 -8] % matrix of data
A = [12 62; 93 -8] % matrix with two rows and two columns
```

## Libraries ((Source)[https://www.mathworks.com/help/simulink/libraries.html?s_tid=CRUX_topnav])
> A block library is a collection of blocks that you can use in a Simulink® model. You can create instances of blocks from built-in Simulink libraries, and you can make custom libraries for instances of blocks that you create. You can access the built-in libraries from the Simulink Library Browser. However, you cannot modify these libraries. To enable others to create custom blocks, you can create your own block library and add it to the Library Browser.
>
> Creating your own libraries is a useful componentization technique for:
> * Providing frequently used, and seldom changed, modeling utilities
> * Reusing components in a model or in multiple models

# Supported Paradigms ([Source](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html))
MATLAB is a multi-paradigm programming language. These include:
* [functional programming](https://en.wikipedia.org/wiki/Functional_programming)
* [imperative programming](https://en.wikipedia.org/wiki/Imperative_programming)
* [procedural programming](https://en.wikipedia.org/wiki/Procedural_programming)
* [object-oriented programming (OOP)](https://en.wikipedia.org/wiki/Object-oriented_programming)

# Under the Hood
## Interpreted ([Source](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html))
MATLAB is an interpreted programming language. This means that the code is run, line-by-line without the need to compile first.

## Compiler ([Source](https://www.mathworks.com/help/compiler/index.html))
MATLAB has the ability to compile and run as a standalone application or web app. 

## Desktop Environment ([Source](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html))
> The MATLAB® desktop environment helps you run commands, manage files, and view results. You can change the desktop layout and set preferences, such as fonts, keyboard shortcuts, and initial working folder.
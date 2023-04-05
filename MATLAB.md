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

### Define
```matlab
a = 1
b = 'printed out to console'

c = '3'; 
d = 'not printed out to console';
```

## Printing ([Source]())
MATLAB can print to the terminal in a few ways.

## fprintf() ([Source](https://www.mathworks.com/help/matlab/ref/fprintf.html))
Essentially the same as fprintf() in C. It can print to a file or the console with string formatting.

```matlab
fprintf('hello world')

x = 15;
y = 50;
fprintf('x: %d, y: %d', x, y)
```

### disp() ([Source](https://www.mathworks.com/help/matlab/ref/disp.html))
Displays the value of variable without printing the variable name.

```matlab
disp('hello world')
disp([15 50])
```

## Style & Indentation ([Source](https://docs.racket-lang.org/style/Textual_Matters.html))
Racket code can get very messy, but the official documentation has some style suggestions to help keep your code clean.
```racket
; all closing parentheses can be placed on the last line
; whitespace is ignored, but two spaces are recommended for indentation
(define (conversion f)
  (* 5/9 (- f 32)))
```

## Functions ([Source](https://docs.racket-lang.org/guide/define.html))
Functions, as discussed earlier, are created using _define_. Functions can then be called using ().

```racket
; lambda produces a procedure. the procedure is then mapped to an id using define
(define some-func
  (lambda x
    (display x)))

; shorthand for above
(define (some-func x)
  (display x))

; call the function
(display "this is a function call")
```

## Loops ([Source](https://learnxinyminutes.com/docs/racket/))
Racket has support for loops, but often programmers will just define a recursive function.
### Tail Recursion
```racket
(define (loop i)
  (when (< i 10)
    (print i)
    (loop (add1 i))))
(loop 5)
```
### For
```racket
(for ([i 10])
  (print i))
```

## Operators ([Source](https://learnxinyminutes.com/docs/racket/))
Racket's operators are all defined as procedures.
```racket
(+ a b)  ; addition
(- a b)  ; subtraction
(* a b) ; multiplication
(/ a b) ; division

(string-append "Hello " "world!") ; string concatenation

(= 3 3) ; equality for numbers
(eq? pointer1 pointer2) ; equality if variables are the same object in memory
(equal? (list a b) (list a b)) ; equality for lists and many other data structures

(not a) ; not function
(and a b) ; and function
(or a b) ; or function
```

## Conditionals ([Source](https://docs.racket-lang.org/guide/conditionals.html))
Racket has two forms of conditionals, _if_ and _cond_.
```racket
; if true it does the first expression, else it does the second
(if (> a b)
  (print "a > b")
  (print "a <= b"))

; cond checks each condition in order. the last condition can be replaced by else
(cond
  [(> a b) (print "a > b")]
  [(< a b) (print "a < b")]
  [else (print "a == b")])
```


# Data Structures and Libraries

## Built-In Datatypes ([Source](https://docs.racket-lang.org/guide/datatypes.html))
Racket provides a variety of data types, each of which come with a set of procedures for manipulation of the data. I will go over a few common ones here.

### Booleans
Racket booleans are preceded by #. Anything other than false is evaluated as true.

```racket
#t ; true
#f ; false
```

### Numbers
Racket has exact and inexact numbers. Exact numbers can be integers or fractions. Inexact numbers are floating point numbers.
```racket
; exact
1/2
-100
100
#e0.5 ; -> 1/2 (#e forces the number to evaluate as as exact)
#x03BB ; hex
#b1001 ; binary
#o1352 ; octal

; inexact
0.5
100.0
-100.0
#i1/2 ; -> 0.5 (#e forces the number to evaluate as as exact)
```

### Characters
Racket characters correspond to Unicode values and can be converted to integers. These usually print as #\ followed by the character.

```racket
#\A
#\λ
#\space

; conversion to integer
(char->integer #\A) ; 65
```

### Strings
Racket Strings are fixed-length arrays of characters. They are surrounded by double quotes.

```racket
"Apple"
"this is a string"
"this is a two \n line string"
```

### Pairs & Lists
Racket pairs join two arbitrary values. Lists are combinations of pairs that create a linked list.

### Pairs
```racket
(cons 1 2) ; creates a pair

(cdr (cons 3 4)) ; -> 3 (gets the first item of the pair)
(car (cons 3 4)) ; -> 4 (gets the second item of the pair)
```

### Lists
```racket
(list 1 2 3 4) ; creates a list
'(1 2 3 4) ; another way to create a list
```

## Libraries
Racket provides many libraries for different tasks. Some are distributed with the language, while others are external and need to be downloaded.
### [racket/draw](https://docs.racket-lang.org/draw/index.html)
> Provides basic drawing tools, including drawing contexts such as bitmaps and PostScript files.
### [pict](https://docs.racket-lang.org/pict/index.html)
> Provides a more functional abstraction layer over racket/draw. This layer is especially useful for creating slide presentations with [Slideshow](https://docs.racket-lang.org/slideshow/index.html), but it is also useful for creating images for [Scribble](https://docs.racket-lang.org/scribble/index.html) documents or other drawing tasks.
### [racket/gui](https://docs.racket-lang.org/gui/index.html)
> Provides GUI widgets such as windows, buttons, checkboxes, text fields, and includes a sophisticated and extensible text editor.
### [Gregor](https://docs.racket-lang.org/gregor/index.html)
> Gregor is a date and time library for Racket.


# Supported Paradigms ([Source](https://racket-lang.org/))
JavaScript supports two main paradigms: Functional and Object Oriented.

> While Racket is a functional language, it has offered a sub-language of classes and objects, mixins and traits, from the beginning. The macro-based implementation of a Java-like class system lives in a library and does not need any support from the core language. A Racket programmer can thus combine functional with object-oriented components as needed.

## Functional
Functional programming is the default paradigm in Racket. It makes use of the _define_ functionality.
```racket
(define (some-func x y)
  (print (+ x y)))

(some-func 4 5)
```

## Object Oriented
Racket offers object oriented programming through the _racket/class_ module.

```racket
(require racket/class)

(define book-class%  
  (class object%
    (field (pages 5))
    (define/public (letters)
      (* pages 500))
    (super-new)))
```

# Under the Hood
## Expressiveness ([Source](https://beautifulracket.com/appendix/why-racket-why-lisp.html))
Racket is in the Lisp family of languages. It is a descendant of Scheme which descends from Lisp. Everything in Racket is an expression. This gives programmers a greater ability to express their ideas as code compared to other less expressive languages.

## Bytecode ([Source](https://docs.racket-lang.org/guide/performance.html?q=compiler#%28part._.J.I.T%29))
Racket compiles its source code to an internal bytecode format. Depending on the implementation of Racket, the bytecode can then be run on the host machine, or (like in the BC implementation) it is compiled to native code using a just-in-time or JIT compiler when the application is executed.

## Modules  ([Source](https://docs.racket-lang.org/guide/Module_Syntax.html#%28part._module-syntax%29))
Like many other programming languages, Racket allows programmers to define their own modules. These modules can then be saved to a .rkt file and _required_ in other Racket applications.
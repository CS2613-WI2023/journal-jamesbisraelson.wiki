# My Review
Racket is unlike any other programming language I have used. It's unique visual style looks more like math equations than a programming language. At first, I found it very frustrating to use, but after working through the assignment questions, I found it really useful for designing recursive functions.

Racket can be used for scripting and desktop applications. It comes with an IDE, DrRacket, which takes care of all development needs. I found the IDE frustrating to use, but it gets the job done. There are hardly any online resources for Racket compared to JavaScript, Python, or Java. It may be the most obscure language I have used. That being said, the official documentation for Racket is super detailed and helpful. My only problem is that the documentation's search is subpar, so it can be hard to find what you are looking for sometimes.

Overall, I enjoyed using Racket. I did not think it was as big of a nightmare as other students have portrayed it to me in the past. However, I will probably never use Racket again as I think there are a plethora of better scripting languages that offer similar features without the frustrating quirks.

## Pros
* Great for recursive programming
* Integrated IDE
* Good official documentation

## Cons
* Very foreign language design
* IDE missing many helpful features
* Too many parentheses
* Lack of online resources

# Syntax and Semantics
## Comments ([Source](https://docs.racket-lang.org/reference/reader.html#%28part._parse-comment%29))
Racket has a single-line and multi-line comments.
```racket
; this is a line comment

#| this is a nestable block comment
it can be placed on multiple lines |#
```

## Variables ([Source](https://docs.racket-lang.org/guide/syntax-overview.html#%28part._.Definitions%29))
Racket variables are created using _define_. Define binds an id to an expression. This can be a value or a function. Define is the basic building block of Racket.

### Define
```racket
(define id expression)

(define age 24)

(define (birthday age)
  (+ age 1))
```

## Printing ([Source](https://docs.racket-lang.org/guide/read-write.html))
Racket can print to the terminal in a few ways.
```racket
; default way to print
(print "regular print")

; writes to output. can be read back using (read)
(write "print to output")

; reduces a character to its character or byte content. often looks nicer than (print)
(display "pretty print")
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
Racket has support for loops, but it is way easier to just write a recursive function.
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

## Modules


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
Racket offers object oriented programming through the racket/class module.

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
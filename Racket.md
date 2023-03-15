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

# Data Structures and Libraries

## Built-In Datatypes ([Source](https://docs.racket-lang.org/guide/datatypes.html))
Racket provides a variety of data types, each of which come with a set of procedures for manipulation of the data. I will go over a few common ones here.

### Booleans


### Numbers

### Characters

### Strings

### Lists
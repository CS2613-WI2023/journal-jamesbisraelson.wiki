## Summary
Python is a high-level programming language. It is dynamically typed, garbage collected, and interpreted, making it a great programming language for general purpose scripting. Python is versatile, supporting many paradigms including object oriented, procedural, and functional.

## Operators
### Arithmetic Operators
```python3
# addition
1 + 1

# subtraction
1 - 1

# multiplication
2 * 2

# division
2 / 2

# modulus
2 % 2

# integer division
5 // 3

# exponents
5 ** 3
```

### Assignment Operators
```python3
# regular assignment
x = 2

# x = x + 2
x += 2

# x = x - 2
x -= 2

# x = x * 2
x *= 2

# x = x / 2
x /= 2

# x = x % 2
x %= 2

# x = x ** 2
x **= 2

# x = x // 2
x //= 2

# there are also bitwise operators but they are rarely used in my experience
```

### Logical Operators
```python3
# true if both x and y are true
x and y

# true if one of x or y are true
x or

# negates x
not x
```

### Identity & Membership Operators
```python3
# true if x and y are the same object
x is y

# true if x and y are not the same object
x is not y

# true if x is in the sequence y (e.g. x = 5, y = [1, 2, 3, 4, 5])
x in y

# true if x is not in the sequence y
x not in y
```


## Data
### Variables
```python3
# simply use the = operator to assign a variable a value
my_int = 28

# variable types can be declared with :
my_float: float = 3.14

# strings can be surrounded by ' or "
my_str1 = 'hello'
my_str2 = "hello"

# booleans are always capitalized
my_bool: bool = False
```

### Lists
```python3
# lists can have any number of types
my_list = ['apple', 'orange', 3, 'banana', 5]

# lists are 0 indexed and items in lists can be accessed like so
my_list[2]
# returns 3
```

### Dictionaries
```python3
# dictionaries consist of keys and values
my_dict = {'key1': 'value1', 'key2': 2, 'key3': 'value3'}

# each key must be unique and it's corresponding value can be looked up like so
my_dict['key1']
# returns 'value1'
```

### Tuples
```python3
# tuples are sequences that cannot be changed
my_tuple = ('a', 'b', 'c')
```


## Control Flow
### Functions
```python3
# function declaration
def square(x):
    return x * x

# parameter types can be specified
def cube(x: float):
    return x * x * x
```

### If/Elif/Else
```python3
# elif is only run when the if fails. likewise else only runs when both if and elif fail
if x > 10:
    print('greater than 10')
elif x > 5:
    print('greater than 5')
else:
    print('less than or equal to 5')
```

### For Loops
```python3
# prints each value from 0...n
# range creates a list from 0 to n
for i in range(n):
    print(i)

# prints each fruit in the fruits list
for fruit in fruits:
    print(fruit)
```

### While Loops
```python3
while x < 5:
    print(x)
    x += 1
```


## Input/Output
### Printing
```python3
print('hello world')
```

### String formatting
```python3
# prints 'this is a formatted sentence'
'this is a {}'.format('formatted sentence')

# prints 'hello and goodbye'
'{0} and {1}'.format('hello', 'goodbye')

# prints 'goodbye and hello'
'{1} and {0}'.format('hello', 'goodbye')

# prints 'my dog is Benji'
' my {pet} is {name}.format(name='Benji', pet='dog')'
```

### File I/O
```python3
# opens a file and closes it
f = open('file.txt', 'w', encoding="utf-8")
f.close()

# safer way to open a file. automatically closed even if an exception occurs
with open('file.txt', 'w', encoding="utf-8") as f:
    data = f.read()

# reads an entire file
f.read()

# reads one byte from the file
f.read(1)

# reads a line from the file (ending with '\n')
f.readline()

# moves to 8th byte of the file
f.seek(7)

# writes to the file; returns number of bytes written
f.write('this is written to the file')
```

## Standard Libraries
```python3
# python includes many standard libraries with a wide array of functions
# this allows programmers to focus on creating their own programs and not re-inventing the wheel

# provides access to typical mathematical functions
import math

# generate pseudo-random numbers
import random

# create and evaluate regular expressions
import re

# print data in a nicer looking format
import pprint

# read and write csv files
import csv

# basic types for date and time
import datetime

# typical string operations
import string

# object serialization
import pickle

# json encoding and decoding
import json

# and many more...
```

## Objects
### Classes
```python3
class Student:
    age: int
    name: str

    # this function is used to instantiate the object
    # the self variable is the object calling the function
    def __init__(self, age: int, name: str):
        self.age = age
        self.name = name
```

### Inheritance
```python3
class Animal:
    age: int

class Dog(Animal):
    breed: str
```

## References
### [Operators](https://www.w3schools.com/python/python_operators.asp)
### [Data](https://www.w3schools.com/python/python_operators.asp)
### [Control Flow](https://docs.python.org/3/tutorial/controlflow.html)
### [Input/Output](https://docs.python.org/3/tutorial/inputoutput.html)
### [Standard Libraries](https://docs.python.org/3/library/index.html)
### [Objects](https://docs.python.org/3/tutorial/classes.html)

***

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Welcome to my journal on the basics of the Racket language. This journal covers Syntax & Semantics, Data Structures & Libraries, Supported Paradigms, Under-the-Hood and my personal evaluation of Racket. The documentation at [racket-lang.org](https://docs.racket-lang.org/guide) was my main resource for this project but you will direct links to the documentation sprinkled throughout the journal. Enjoy! 😄  

***


# Syntax & Semantics
  
**Comments**  ([source](https://learnxinyminutes.com/docs/racket/))        
>Single line comments in Racket start with a semicolon &rarr; `;This is a comment`      
>Multi line comments take `|# //any number of lines |#` form.       

**Keywords**  ([source](https://learnxinyminutes.com/docs/racket/))  
>Keyword **define** is used to define a variable, a function or a constant
```Racket
(define variableName 10)      
(define (functionName parameters) (some functionality))
``` 
  
**Functions** ([source](https://learnxinyminutes.com/docs/racket/))    
> Other than the **define** keyword, you can also create a function with the keyword **lambda** or the unicode character **λ**.     
> To call a lambda function you just have to put it in parenthesis.       
> Racket allows users to create functions that accept different sets of parameters, with different executions for each parameter set. This is done using **case-lambda** then listing any number of parameters accepted and functionality.     
```Racket
(lambda () "Hello World")
((lambda () "Hello World")) ;will print Hello World
```

**Math** ([source](https://learnxinyminutes.com/docs/racket/))  
> All mathematical operations are done in form `(operator num1 num2)`      
> Racket has built in functions for more complex operators like **expt**, **remainder**, and **quotient**.    
```Racket
(+ 1 2) ;will return 3  
(* 10 2) ;will return 20 
(+ (/ 4 2) 10) ;nested operations - will return (4/2) + 10 = 12
``` 

**Recursion** ([source](https://docs.racket-lang.org/guide/Lists__Iteration__and_Recursion.html))   
> In general, recursion in Racket takes on a general form - with an outer function that calls a local inner function that then calls itself repeatedly. The recursion is stopped at some base case - like in any language.          
> Tail Recursion is used Racket to limit the space used by a recursive set of functions. "In a tail-recur­sive func­tion, the return value doesn’t depend on the current argu­ments—just the result of the next call to the func­tion"([source](https://beautifulracket.com/explainer/recursion.html)). When a tail call is seen in Racket, the previous value on the stack is discarded and replaced with the new tail value.         
> Below is an example of recursion from the assignment, that also displays tail recursion. 

```Racket
;for divisors
;create list n, takes upper list bound
;returns a list of number from 2 to upper bound
(define (createList n) ;outer function
  (define (list-mapper start n) ;inner local function
    (cond [(= start (+ n 1)) null] ;base case
          [else list(cons start (list-mapper (+ start 1) n))] ;general case
          )
    )
  (list-mapper 2 n) ;initial call to local function
)
```


**Looping**  ([source](https://docs.racket-lang.org/guide/for.html))      
>Racket supports looping over sequences, like lists and strings. This allows you to do some operation over every element of the sequence. There are several types of for loops in Racket including: `(for ([id sequence-expr]...))` and `(for/list....)`. You can combine these with predefined constructors to make more variations.  
>More on constructors can be found [here](https://docs.racket-lang.org/guide/for.html).      
>While you can loop in Racket, _**you can use recursion to accomplish the same tasks but with more control, as iteration is just a special case of recursion**_.  
```Racket
(for ([i list])
  (display i)) ;will display each element of sequence - _like a for-in in python_
(for/list ([i list/string])
  (/ i 2)) ;will divide each element in the sequence by 2
```

# Data Structures and Libraries

**Number** ([source](https://docs.racket-lang.org/guide/numbers.html))
>Racket numbers fall into two categories - exact and inexact.    
>Exact numbers are numbers that are positive or negative integers of any size, a rational fraction, or a complex number with a non-zero imaginary part.      
>Inexact numbers are IEEE floating-point numbers, including imaginary numbers, and infinities.     
> You can specify what base you are using with the prefixes #b (binary), #o (octal), and #x(hexadecimal).      
> Predicates `integer?`, `rational?`, `real?` and `complex?` can be used to identify a numbers category.           
```Racket
0.5 ;inexact
1/2 ;exact
#x03FF ;hexadecimal number
```     

**Character** ([source](https://docs.racket-lang.org/guide/characters.html))  
>Characters are represented in Racket by unicode scalar values.   
>To define a 'printable' character in Racket you write `#\G` to define an unprintable character you write `#\u<scalar value>`.    
>Special characters space and newline have their own printing format: `#\space` and `#\newline`.   
>Operator `char->integer` or `integer->char` converts a char to a number and vice versa.   

**Pairs**     
>Pairs are exactly what you would think. They are two arbitrary values joined together by the `cons` operator. Pairs are printed in list form `'()` with a dot between them. They are the building blocks for lists.    
```Racket
(cons "apple" "banana") ;'(apple . banana)
(pair? (cons 2 10)) ;#t
```


**String** ([source](https://docs.racket-lang.org/guide/strings.html))    
>In Racket are fixed length arrays of characters (like in C!) declared with double quotes.     
>Racket has built in functions for strings. The basics are `string-append`, `string-ref`, `string-length`, `printf`, `substring`.   
```Racket
(define string1 "This is really a character array!")
(string-ref string1 0) ;You can reference a string like an array, indexing characters - will return T
(string-append "Allie " "Griffin") ;combines strings as written 
(string-length "Griffin") ;will return 7
(printf "Hello there, nice to meet you!") ;simple printing (same keyword as C) prints to terminal as expected
(substring "Hello World" 0 5) ;returns Hello -  upper bound not inclusive. 
(substring "Hello World" 6) ;returns World - you can also give only the start of the substring and it will return all characters until end. 
``` 
**Boolean** ([source](https://docs.racket-lang.org/guide/booleans.html)) 
>Racket supports boolean values with syntax `#t` and `#f`        
>Racket also supports the use of logical operators `and`, `or`, `not`. They are used in similar fashion to mathematical operators.       
```Racket
(define var1 #t)
(define var2 #f)
(and var1 var2) ;will return false
```

**List** ([source](https://docs.racket-lang.org/guide/pairs.html))  
>In Racket, a list is a "combination of pairs" that is stored in a liked list structure. Each node in the linked list structure is either null (for an empty list) or has a value node pair. The value is the valeu of the current list element and the node is the next node in the list.   
>To see if a data structure is a list you can use the `list?` predicate.    
>To define a list in Racket use syntax: `'(1 2 3 4 5)`.  
>The built in lists in Racket are a defining feature of the language.         
>Lists have a variety of pre-defined functions in the `#lang racket` library. The most important are: `cons`,`first`,`rest`, `map` and `filter`.         
```Racket
(define emptyList null) ;emptyList is a list with a null first node
(define list1 `(1 2 3 4 5)) ;defines a variable with reference to a 5 element list
(list? list1) ;returns #t
(first list1) ;returns the first element of list1
(rest list1) ;returns every element but the first element in list1
(map functionName list1) ;"loops" through every element of list1 and applies the function to every element
(cons list1 `(6 7 8)) ;combines list 1 with new list '(6 7 8), cons can be nested to combine multiple lists

;filter example
(define (under3 x) (> x 3))
(define list2 '(0 1 2 3 4 5))
(filter under3 list2) ;returns only elements 0 1 2 of list 2
```

**Struct** ([source](https://docs.racket-lang.org/guide/define-struct.html))      
>Structures in Racket are programmer defined data types - similar to C. In Racket, they are defined with the keyword `struct` followed by the structure name and the structure field names. An example definition can be found below.            
>Structures can be identified as a particular structure type by using the predicate `structName?` followed by what you are looking to check. This will return true if the argument is of the type specified by structName.   
>To access a field of a struct, you can use the structure name and field name with syntax       
>`(structname-fieldname structInstance)`.     
>The structure data type does not automatically enforce any constraints on what kind of data can be placed in the fields of a structure.                
>Structures in Racket have predefined methods that can copy, update and compare given structures. See: `struct-copy` and `equal?`.              
```Racket
(struct person (firstName lastName age)) ;definition of a struct
(define p1 (person Jane Doe 31)) ;creating an variable instance p1 of the person struct
(person-age p1) ;returns the value from the age field of p1 - in our case 31
(define p2 (struct-copy person p1 [firstName lastName 32])) ;this makes a copy of p1 and updates p1's age to 31
(define p1copy (struct-copy person p1 [firstName lastName age])) 
(equal? p1 p1copy) ;returns #t
``` 

**Libraries**  
> Libraries are imported at the top of racket programs using syntax &rarr; `#lang nameOfLibrary`

>**#lang racket**        
>The basic package that contains all core functionality. This should be defined at the top of every racket script (unless another library is begin used).      
  

> **#lang slideshow**                
> A language library that includes basic functionality and additional functionality for creating slideshows. In class, we use this library for shapes and colours but it can also be used for presentations. This library allows you to create slides and make stylistic choices. Further information can be found here: [Racket Slideshow](https://docs.racket-lang.org/slideshow/index.html).     

>**#lang racket/gui**      
> A language library that contains all basic functionality and the functionality of the draw library to implement user interfaces. This library can implement two main functionalities (1) windowing toolbox and (2) editor toolbox. Further information can be found here: [Racket GUI's](https://docs.racket-lang.org/gui/index.html).      

>**(require ffi/unsafe)**      
>This library enables the use of C based API's with no additional C code. This could be helpful if you are familiar with C libraries and want to implement some shared functionality in Racket and in multi-language projects. For more information on foreign libraries in Racket: [Foreign Libraries ](https://docs.racket-lang.org/foreign/Loading_Foreign_Libraries.html).     


# Supported Paradigms 
Racket is a multi-paradigm language that supports the following paradigms:
       
**Functional** ([source](https://beautifulracket.com/funstacker/recap.html))     
>As seen earlier in the journal, self-contained functions can be created and used in Racket. This means that Racket is a functional programming language. Functions in Racket can take input values and return output - further satisfying the functional programming paradigm.      
    
**Imperative** 
> Typed Racket supports imperative programming with mutable state. Examples of mutable data include mutable vectors and mutable structures. There are conventions that signify mutable data in racket - mainly `variableName!`. Sequencing is often found in conjunction with imperative programming using the structure `(begin exp1 exp2 ... expn)`. I found that this is generally beyond the scope of this course - but more information can be found [here](http://people.cs.uchicago.edu/~adamshaw/cmsc15100-2017/typed-racket-guide/part-11.html).      
        
**Logic**   
> Racket offers the `racklog` library to embed logic style programming into traditional Racket programs. This library allows the user to use Prolog keywords and syntax. The manual `Racklog: Prolog-Style Logic Programming` offers a great introduction to logical programming using Racket for programmers who are familiar with both Racket and Prolog.         
> The simplest functionalities of `racklog` are goals and predicates. Below is an example of `racklog` goal from the afore mentioned manual ([source](https://docs.racket-lang.org/racklog/simple.html)).        
```Racket
(require racklog)
;simplest goals
%true
%fail
;use of goals
(%which () %true) 
```     
   
**Meta**
> Racket offers `syntax` and `syntax-parse` classes to write meta-style macros. On the official Racket webpage there is a manual dedicated to only meta-style programming - found [here](https://docs.racket-lang.org/syntax/stxparse-intro.html). As a taste for what meta programming is here is a the general syntax for a syntax macro.
```Racket 
(mylet ([var-id rhs-expr] ...) body ...+)
(mylet loop-id ([var-id rhs-expr] ...) body ...+)
```
       
**Modular** ([source1](https://docs.racket-lang.org/guide/modules.html), [source2](https://beautifulracket.com/explainer/modules.html))
> This style of programming makes use of standard and programmer defined modules to abstract code and increase readability. For more on how to define modules in Racket see the Under-the-Hood section. You will find lots of similarities between modules in Racket, JavaScript, and C.           
    
**Object Oriented** ([source - Classes and Objects](https://docs.racket-lang.org/reference/mzlib_class.html))
> **Racket allows OOP very similarly to OOP in Java**. Class functionality is not included in racket lang - therefore you must include ` (require racket/class)`. A class in Racket is a collection of fields, methods and initializations. An object binds to a collection of fields - as dictated by the class description.     
> Inheritance exists in Racket - as a class can be derived in terms of another `superclass`. Along with this, a programmer can also override methods from a parent class.
> **As in Java**, a programmer can also define an interface to be used by a class or some set of classes.   
```Racket 
(require racket/class)
;simple example of a book class
(define book-class%  
  (class object%
    (field (pages 5))
    (define/public (letters)
      (* pages 500))
    (super-new)))
```   

# Under-the-hood  

* Racket is based on the scheme dialect of the lisp family which share the distinctive trait of "fully parenthesized prefix notation". This is why racket is written operator first then arguments ([source](https://en.wikipedia.org/wiki/Racket_(programming_language))). While Racket is derived from Scheme, it has also influenced a number of languages including Rust.   

* Like in C, Racket has functionality for programmer defined modules. These modules generally exist in their own file and can be very beneficial for abstraction of code. A modules may contain a number of things, but everything in the module should be related based on functionality or purpose. Using modules in Racket - like in any other language - reduces cognitive load on the programmer. In the module source file include `(provide nameOfFunction)` to export specific functions. This will allow you to use these functions in another file. 

* Dr.Racket (the IDE for Racket) provides the option to increase and decrease the available memory for the program. In Dr.Racket this is under _Racket>Limit Memory_. This functionality could be useful when working under real (or fake) time/memory constraints.    


* Racket compiles code in two stages. First **the code is compiled into internal bytecode**. In different versions of Racket the bytecode may or may not be portable (you may not be able to run compiled bytecode on a diffrent OS). In the BC implementation of Racket, the bytecode is portable an is **further compiled using a Just-in-Time compiler**. Like we saw in JavaScript, this means that code is only compiled as it is used. This greatly increases the performance of BC Racket ([source](https://docs.racket-lang.org/guide/performance.html?q=compiler#%28part._.J.I.T%29)).         

* Racket has built in functionality to create executables under `gracket`. Gracket makes small changes to the existing Racket code so that it can be displayed as a stand-alone GUI application. The application may run in different modes - depending on command line arguments ([source](https://docs.racket-lang.org/guide/racket.html?q=compiler)). 


# Allie's Pros and Cons 

| Pro's  👍🏻                                                                       	| Con's  👎🏻                                         	|
|------------------------------------------------------------------------------	|------------------------------------------------	|
| Great official documentation                                                 	| Unfamiliar Syntax                              	|
| Quite different than other languages I know - <br>therefore very interesting 	| Lack of resources outside of official documentation 	|
| Helpful to understand the concept of recursion                               	|                                                	| 

 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Overall **I really enjoyed learning Racket** and completing this block's assignment. Racket is part of the Lisp/Scheme family, a family of languages I do not have any previous experience with. This made the learning experience new and exciting; I think many students may have a similar experience. I was very pleased to read through the Racket documentation. It is extremely well written and very comprehensive. It has navigation controls and search functionality which make finding the information you are looking for simple. This could be because of its use in academia, as it is made for beginner programmers to understand. Besides the official documentation, I did struggle to find other Racket learning resources. Languages like Java, C and Python have many more forums dedicated to them, where you can type in pretty much any question and get an immediate answer. This is certainly not the case for Racket. Lastly, I found that Recursion in the context of Racket was very easy to understand. I could certainly see the benefit of supplementing students knowledge of recursion with Racket. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; I would recommend that programmers looking to expand their knowledge of popular languages look into Racket. This language may be unique to students and has lots to offer. 

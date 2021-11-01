# Syntax & Semantics
[Source 1](https://learnxinyminutes.com/docs/racket/) and [Source 2](https://docs.racket-lang.org/reference/strings.html) for all basic syntax.  
      
>Single line comments in Racket start with a semicolon &rarr; `;This is a comment`      
>Multi line comments take `|# //any number of lines |#` form.       

>Keyword **define** is used to define a variable, a function or a constant
```Racket
(define variableName 10)      
(define (functionName parameters) (some functionality))
```   
>**MORE ON FUNCTIONS**


> All mathematical operations are done in form `(operator num1 num2)`      
> Racket has built in functions for more complex operators like **expt**, **remainder**, and **quotient**.    
```Racket
(+ 1 2) ;will return 3  
(* 10 2) ;will return 20 
(+ (/ 2 4) 10) ;nested operations - will return (2/4) + 10 = 12
``` 
>Racket supports boolean values with syntax `#t` and `#f`        
>Racket also supports the use of logical operators `and`, `or`, `not`. They are used in similar fashion to mathmatical operators.       
```Racket
(define var1 #t)
(define var2 #f)
(and var1 var2) ;will return false
```

   
# Data Structures and Libraries

>Strings in Racket are fixed length arrays of characters (like in C!) declared with double quotes.     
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

>Structs ([source](https://docs.racket-lang.org/guide/define-struct.html))   
>>#mutable, default Immutable   

>**Libraries**  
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
Racket is a multi-paradigm language that supports the following paradigms. It is most 
>Functional      
>Imperative       
>Logic   
>Meta      
>Modular   
>Object Oriented    
>Reflective  

# Under-the-hood  
> Racket is based on the scheme dialect of the lisp family which share the distinctive trait of "fully parenthesized prefix notation". This is why racket is written with operator first, than arguments. [source](https://en.wikipedia.org/wiki/Racket_(programming_language)) 

> Modules (Like in C)

# Allies Pros and Cons  
>>- [ ] Item 1       
>>- [x] Item 2  
>>- [ ] Item 3
  

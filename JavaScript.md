# Syntax & Semantics
> **Keywords**
>> _let_ (used to declare limited scope variables)
>> _var_ (used to declared a variable)        
>> _const_ (read only reference value - cannot be changed)   
>> _function_ (defines function in javascript)   
>> _continue_, _break_ (similar to python - allows you to control flow of loops)         
>> _async_ (defines a block of code that will return a promise automatically)     
>> _await_ (waits for a promise to be returned to execute - combine with async)        


> **Space and Line Brakes are not important**
>> keep your code spaced to your liking - mostly to improve readability.  
>> Finish lines with **;**  

> Printing to console    
>> console.log(); //Automatically does new line     
>> formatting `${}`    
>> formatter var definition --> see as Q1.   

> **Function Definitions** 
>> Declarations:   
>>> `function functionName(a) {`   
>>>    `return a+10;`   
>>> `} `   
     
>> Expressions:  
>>> `const func = **function** (a) {return a + 10};`   
>>> `const func = (a) => a + 10;`     

> **Comments**  
>> 
>> single line comments &rarr; // This is a single line comment     
>> multi line comments &rarr;  /* This is comment that can extend multiple lines */.      

> **Loops**
>> `for(let x in object){};` &rarr; similar to python      
>> `for(let i=0; i<someCondition; i++){}`   
>> `while(someCondition){}`     
>> `if/else` &rarr; similar to java.       
 

# Data Structures and Libraries
> **JavaScript has 5 primitive values** --> primitives are immutable. 
>> string. 
>> number. 
>> boolean. 
>> null. 
>> undefined.    

> **Everything in JavaScript is an Object.**  

> **Libraries** (contain pre-written snippets of code, like functions)    
>> JQUERY, simplifies HTML, DOM, CSS - Good for Web Development.   
>> REACT JS, helps developers build UI's - Most widely used and very "smart".     
>> D3.js, document manipulations based on data - Supports HTML, CSS, SVG.   
     
> **Frameworks** (contain full frameworks, that just need to be edited) 
>> Angular JS, used to create front end of web apps - Open Source.     
>> Bootstrap, used for front end-development - Open Source with lots of powerful built-ins.    
>> Vue.js, can be used as framework or library - Newer.      

> Importing Libraries     
>> Different libraries can define different sets of functions.   
>> write `const lib = require('./library')` to import a library
>> to use a function in the ./library write `lib.function()` &rarr; similar to an import as in python       
>>     

# Supported Paradigms 
> **Object Oriented Programming**
>> Everything in JavaScript that is not primitive is an object. Objects are written as key value pairs with keyword **let**.     
>> Objects are written in key value pairs (like a dictionary in python). As objects in java have attributes - objects in JavaScript have properties. Object.create() Add to object after creation by: objectName.attribute = value; Access properties like dictionary in Python object[property] will return value of said property. delete object[property];      

> **Functional Programming**
>> Programming that uses many reusable functions, **functions defined as seen above in Syntax and Semantics**.    
>> Shorter code, less error prone.     
  
> **Event Driven Programming**     
>> Flow of programming is determined by events (could be user events, timing events ect.)       
>> This is usually done in a loop (or event loop) where listeners wait for a specific action or set of actions     


> **Anonymous Functions**     
>> Functions without a name, that are often used as parameters for other functions or executed immediately after delcaration.   
>> Have multiple definitions that follow some of the same conventions as regular functions.      
>> Example:  `let add = (a,b) => a+b;`      
>> Example:  `(function() { console.log("Function Executed");})(); `  //Note : This will execute immediately due to the trailing (). 

> **Asynchronous Functions**   
>> Makes use of async and await key words (see Syntax and Semantics) to allow for asynchronous execution of code. A asynchronous function contain 'await' statements that do not execute until a promise is returned.    
>> Example:      
>> `async function functionName(){`    
>> `  //some statements `      
>> `  result = await promiseFromAnotherFunction();`  
>> `  //some statements `     
>> `}`  

# Under-the-hood
> **JIT** - Just in Time Compilation    
>> Comments on this topic
    
> **First-Class Functions**       
>> Allows you to assign functions to variables and pass them into other functions.      
>> Example :  

# Compare and Contrast
> **Comparison between Javascript and other programming languages!**  

| **Language** 	| Strength  	| General Performance    | Ease-of-Use   	| Comments   	|
|---	|---	|---	|---	|---	|
|  JavaScript 	| Website Development, Popular with Experienced Developers                   	|   	|   	|   	|
|  Python 	|   	|   	|   	|   	|
|  Java	|   	|   	|   	|   	|
|  C++  |       |       |       |       |       |
# RESOURCES & REFERENCES
[JavaScript Textbook](https://eloquentjavascript.net/)     
[Function Definitions ](https://www.w3schools.com/js/js_function_definition.asp)      
[JavaScript vs. Python](https://www.computer.org/publications/tech-news/build-your-career/5-reasons-javascript-is-still-better-than-python)     
[Arrays](https://www.w3schools.com/js/js_arrays.asp) 
[Libraries & Frameworks](https://generalassemb.ly/blog/what-is-a-javascript-library/)     
[Paradgims](https://ageek.dev/js-paradigms)   
[Anonymous Functions](https://www.javascripttutorial.net/javascript-anonymous-functions/)  
              
  
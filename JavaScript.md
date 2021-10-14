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

> **Printing to console**    
>> `console.log();` //Automatically does new line     
>> formatting `${}`    
>> You can also define a formatter function, using built in JavaScript functionality.  
>> Example:    
>> `var formatter = new Intl.NumberFormat('en-US', { `        
>>  `style: 'currency',`  
>>  `currency: 'USD',`      
>> `});`    
>> There are many parameters that can be modified. More options can be found here &rarr; [formatter information](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat).      

> **Classes**
>> You can define a class via declaration &rarr; think java classes.   
>> `class ClassName{`     
>> `constructor()`           
>> `}`         
>> You can access instance variables of a class via:      
>> `classInsance.instanceVariable;`       
>> There are private and public field declarations in Javascript like there are private and public instance variables in Java.    
>> public fields are declared in the class as `variable = 4;` where as private fields are declared in the class as `#variable = 4;`     
  

> **Function Definitions** 
>> Declarations:   
>>> `function functionName(a) {`   
>>>    `return a+10;`   
>>> `} `   
     
>> Expressions:  
>>> `const func = **function** (a) {return a + 10};`   
>>> `const func = (a) => a + 10;`     

> **Comments**       
>> single line comments &rarr; // This is a single line comment     
>> multi line comments &rarr;  /* This is comment that can extend multiple lines */.      

> **Loops**
>> `for(let x in object){};` &rarr; similar to python      
>> `for(let i=0; i<someCondition; i++){}`   
>> `while(someCondition){}`     
>> `if/else` &rarr; similar to java.       
 

# Data Structures and Libraries
> **JavaScript has 5 primitive values** &rarr; primitives are immutable. **Everything else in JavaScript is an Object.**        
>> string.   
>> number.    
>> boolean.     
>> null.     
>> undefined.           

> **Stacks in JavaScript**
>> It is acceptable to implement a stack in JavaScript using an array - push(item) and pop() functions exist in the language and will work as expected. You can also set up a Stack class in Javascript with a constructor, push and pop methods but these will just mask default push and pop functions.   
>> The push() and pop() methods have a time complexity of O(1). 
 

> **Queues in JavaScript**     
>> Queues are simple to implement. The enqueue method is analogous to the push(item) method and can be implemented by masking in a new function. The dequeue method is analogous to the shift() method.       
>> As with stacks, you can create your own queue class &rarr; this is the most efficient way as you can implement a O(1) dequeue method.    
>> The shift() methods has a time complexity of O(n) while the push() method still has time complexity O(1).     

> **Libraries** (contain pre-written snippets of code, like functions)    
>> JQUERY, simplifies HTML, DOM, CSS - Good for Web Development.   
>> REACT JS, helps developers build UI's - Most widely used and very "smart".     
>> D3.js, document manipulations based on data - Supports HTML, CSS, SVG.   
     
> **Frameworks** (contain full frameworks, that just need to be edited) 
>> Angular JS, used to create front end of web apps - Open Source.     
>> Bootstrap, used for front end-development - Open Source with lots of powerful built-ins.    
>> Vue.js, can be used as framework or library - Newer.      

> **Importing**        
>> Different libraries can define different sets of functions.   
>> write `const lib = require('./library')` to import a library
>> to use a function in the `./library` write `lib.function()` &rarr; similar to an import as in python                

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
>> This means that when a javascript program is run, it is compiled.    
>> The program is not compiled all at once, it is only compiled as it is executed. 
   
> **First-Class Functions**       
>> Allows you to assign functions to variables and pass them into other functions.   
>> In other words, this means that you can treat functions like any other variable of the language.
![Photo from: https://www.yazeedb.com/posts/learn-closures-in-6-minutes](https://www.yazeedb.com/media/imgs-closures-in-6-minutes/winnie.jpeg)       

> **Javascript Engines**     
>> Javascript uses engines to convert high level code to machine readable code using a compiler.     
>> Anyone can write a javascript engine and there are many different ways to do so.     
>> Popular engines include: V8 and Spider Monkey 
 

# Pros and Cons

| **Pros**                            	| **Cons**                                              |
|-------------------------------------	|---------------------------------------------------	|
| Good for Web Development            	| Different Browsers can Interpret Code Diffrently  	|
| Makes Interactive Web Pages         	| Client Side Security                              	|
| Popular with Experienced Developers 	|                                                   	|

>> Paragraph going into more details

# RESOURCES & REFERENCES
[JavaScript Textbook](https://eloquentjavascript.net/)     
[Function Definitions ](https://www.w3schools.com/js/js_function_definition.asp)      
[JavaScript vs. Python](https://www.computer.org/publications/tech-news/build-your-career/5-reasons-javascript-is-still-better-than-python)     
[Arrays](https://www.w3schools.com/js/js_arrays.asp) 
[Libraries & Frameworks](https://generalassemb.ly/blog/what-is-a-javascript-library/)     
[Paradgims](https://ageek.dev/js-paradigms)   
[Anonymous Functions](https://www.javascripttutorial.net/javascript-anonymous-functions/)  
[Engines](https://dzone.com/articles/how-javascript-engine-works)     
[Stacks & Queues](https://www.telerik.com/blogs/stack-queue-javascript)  
[Pros&Cons](https://www.freecodecamp.org/news/the-advantages-and-disadvantages-of-javascript/)      
[Formatter Information](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat)     
[Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)            
              
  
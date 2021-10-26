
***
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This journal outlines the basics of programming in **JavaScript (JS)**. It contains four distinct sections - Syntax & Semantics, Data Structures & Libraries, Supported Paradigms, Under-the-Hood - along with a Pro's and Con's section that contains my personal reflection on the language. Some trickier subsections contain in line resources. All references are linked at the end of the journal with their corresponding heading name as seen in the journal.  Enjoy! 😄  

***


# Syntax & Semantics
> **Keywords**
>> _let_ (used to declare limited scope variables)  &rarr; `let i = 0;`        
>> _var_ (used to declared a variable) &rarr; `var i = 0;`       
>> _const_ (read only reference value - cannot be changed) &rarr; `const i = 0;`  
>> _function_ (defines function in javascript)  &rarr; `function funcName(){...`     
>> _continue_, _break_ (similar to python - allows you to control flow of loops)         
>> _async_ (defines a block of code that will return a promise automatically)     
>> _await_ (waits for a promise to be returned to execute - combine with async)     

> **Equalities**       
>> `==` will consider two variables equal if they have the same value.      
>> `===` will only consider two variables the same if they have the sam value and type. 
>> `!=` will return True if variables are NOT equal.  
   
     
> **Space and Line Brakes are not important**
>> keep your code spaced to your liking - mostly to improve readability.  
>> Finish lines with **;**  

> **Printing to console**    
>> `console.log();` //Automatically does new line     
>> formatting `${}`    
>> You can also define a formatter function, using built in JavaScript functionality.    
>> There are many parameters that can be modified. More options can be found here &rarr; [formatter information](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat). 

     //Example Formatter 
     var formatter = new Intl.NumberFormat('en-US', {         
       style: 'currency',  
       currency: 'USD',      
     });
         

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
 

# Data Structures & Libraries
> **JavaScript has 6 primitive values** &rarr; primitives are immutable. **Everything else in JavaScript is an Object.** 
>> _Note: All primitive data types Number, String, and Boolean have primitive wrapper objects!_          
       
>> string.     
>>> String primitives are enclosed in one of the following &rarr; `"This is a string."` `'This is a string'`  ``This is a string.``.         
>>> Characters can be accessed using `str.charAt(index)` or `str[index]`.   
>>> There are lots of methods for strings. A few examples: `concat()`, `slice()`, `replace()`, `endsWidth()`.   
            
  
>> number.     
>>> Primitive wrapper object to represent integers and decimals. The number primitive represents integers and decimals in floating point values. You can express numbers in a variety of forms including, binary, hex and octal.     
>>> Number object has several properties that could be useful. For example: `Number.isSafe()` and `Number.isInteger()`.              
>>> This one is confusing see [documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) for more information.      
   
>> boolean.   
>>> True/False value in Javascript. Comparison expressions can evaluate to booleans `(15<=20) = True;`.     
>>> Using the Boolean wrapper class can become confusing, as a new Boolean object with value false will evaluate to true in an `if(bool)` statement. I would avoid using the wrapper class for simplicity.      
>>> _Like python_, everything with a value evaluates to True in Javascript. Everything that is undefined, null, empty or 0 evaluates to False.        
    
>> undefined.    
>>> This is the value of a variable that has been declared but not yet assigned. This can be useful in a program in if statements. If you only assign a variable in a specific flow of your code, you can check if it has been assigned at the current moment (example below).     
>>> `var i; //i = undefined`  
>>> `var x;`      
>>> `if(x === undefined){//do something};` &rarr; This will execute!    

 
>> symbol. 
>>> Use the built in `Symbol()` to return a primitive symbol datatype.      
>>> Newly added to Javascript in 2015 - main purpose is to use them as unique identifier keys in objects.    
>>> This is similar to the _uuid object in python_.       

>> bigint.  
>>> represents whole numbers larger than 2^53 - 1.    

> **Arrays in JavaScript**    
>> `const arr1 = ["Name1", "Name2" .... "Namei"];`.   
>> Like arrays in other languages, arrays in javascript hold lists of values - ideal for keeping track of values or iterating through values.   
>> You can access a value at a particular index with `array[index]`, continuing the example above `arr1[1]` returns `"Name2`. `array.length` will return the length of the array.

> **JSON in Javascript**      


      

> **Stacks in JavaScript**
>> It is acceptable to implement a stack in JavaScript using an array - `push(item)` and `pop()` functions exist in the language and will work as expected. You can also set up a Stack class in Javascript with a constructor, push and pop methods but these will just mask default push and pop functions. Note - no built in peek() methods is available for arrays.       
>> The `push()` and `pop()` methods have a time complexity of O(1).   
>>  
    //Example Stack                      
    const stack = [];     
    stack.push(1); //now stack = [1]      
    stack.push(2); //now stack = [1,2]     
    stack.pop(); //now stack = [1];       
 

> **Queues in JavaScript**     
>> Queues are simple to implement. The enqueue method is analogous to the `push(item)` method and can be implemented by masking in a new function. The dequeue method is analogous to the `shift()` method.       
>> As with stacks, you can create your own queue class &rarr; this is the most efficient way as you can implement a O(1) dequeue method. Note - no built in peek() methods is available for arrays.       
>> The `shift()` method has a time complexity of O(n) while the `push()` method still has time complexity O(1).        
>>        
     //Example Queue     
     const queue = [];     
     queue.push(1);      
     queue.push(2);      
     queue.push(3); //now queue = [1,2,3];      
     let x = queue.shift();       
     console.log(`${x}`);      
     $ 1            
 

> **Libraries** (contain pre-written snippets of code, like functions)    
>> JQUERY, simplifies HTML, DOM, CSS - Good for Web Development.   
>> REACT JS, helps developers build UI's - Most widely used and very "smart".     
>> D3.js, document manipulations based on data - Supports HTML, CSS, SVG.       
>> JEST is used for unit testing and integration testing in Javascript. It is quiet simple to implement and by following the Jest docs linked [here](https://jestjs.io/docs/getting-started) you can set up simple equivalence tests.       

     
> **Frameworks** (contain full frameworks, that just need to be edited) 
>> Angular JS, used to create front end of web apps - Open Source.     
>> Bootstrap, used for front end-development - Open Source with lots of powerful built-ins.    
>> Vue.js, can be used as framework or library - Newer.      

> **Importing**        
>> Different libraries can define different sets of functions.   
>> write `const lib = require('./library')` to import a library
>> to use a function in the `./library` write `lib.function()` &rarr; similar to an import as in python       
>> If you are importing a module you wrote, you must include a `module.exports = { vars, funcs, ect. }` in the file you are importing.    
>> Importing can take many shapes in JavaScript - another thing that can be done too many ways! Take a look at the Importing and Exporting references to find out more.     
        
               

# Supported Paradigms 
> Javascript allows users to use a variety of paradigms and combine paradigms for a multi-paradigm approach where needed.       

> **Object Oriented Programming**
>> Everything in JavaScript that is not primitive is an object. Objects are written as key value pairs with keyword **let**.     
>> Objects are written in key value pairs (like a dictionary in python). As objects in java have attributes - objects in JavaScript have properties. Object.create() Add to object after creation by: objectName.attribute = value; Access properties like dictionary in Python object[property] will return value of said property. delete object[property];      

> **Functional Programming**
>> Programming that uses many reusable functions, **functions defined as seen above in Syntax and Semantics**.    
>> Shorter code, less error prone.     
  
> **Event Driven Programming**     
>> Flow of programming is determined by events (could be user events, timing events ect.)       
>> This is usually done in a loop (or event loop) where listeners wait for a specific action or set of actions       

> **Imperative Programming**         
>> Javascript allows you to do tell the computer what to do using statements and variables.    
>> You can directly change the state of something in JavaScript. An example I saw was changing the colour of a background element directly through a few lines of code. If this was declarative, you would tell the computer you want to change the background and it would do it for you.         

> **Anonymous Functions**     
>> Functions without a name, that are often used as parameters for other functions or executed immediately after declaration.   
>> Have multiple definitions that follow some of the same conventions as regular functions.      
>> Example:  `let add = (a,b) => a+b;`      
>> Example:  `(function() { console.log("Function Executed");})(); `  //Note : This will execute immediately due to the trailing (). 

> **Asynchronous Functions**   
>> Makes use of async and await key words (see Syntax and Semantics) to allow for asynchronous execution of code. A asynchronous function contain 'await' statements that do not execute until a promise is returned.    
>> Example: 
             
    async function functionName(){    
       //some statements       
       result = await promiseFromAnotherFunction();  
       //some statements      
    }      


> **HTTP Requests** 
>> Javascript is able to do http requests seamlessly with XMLHttpRequests Module. This module follows a simple set up and allows you to interact with API through various endpoints.  Below is an example of an XMLHttpRequest set up in JS. For more see [here.](https://www.w3schools.com/xml/xml_http.asp)          
  
    const data = null;

    const xhr = new XMLHttpRequest(); //create XML object
    xhr.withCredentials = true;

    xhr.addEventListener("readystatechange", function () {
	    if (this.readyState === this.DONE) {
		    console.log(this.responseText);
                    //In here you can manipulate the responseText to get the info you need from the request
	    }
    });

    xhr.open("GET", "https://imdb8.p.rapidapi.com/ENDPOINT-YOU-ARE-TESTING");
    xhr.setRequestHeader("x-rapidapi-host", "imdb8.p.rapidapi.com");
    xhr.setRequestHeader("x-rapidapi-key", APIKEY);

    xhr.send(data);    
 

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
>> Anyone can write a javascript engine and there are many different ways to do so. The engine is the mechanism that generates the keyword `this`.            
>> Popular engines include: V8 and Spider Monkey       

> **Javascript Execution**
>> Initially during execution, every line of code is scanned and space is set aside for variables and functions.    
>> Even though every line of code is scanned for memory purposes, no code is executed until it is called **(See JIT)**. This means that sections fo your code may contain bugs that are un-caught with certain test cases. You cannot be sure that your code has good logic and syntax until every path of the code is tested.        
 

# Allie's Pros and Cons

| **Pros**  👍🏻                          | **Cons**  👎🏻                                             |
|-------------------------------------	|---------------------------------------------------	|
| Can execute statements without main method (no structure needed).  | There are many ways to do the exact same thing, this can be confusing.	|
| Easy web development like in Assignment Q3.         	| Wrapper classes can be confusing to work with and make primitives much more complicated than other languages.        |
| Popular language, so it is good to know for future projects or job opportunities. | Syntax is much stricter than Python (more similar to Java) -  I find it less user friendly.                                                	|

> I have never seen or written Javascript code, so I found this block to be a great learning experience. I enjoy that javascript does not need to be compiled (less work to test for me!) and I like the simplicity of being able to execute statements without setting up a main method structure. Having exposure to languages as popular as Javascript is always a good thing, as it allows me to contribute to different projects and in-turn makes me more employable.  
>         
> I find that Javascript is much less user friendly than Python. There are many different ways to do complete essentially the same task. For example, most primitive data types have wrapper classes. This means that you can declare a string 4 ways!! This makes reading other peoples code very confusing because they could be doing the same thing as you but following a different convention. The keywords let, var and const are not equivalent but for some use cases all three would be adequate. This can be frustrating for newer programmers as their code could work perfectly but could have small technical discrepancies. The syntax of Javascript is stricter than that of Pyhton. This is not a huge deal, but can lead to lots of small syntax errors.   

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
[Booleans ](https://www.w3schools.com/js/js_booleans.asp)              
[Symbols 1](https://levelup.gitconnected.com/everything-you-need-to-know-about-javascript-symbols-24650a163038)       [Symbols 2](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol)     
[Bigint](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt)      
[Imperative Programming](https://medium.com/weekly-webtips/imperative-vs-declarative-programming-in-javascript-25511b90cdb7)     
[JS Execution](https://gorillalogic.com/blog/understanding-javascript-under-the-hood/)       
[Arrays](https://www.w3schools.com/js/js_arrays.asp)      
[Importing](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)   
[Exporting ](https://developer.mozilla.org/en-US/docs/web/javascript/reference/statements/export)     
[undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)     
[Strict Equalities](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Strict_equality)     
[JEST](https://jestjs.io/docs/getting-started)            
[XML Requests](https://www.w3schools.com/xml/xml_http.asp)                  
     


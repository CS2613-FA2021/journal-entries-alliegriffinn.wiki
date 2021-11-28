***

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Welcome to my journal on the basics of Matlab. This journal covers Syntax & Semantics, Data Structures & Libraries, Supported Paradigms, Under-the-Hood and my personal thoughts on MatLab. The documentation at [mathworks](https://www.mathworks.com/help/matlab/) was my main resource for this project but you will find direct links to the documentation sprinkled throughout the journal. Enjoy! 😄  

***

# Syntax & Semantics

comments -> %. 
semicolons suppress output     
Plotting -> plot(), legend(), xlabel, ylabel, ect

# Data Structures and Libraries
Numeric Types ([source](https://www.mathworks.com/help/matlab/numeric-types.html))  
> Matlab has numeric types for signed and unsigned integers and floating point numbers. The default numeric type in matlab is double precision floating point - but you can specific to save numbers in a different format. Single precision floating point and integers take up less space then the default double precision.   

  
>**Floating Point**      
>> Below you will find examples of declaring different floating point numbers. Within the floating point class, matlab has predefined `realmax` and `realmin` as the largest and smallest possible floating point values. Anything outside of their bounds will be assigned to either +infinity or -infinity.    
```Matlab
x = 25.25; %this is a double precision floating point number by default  
z = double(y); %this converts variable y into a double type

s1 = single(25.25); this creates a single precision floating point number 
s2 = single(x); %converts x (double) to a single precision number
```
>**Integers** 
>>Matlab has 4 types of integers. Singed and unsigned 8 bit, 32 bit, and 64 bit. To store a number as an integer you must use one of EIGHT conversion functions. Each function starts with `int` or `uint` for unsigned - followed by the number of bits - Example: `int16`. Because converting from double to int involves rounding, matlab lets the user specify how they would like their double rounded with `ceiling`, `floor`, `round` and `fix`. Like for doubles there are specified max integer and min integer `intmax` and `intmin`.
```Matlab
x = 65.99; 
xInt = int16(x); %This rounds x to the nearest integer, giving xInt = 66. 
xIntFix = int16(fix(x)); % xIntFix = 65
```    

Characters and Strings ([source](https://www.mathworks.com/help/matlab/characters-and-strings.html))       
>Matlab has the ability to store text as either a character vector (single quotes) or string array (double quotes). String arrays have a large variety of built in functionality that allows you to create, concatenate, replace, pattern match, compare and split strings. To highlight a few important functionalities I have included a demo of the functions `join`, `contains`, `strcmp` and `split`. 
```Matlab
str1 = "Allie Griffin"; %this is a string
str2 = ["Allie", "Griffin"]; %string array 
charArr1 = 'Hello World!!'; %this is a character vector
fullName = join(str2); %now = "Allie Griffin"
pattern1 = "Gri"; 
ans = contains(str2, pattern1); %Will return a logical array [0, 1]
ans = strcmp(str1, fullName); %returns logical array [1]
path = "/desktop/CS2613/As4";
folders = split(path, "/"); %will return an array containing each folder as an element
```
Dates and Times ([source](https://www.mathworks.com/help/matlab/date-and-time-operations.html))          

Arrays ([source](https://www.mathworks.com/help/matlab/categorical-arrays.html))            

Tables ([source](https://www.mathworks.com/help/matlab/tables.html))         

Structures ([source](https://www.mathworks.com/help/matlab/structures.html))         

# Supported Paradigms
 
# Under-the-hood
* released in 1984.       
   

# Allie's Pros and Cons
| Pro's  👍🏻                                                                   	| Con's      👎🏻                                     	|
|------------------------------------------------------------------------------	|------------------------------------------------	|
| Great interactive documentation                                             	| Proprietary                            	|
| Easy for people with little understanding of programming concepts<br>to use  	| Expensive/Not accessible 	|
| Extensive built-in functionality for mathematical and economic concepts          |                                                	|

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Matlab is very easy to use. Its functional nature allows people with little understanding of programming concepts complete complicated mathematical tasks easily. For example - graphing equations or interpolating data is very easy with built in matlab functions. It can be hard to know what built in functionality to use - but matlab has very simple documentation that is easy to navigate and understand. I personally do not enjoy programming in matlab as much as I do in other languages (like Python, Javascript or C). I think this is because we use less abstraction in matlab and instead do "hands-on" calculations or graphing. The biggest downfall of matlab is its cost. Matlab is not open source and very expensive to purchase. This is not convenient and could be a hurdle for programmers.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Overall, I would not recommend matlab to a beginner programmer. I think it has its time and place (maybe in a workplace for complex calculations and numerical analysis) but does not teach/reinforce important programming concepts to the same extent of other languages. 
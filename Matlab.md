***

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Welcome to my journal on the basics of Matlab. This journal covers Syntax & Semantics, Data Structures & Libraries, Supported Paradigms, Under-the-Hood and my personal thoughts on MatLab. The documentation at [mathworks](https://www.mathworks.com/help/matlab/) was my main resource for this project but you will find direct links to the documentation sprinkled throughout the journal. Enjoy! 😄  

***

# Syntax & Semantics

**Comments**
>Single line comments in matlab start with a `%` block comments follow the form `%{ Comment Here %}`. Comments should be included in a script to increase readability and reuse-ability.     

**Semi-Colons** 
>In matlab semi-colons are used to supress output from lines of code. They are optional, but should be included where possible to make the output of the script understandable. This feature is great for debugging - as you can trace variables and their values.     
```Matlab
y = 3 + 4
%{
OUTPUT:
y = 
   7
%}

y = 3 + 4; %semi-colon included and therefore no output from the line when executed 
```  

**Scripts** ([source](https://www.mathworks.com/help/matlab/matlab_prog/scripts-and-functions.html))    
> Scripts are the simplest form of reusable code. They are a a series of lines that accomplish some task. Script files are saved with the extension `.m` and can be called from the command line by just typing the program name.    
```Matlab
%contents of script 'div.m'
x = 4; 
y = 8; 
answer = x/y %when run - will print out this answer

%on command line type `div` to run this program
```

**Functions** ([source](https://www.mathworks.com/help/matlab/matlab_prog/scripts-and-functions.html))   
> To make a script more functional and reusable you can change it into a function, that accepts inputs and returns an expected output. In matlab, functions start with the keyword `function` and end with the keyword `end`. A function should be saved in file that is named `fucntionName.m` and can then be used in a calling script by calling `ans = fucntionName(inputs)`. Below is a toy example to illustrate how a function can be used and reused. 
```Matlab
%div.m function file 
function answer = div(x,y)
answer = x/y;
end 

%in calling program
answer = div(20, 20); %answer should return 1
answer2 = div(20, 10); 
``` 
**Loops**
>**for** - Matlab has for loops that can be sued similarly to how they are used in other languages. You can either loop for a vector of values or from some starting value to a finite finishing value (inclusive). 
```Matlab
for val = 0:1:10
   disp(val) %prints 0 1 2 3 4 5 6 7 8 9 10 
end
```    

>**while** - A loop that repeats until some condition is met - very similarly to any other language. 
```Matlab
n = 0; 
top = 5; 
runningTotal = 0;
while(n!= (top+1))
  runningTotal = runningTotal + n;
  n = n + 1; 
end
disp('Sum: ' + runningTotal)
``` 

**Display**
>To display anything in matlab use the keyword `disp()`. Be careful not to suppress the output of a `disp()` with a semi-colon. 
```Matlab
disp("Hello")
%outputs Hello to the command window
``` 

**Plotting** ([source](https://www.mathworks.com/help/matlab/ref/plot.html) & [source](https://www.mathworks.com/help/matlab/creating_plots/types-of-matlab-plots.html))   
> Matlab is a very powerful tool that can produce a variety of plots with a large selection of add-ons. Examples of plots in matlab include `scatter`, `bar`, `plot`, `histogram` among many. You can change all line widths and all point sizes shapes and colours. You can also choose to include a `legend`, `ylabel`, `xlabel` and `title`. To plot multiple sets of data on the same graph you can use `hold on` after the original graph and then `hold off` after you have plotted all data. Below is an example of a plot from [mathworks](https://www.mathworks.com/help/matlab/creating_plots/combine-multiple-plots.html) that shows some important functionality. 
```Matlab
%example from mathworks.com
x = linspace(0,10,50);
y1 = sin(x);
plot(x,y1)
title('Combine Plots')

hold on

y2 = sin(x/2);
plot(x,y2)

y3 = 2*sin(x);
scatter(x,y3) 

hold off %output of plot below
```
![Plot of sin functions from mathworks.com](https://www.mathworks.com/help/examples/graphics/win64/CombinePlotsTiledLayoutExample_01.png)

# Data Structures and Libraries
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Matlab has a large variety of data types and structures with great built-in functionality. Below are some data structures that I think are particularly helpful for novice programmers. 


**Matrices and Arrays** ([source](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html))        
>Matlab is made to operate to operate on arrays and matrices. No matter what kind of data you are storing, matlab always uses multi dimensional arrays. Arrays are defined with square brackets and semicolons for separating rows of the matrix. Pretty much any operator can be used on a matrix as a whole but special functions for matrices do exist.  Examples are `zeros()`, and the transpose operator `'`.       
```Matlab
array1Dim = [1 2 3 4]; %1X4 matrix
array2Dim = [1 2 3; 4 5 6; 7 8 9]; %3X3 matrix

updatedArray = array1Dim + 10; 
disp(updatedArray) 
%{
10 12 13 14
%}

array1Dim' %prints array1Dim as a column vector
n = zeros(1, 5) %prints -> 0 0 0 0 0
```


**Numeric Types** ([source](https://www.mathworks.com/help/matlab/numeric-types.html))  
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
>>Matlab has 4 types of integers. Singed and unsigned 8 bit, 16 bit, 32 bit, and 64 bit. To store a number as an integer you must use one of EIGHT conversion functions. Each function starts with `int` or `uint` for unsigned - followed by the number of bits - Example: `int16`. Because converting from double to int involves rounding, matlab lets the user specify how they would like their double rounded with `ceiling`, `floor`, `round` and `fix`. Like for doubles there are specified max integer and min integer `intmax` and `intmin`.
```Matlab
x = 65.99; 
xInt = int16(x); %This rounds x to the nearest integer, giving xInt = 66. 
xIntFix = int16(fix(x)); % xIntFix = 65
```    

**Characters and Strings** ([source](https://www.mathworks.com/help/matlab/characters-and-strings.html))       
>Matlab has the ability to store text as either a character vector (single quotes) or string array (double quotes). String arrays have a large variety of built in functionality that allows you to create, concatenate, replace, pattern match, compare and split strings. To highlight a few important functionalities I have included a demo of the functions `join`, `contains`, `strcmp` and `split`. 
```Matlab
str1 = "Allie Griffin"; %this is a string
str2 = ["Allie", "Griffin"]; %string array 
charArr1 = 'Hello World!!'; %this is a character vector
pattern1 = "Gri"; 

fullName = join(str2); %now = "Allie Griffin"
ans = contains(str2, pattern1); %Will return a logical array [0, 1]
ans = strcmp(str1, fullName); %returns logical array [1]

path = "/desktop/CS2613/As4";
folders = split(path, "/"); %will return an array containing each folder as an element
```
**Datetime** ([source](https://www.mathworks.com/help/matlab/date-and-time-operations.html))     
>Matlab supports datetime data types that represent a point in time. You can specify "now" by using the `datetime` function. There is a large list of possible inputs for for the datetime function that allow you to specify a variety of things (as seen below). Matlab has lots of built-in functionality for datetime data types including splitting datetime data types (by date or time) and converting to other data types. Below is a small look into datetime functionality. There is much more information [here](https://www.mathworks.com/help/matlab/date-and-time-operations.html).  
```Matlab
t = datetime('yesterday','TimeZone','local','Format','d-MMM-y HH:mm:ss Z'); %t = 1-Sep-2021 10:20:52 -0400
t1 = datetime; %right now 

yearData = year(t); %gets only the year from datetime data, similar functionality for day, hour, minute, second ect. 
stringDate = string(t1); %returns string type
```    

**Structures** ([source](https://www.mathworks.com/help/matlab/structures.html))  
>Like in other programming languages we have seen (Racket in this course and C in other courses) matlab allows for programmer defined structures. Structures are easy to define in matlab using either the keyword `struct` or dot notation. There is some built in functionality to manipulate structures like `getfield`, `setfield` and `isstruct`. Below is some sample functionality of structures. These are great tools to use for abstracting your code and reducing cognitive load. 
```Matlab
person.firstname = "Allie"; %one definition of a structure
person.lastname = "Griffin; 
person.age = 99; 
ageVar = getfield(person, age); %ageVar = 99

person1 = struct(fn, "Joe", ln, "Mama", age, 32); %now there is a person structure with 3 fields
person1.age = 33; %now person has a new value for its age field 
isstruct(person) %prints 1 (true)
```  

**Tables** ([source](https://www.mathworks.com/help/matlab/tables.html))   
>Tables in matlab hold column-oriented data. You can use the `table` keyword to combine arrays and you can access table data similarly to how you access structures - with `table.columnName` syntax. Below is an example taken directly from [mathworks](https://www.mathworks.com/help/matlab/ref/table.html) that illustrates the benefits of tables in matlab. 
```Matlab
LastName = {'Sanchez';'Johnson';'Li';'Diaz';'Brown'};
Age = [38;43;38;40;49];
Smoker = logical([1;0;1;0;1]);
Height = [71;69;64;67;64];
Weight = [176;163;131;133;119];
BloodPressure = [124 93; 109 77; 125 83; 117 75; 122 80];
T = table(LastName,Age,Smoker,Height,Weight,BloodPressure)

%{
T=5×6 table
     LastName      Age    Smoker    Height    Weight    BloodPressure
    ___________    ___    ______    ______    ______    _____________

    {'Sanchez'}    38     true        71       176       124     93  
    {'Johnson'}    43     false       69       163       109     77  
    {'Li'     }    38     true        64       131       125     83  
    {'Diaz'   }    40     false       67       133       117     75  
    {'Brown'  }    49     true        64       119       122     80  
%}

meanAge = mean(T.age); %returns the mean age from the age column
```
**Libraries** ([source](https://www.mathworks.com/help/matlab/matlab_oop/scoping-classes-with-packages.html) & [source](https://www.mathworks.com/help/simulink/libraries.html#:~:text=A%20block%20library%20is%20a,from%20the%20Simulink%20Library%20Browser.))  
>When installing matlab, you have the choice to install a variety of libraries (packages) that all contain different functions, variables, and classes. This is probably the easiest way to get all functionality into your development environment - but matlab also supports `import` statements. Import statements follow the syntax - `import PackageName.ClassName`.   
>Interestingly, matlab allows programmers to import libraries from other languages and use their functionality in programs. For example, a matlab user could choose to import the Java Currency class. 
```Matlab
import java.util.Currency % can now use currency methods and constants in your script
methods Currency %will list all available methods in the currency class
```
>To use lines of code from a different file in your matlab script, you must ensure that the code is in a file with the extension `.m`, that the .m file you want to use in in yoru working directory, and that you include the name of the .m file in your executing program. 

# Supported Paradigms
Matlab is a multi-paradigm language that supports the following 4 paradigms:     

**Functional** ([source](https://www.mathworks.com/matlabcentral/fileexchange/39735-functional-programming-constructs?s_tid=srchtitle))    
> Matlab allows for functional programming by facilitating function files and anonymous functions. This functions are self contained and can accept input variables to produce an output. Below is an example of an anonymous function. 
```Matlab  
min_and_mean = @(x) [min(x), mean(x)];
min_and_mean([3 4 1 6 2])
%{
ans = 
1 3.2
%}   
```  
**Imperative** ([source](https://ptolemy.berkeley.edu/eecs20/week3/declarative.html))
>Imperative programming is a paradigm that uses statements to change a programs state. **A subset of this is procedural programming** - as seen below. See the short example below to illustrate imperative programming in matlab. 
```Matlab
y = sin(x)/x; %defines a procedure for computing y given x
```  

**Procedural** ([source](https://www.mathworks.com/help/matlab/matlab_oop/why-use-object-oriented-design.html))
>As in any language that supports procedural programming, matlab supports representing data as individual variables or fields in a structure and then calling a series of functions passing in the data, until you eventually achieve the desired state. In the source linked above, mathworks proposes using OOP in matlab (described below) instead of procedural programming. They state that OOP reduces redundancy and better manages internal state of the data. _Procedural programming still has a place in smaller less complex programs - but every programmer should consider OOP for their complex projects_.          

**Object-Oriented** ([source](https://www.mathworks.com/products/matlab/object-oriented-programming.html) & [source](https://www.mathworks.com/company/newsletters/articles/introduction-to-object-oriented-programming-in-matlab.html))   
>Matlab allows you to define classes (that work as objects) _very similarly to the way it allows you to define structs_. The classes are a combination of variables and functions defined in a their own file that can imported and reused in different scripts. Similarly to Java, matlab allows you alter the permissions to certain data with keywords like `private`, `protected` and `public`. Below is a simple example of a class file that could be used to implement OOP with matlab.   
```Matlab
%in person.m file
classdef person
  properties(Constant)
    species = homosapien;
  end
  properties
     firstname
     lastname
     age
     gender
  end
end

%in main
p = person;
class(p); %prints person
p %prints all properties of a person object
p.age = 100; %sets a field of an object
``` 
 
# Under-the-hood  
* Matlab is an interpreted language. This means that matlab's implementation executes instructions directly and freely with no compilation. This is done in one step only. Matlab is compiled at run-time - this is unlike C which is debugged during compilation. This makes writign and running programs simple and easy to do, but the programs are often slower to execute than in a compiled language.  ([source](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html) & [source](https://www.geeksforgeeks.org/difference-between-compiled-and-interpreted-language/)) 

* Mathworks has a product called the MATLAB Compiler, that can compile code to be used directly at another time. This allows programmers to make web apps and stand alone applications with matlab! Mathworks has a variety of products in this suite that allow users to choose how they want their application to look and feel. One option is to include Microsoft Excel add-ins. Extensive information and video how to's can be found here: [source](https://www.mathworks.com/products/compiler.html).    

* Matlab has its own development environment with a slew of helpful features.
> * **Command Window:** Where you can type lines of code that you want to execute immediately. This is particularly helpful when you are using matlab like a calculator and do not need to reuse code.        
> * **Address Bar:** The address bar is that the top of the development environment and it tells you your current working path. It is interactive, so you can click a folder to move backwards and change your working directory. This is very helpful to keep track of where you are working.    
> * **File Tree:** To the left of the development environment, there is a full display of all files in your working directory. .m files are highlighted and can be clicked to open. You can also use the file tree to navigate through folders to your source code. The file tree is compatible with git - and will show the status of your files if set up properly. 
> * **Script Editor:** This is the "star" of the environment. It is where .m files will open and where you can edit your scripts. You can have multiple files open at once - they will be kept in a tab structure. 
> * **Workspace Window:** This is where all globally defined variables and their values are held. This is particularly helpful when debugging programs.       


# Allie's Pros and Cons
| Pro's  👍🏻                                                                   	| Con's      👎🏻                                     	|
|------------------------------------------------------------------------------	|------------------------------------------------	|
| Great interactive documentation                                             	| Proprietary - You cannot examine the source code                           	|
| Easy for people with little understanding of programming concepts<br>to use  	| Matlab is Expensive and therefore not accessible 	|
| Extensive built-in functionality for mathematical and economic concepts          |                                                	|

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Matlab is very easy to use. The nature of Matlab allows people with little understanding of programming concepts complete complicated mathematical tasks easily. For example - graphing equations or interpolating data is very easy with built in matlab functions. It can be hard to know what built in functionality to use - but matlab has very simple documentation that is easy to navigate and understand. I personally do not enjoy programming in matlab as much as I do in other languages (like Python, Javascript or C). I think this is because I have used less abstraction in matlab and instead do more "hands-on" calculations or graphing. The biggest downfall of matlab is its cost. Matlab is not open source and very expensive to purchase. This is not convenient and could be a hurdle for programmers.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Overall, I would not recommend matlab to a beginner programmer. I think it has its time and place (maybe in a workplace for complex calculations and numerical analysis) but does not teach/reinforce important programming concepts to the same extent as other languages. 
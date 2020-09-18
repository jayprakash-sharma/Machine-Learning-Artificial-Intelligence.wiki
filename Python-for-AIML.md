## 1. Python Keywords
* Keywords are the reserved words in python.
* We can't use a keyword as a variable name, function name, or any other identifier.
* Keywords are case sensitive.  
Example:  
['False', 'None', 'True', 'and', 'as', 'assert', 'async', 'await', 'break', 'class', 'continue', 'def', 'del', 'elif', 'else', 'except', 'finally', 'for', 'from', 'global', 'if', 'import', 'in', 'is', 'lambda', 'nonlocal', 'not', 'or', 'pass', 'raise', 'return', 'try', 'while', 'with', 'yield']
Total number of keywords  35
## 2. Identifiers
The identifier is the name given to entities like class, functions, variables, etc. in Python. It helps to differentiate one entity from another.
Rules for Writing Identifiers:
* Identifiers can be a combination of letters in lowercase (a to z) or uppercase (A to Z) or digits (0 to 9) or an underscore (_).
* An identifier cannot start with a digit. 1variable is invalid, but variable1 is perfectly fine.
* Keywords cannot be used as identifiers.
* We cannot use special symbols like !, @, #, $, % etc. in our identifier.
## 3. Python Comments
* Comments are lines that exist in computer programs that are ignored by compilers and interpreters.
* Including comments in programs makes code more readable for humans as it provides some information or explanation about what each part of a program is doing.
* In general, it is a good idea to write comments while you are writing or updating a program as it is easy to forget your thought process later on, and comments written later may be less useful in the long term.
* In Python, we use the hash (#) symbol to start writing a comment.  
Example:  
`#Print Hello, world to console`  
`print("Hello, world")`  
Output: Hello, world
## 4. Python Indentation
* Most of the programming languages like C, C++, Java use braces { } to define a block of code. Python uses indentation.
* A code block (body of a function, loop, etc.) starts with indentation and ends with the first unindented line. The amount of indentation is up to you, but it must be consistent throughout that block.
* Generally four whitespaces are used for indentation and is preferred over tabs.
* Indentation can be ignored in line continuation. But it's a good idea to always indent. It makes the code more readable.Example:  
`for i in range(5):`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print(i)`  
Output:  
0  
1  
2  
3  
4
## 5. Variables
* A variable is a location in memory used to store some data (value).
* They are given unique names to differentiate between different memory locations. The rules for writing a variable name is the same as the rules for writing identifiers in Python.
* We don't need to declare a variable before using it. In Python, we simply assign a value to a variable and it will exist. We don't even have to declare the type of the variable. This is handled internally according to the type of value we assign to the variable. Example:  
`#We use the assignment operator (=) to assign values to a variable.`  
`a = 10`  
`b = 5.5`  
`c = "ML"`
## 6. Data Types
Every value in Python has a datatype. Since everything is an object in Python programming, data types are actually classes and variables are instance (object) of these classes. We can use the type() function to know which class a variable or a value belongs to and the isinstance() function to check if an object belongs to a particular class.
* Numbers: Integers, floating-point numbers, and complex numbers fall under the Python numbers category. They are defined as int, float, and complex class in Python. Example:  
`a = 5`
* Boolean: Boolean represents the truth values False and True. Example:  
`a = True`
* Python Strings: A string in Python consists of a series or sequence of characters - letters, numbers, and special characters. We can use single quotes or double quotes to represent strings. Example:  
`s = "This is PAW course"`
* Python List: List is an ordered sequence of items. It is one of the most used data type in Python and is very flexible. All the items in a list do not need to be of the same type. Declaring a list is, Items separated by commas are enclosed within brackets [ ]. Lists are mutable, meaning, the value of elements of a list can be altered. Example:  
`a = [10, 20.5, "Hello"]`
* Python Tuple: Tuple is an ordered sequence of items the same as the list. The only difference is that tuples are immutable. Tuples once created cannot be modified. Example:  
`t = (1, 1.5, "ML")`
* Python Set: Set is an unordered collection of unique items. Set is defined by values separated by a comma inside braces { }. Items in a set are not ordered. We can perform set operations like union, intersection on two sets. Set have unique values. Example:
`a = {10, 30, 20, 40, 5}`
* Python Dictionary: Dictionary is an unordered collection of key-value pairs. In Python, dictionaries are defined within braces {} with each item being a pair in the form key:value. Key and value can be of any type. Example:  
`d = {'a': "apple", 'b': "bat"}`

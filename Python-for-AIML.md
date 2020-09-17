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
<code>#Print Hello, world to console</code>  
<code>print("Hello, world")</code>  
<code>Output: Hello, world</code>
## 4. Python Indentation
* Most of the programming languages like C, C++, Java use braces { } to define a block of code. Python uses indentation.
* A code block (body of a function, loop, etc.) starts with indentation and ends with the first unindented line. The amount of indentation is up to you, but it must be consistent throughout that block.
* Generally four whitespaces are used for indentation and is preferred over tabs.
* Indentation can be ignored in line continuation. But it's a good idea to always indent. It makes the code more readable.  
Example:  
<code>for i in range(5):</code>  
  <code>print(i)</code> 
<code>Output</code>  
<code>0</code>  
<code>1</code>  
<code>2</code>  
<code>3</code>  
<code>4</code>

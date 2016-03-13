Welcome to the scala wiki!
# Functional programming 

* It allows programmers to write few lines of code when compared to imperative languages. 
* For example, a task that requires 100 lines in java may require only 10 or 20 lines of code in scala 
* Scala makes it easier to write multi threaded programs 
* It helps to write robust code. 

## Variables 
* Mutable - var  (discouraged)
* Immutable - val

## Functions 
* Are first class citizens in FP. (FP - Functional Programming) 
* A function in FP is - which takes inputs and provide outputs. 
* It can be assigned to variable 
* It can used inside a function
* It can be passed as a input to another function. 

	
## Methods 
* They are similar to functions in FP. 
* The only difference is, method is member of a object. It has access to all the members of object. 

## Local Function 
* A function inside another function is a local function. 
* It has access to all the members defined with in the function. 

## Higher Order Functions / Methods 
* A method which accepts  another method as a parameter is a higher order method. 
* A function which accepts another function as a parameter is a higher order function.
* It avoids code duplication. 

	 
## Function Literals 
* Function literal are unnamed or anonymous function in source code. 
* It can be used in application just like a string literal 
* It can be passed as an input to a higher order function or method. 
* It can be assigned to a variable. 
	Example 
	Singe statement in function body	 (x :Int) => { x + 100 }   
	If only one statement, ignore curly braces. 	(x : Int) => x +100  
	Function literals in Higher order functions 	Val code = encode (10, (x :Int) => x+100) 
	
## Closures
* They are similar to function literals. But, they accept a parameter which doesn’t belongs to either function literal or local varible. 
	
## Classes 
* It represents a entity with properties and behavior
* It is mutable data structure. 

## Objects 
* An Object has a state, which changes with time.

## Singletons 
* A class that can be instantiated only once. 
* Keyword "object"  in scala defines a singleton class.

## Case Classes 
* A case class is a class with a case modifier. 

## Pattern Match 
* It is similar to switch in imperative languages. 
* It is used to replace multileve if-else statement. 
* Scala uses keyword "match" instead of switch. 

	

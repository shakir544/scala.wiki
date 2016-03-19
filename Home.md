Welcome to the scala wiki!!!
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

> Example 
    
    def fun(param1 :Int, func : (Int)=>Int):Int = 
    { 
       val inc = param1 +100
       val result = func(inc) 
       result
    } 
	 
## Function Literals 
* Function literal are unnamed or anonymous function in source code. 
* It can be used in application just like a string literal 
* It can be passed as an input to a higher order function or method. 
* It can be assigned to a variable. 

> Example 

    (x :Int) => { x + 100 }   
    (x : Int) => x +100  
    Val code = encode (10, (x :Int) => x+100) 
	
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

## Operators 
* Scala doesn't have builtin operators. 
* In scala, every data type is a class. Every operator is a method of a class. 

> Consider the follow example 

    val x = 10 
    val y = 20 
    val z = x + y

* "+" is not a built in operation in scala. It is a method defined in class Int. 

> Example 

    val z = x.+(y)

## Traits
* Trait represents an interface in java.

> Example 

     trait Shape { 
       def area(): Int
     } 
     class Square(length:Int) extends Shape { 
       def area = length * length
     } 
     class Rectangle(length:Int, breadth:Int) extends Shape { 
       def area = length * breedth 
     } 
     val square = new Square(10)
     val area = square.area

## Tuples 
* Tuples in scala are containers for storing two or more elements of different types. 
* The data in tuples are immutable. 
* The data in tuples cannot be modified, once created. 

> Syntax 

    val twoElements = ("544", true) 
    val threevalues = ("1","cs",true)

> Access data in tuples 

    val firstElement = twoElements._1
    val secondElement = twoElements._2

* The index starts from 1. [Note : not like in java which starts with 0] 

## Collections 

* A collection is a container. It can have zero or more elements. 
* It provides a higher level abstraction for working with data. 
* With a easy-to-use interface, it eliminates the need to manually iterate or loop over the data elements. 

+ Scala collections are broadly classified into three categories. 

1. Sequences 
2. Sets 
3. Maps 

### Sequences 

+  A sequence represents a collection of elements in a specific order. 

#### Array 

+ An Array is an index based sequence of elements.
+ All the elements in the array of same type. 
+ It is  a mutable data structure.
+ The elements in the array can be updated. 
+ We cannot add new elements in the array, once after it is created. 
+ Elements in array are accessed in constant time. 
+ Arrays have zero-base index. 

> Example 

    val arr = Array(10,20,30,40) 
    arr(0)= 544
    val first = arr(0) 

##### Basic operations 

+ Fetch an element by its index 
+ update an element using its index 

### Higher Order function on Collection classes 

+ The real power of scala collections come from their higher order functions. 
+ Higher order functions - A function which take another function as input. 

#### Map 

+ The map method of a scala collection applies its input function to all the elements in the collection and another collection. 
+ It builds a new collection by applying a function on all the elements of the collection. 

> Example 

    val xs = List(1,2,3,4)
    val ys = xs.map(x => x *10.0) 

#### FlatMap 

+ FlatMap is similar to map. 
+ The flatmap method returns a flattend collection. 

> Example 

    val line = "Scala is easy to learn lang" 
    val space = " " 
    val words = line.split(space) 
    // use flatmap to flatten the collection 
    val arrayOfChars = words.flatMap(_.toList) 

#### Filter 

+ Filter method applies a condition to each element in a collection and returns another collection. 
+ It returns the elements only where the condition is true. 

> Example 

    val xs = (1 to 100).toList 
    val even = xs.filter(x => x%2 ==0) 

#### foreach 

+ The foreach method calls the function for each elements but doesnt return any thing. 

> Example 

    val words = "Scala is easy" 
    words.foreach(println) 

#### reduce 

+ reduce method returns a single value. 






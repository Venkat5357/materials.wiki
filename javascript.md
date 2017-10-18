* [Objects&prototype](https://github.com/Venkat5357/materials/wiki/JavascriptObject&prototypes)

Javascript = ECMAScript + DOM(Document Object Model) + BOM (Browser Object Model)

BOM(Browser Objet Model):- allows JavaScript to "talk to" the browser.


Variables:
* global variables belong to the window object
* local variable can only be used inside the function where it is defined
* Global and local variables with the same name are different variables. Modifying one does not modify the other.
* Variables created without the keyword var, are always global, even if they are created inside a function.
* a function without a name is called an anonymous function.

**difference between undefined and not defined?**
if we try to reference a variable which is neither declared nor defined - then the result is not defined.
when we try to access a variable that is declared but not assigned any value - then the result is  undefined

* functions are objects in JavaScript, you can pass functions to other functions as variables.

** CallBack function:
* function that is passed as a parameter to another JavaScript function, and the callback function is run inside of the function it was passed into.

**Closure:**
* A closure is a function defined inside another function (called the parent function), and has access to variables that are declared and defined in the parent function scope.
*It makes it possible for a function to have "private" variables. 
* using self invoking anonymous function (IIFE) you write closures.
closure has access to variables in three scopes:
Variables declared in their own scope,parent function scope and global namespace.

* Global variables can be made local (private) with closures.
* It makes it possible for a function to have "private" variables.

** == vs ===
* “==” checks only for equality in value whereas “===” returns false if either the value or the type of the two variables are different.
**EventLoop:**
* Event Loop is a queue of callback functions. When an async function executes, the callback function is pushed into the queue. The JavaScript engine doesn't start processing the event loop until the code after an async function has executed


**What is the drawback of creating true private methods in JavaScript?**
Ans: they are very memory-inefficient, as a new copy of the method would be created for each instance.

* How to empty an arraylist in javascript
* Ans : 
* Method 1 : arrayList = [] - will set the variable arrayList to a new empty array but if you have referenced this array from another variable, then the original reference array will remain unchanged.
* Method 2 : arrayList.length = 0; - will clear the existing array by setting its length to 0. This way of emptying the array also updates all the reference variables that point to the original array.
* Method 3 : arrayList.splice(0, arrayList.length); - implementation above will also work perfectly. This way of emptying the array will also update all the references to the original array.

* How do you check if an object is an array or not?
* Ans  - best way to find out whether or not an object is an instance of a particular class is to useObject.prototype.toString.If you are using jQuery, then you can also use the jQuery isArray method.but isArray internally uses toString.

* Javascript Hoisting:

* Hoisting is JavaScript's default behavior of moving all declarations to the top of the current scope (to the top of the current script or the current function).
* JavaScript only hoists declarations, not initialization.

* instance of operator checks the current object and returns true if the object is of the specified type.

** Self Invoking Anonymous Function or (IIFE-Immediately invoked function expression):
* self-invoking function is function which invokes itself immediately.
* A self-invoking anonymous function runs immediately when we define it and doesn't have any name at all.Syntax : 
(function() {
  console.log("Self-Invoking function code logic ");
})();
* used to write closures.
* enables you to execute code once without cluttering the global namespace (without declaring any globals).

* JavaScript Array Unshift(), Shift(), Push(), And Pop():
* push() -  allows to add one or more elements to end of array.
* unshift() -  allows to add  one or more elements to the beginning of an array. 
* pop() - method pulls the last element off of the given array and returns it.
* shift() - method pulls the first element off of the given array and returns it.
* splice() - used for adding or removing elements from an array or can be be used to add elements in the middle of an Array.When using splice to add elements to an array, the second argument would be zero
ex:ar.splice(3, 0, 'a', 'b', 'c'); SYNTAX: array.splice(index, howmany, item1, ....., itemX)

Variable typing : 
* used to assign a number to a variable and then assign string to the same variable.

** Explain window.onload and onDocumentReady?

* The onload function is not run until all the information on the page is loaded. This leads to a substantial delay before any code is executed.
* onDocumentReady loads the code just after the DOM is loaded. This allows early manipulation of the code.

Prototypes:

* important aspect of objects in javascript.
* adds inheritance type of functinality to javascript object.


object.create function used in creating objects and specifying the objects prototype.

object.defineProperty function that lets us specify our own properties onto objects.

* we can access object properties with dot notation or with square brackets and the property name as a string.


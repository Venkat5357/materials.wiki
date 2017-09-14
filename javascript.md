* global variables belong to the window object
* local variable can only be used inside the function where it is defined
* Global and local variables with the same name are different variables. Modifying one, does not modify the other.
* Variables created without the keyword var, are always global, even if they are created inside a function.
* The function above is actually an anonymous function (a function without a name).


Closure:
* Global variables can be made local (private) with closures.
* A closure is a function having access to the parent scope, even after the parent function has closed.
* It makes it possible for a function to have "private" variables.
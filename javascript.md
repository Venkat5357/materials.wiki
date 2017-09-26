* global variables belong to the window object
* local variable can only be used inside the function where it is defined
* Global and local variables with the same name are different variables. Modifying one, does not modify the other.
* Variables created without the keyword var, are always global, even if they are created inside a function.
* a function without a name is called an anonymous function.


Closure:
* Global variables can be made local (private) with closures.
* A closure is an inner function having access to the parent scope variables, even after the parent function has closed.
* It makes it possible for a function to have "private" variables.

In JavaScript, there are two sets of equality operators. The triple-equal operator === behaves like any traditional equality operator would: evaluates to true if the two expressions on either of its sides have the same type and the same value. The double-equal operator, however, tries to coerce the values before comparing them. 
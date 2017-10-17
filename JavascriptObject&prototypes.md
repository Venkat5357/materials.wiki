Creating JavaScript Objects:
* using object lirerals - simply define properties and their values inside braces {} - easiest and commonly used way to create objects in javascript.
* using constructor functions with new keyword.
* using object.create(Object.prototype,{set properties inside curly braces}) - 
* both object literals and constructor funtions internally uses object.create to create new function.
* using es6 classes.

Object Properties:
* to access object properties you can use . notation or bracket notation(ex: cat.name or cat['name']).

property descriptor:
* every property has a property descriptor that we can use to see th attributes of that property
* Object.getOwnPropertyDescriptor(cat,'name')- where cat is the object in this ex.

* Object.freeze() - prevent object from being changed.
* Object.keys - returns an array with all the properties of that object.
* use for in loop to loop over each of the property in any object.
* use JSON.stringify(cat) - serialize the cat object to JSON.

Property Attributes:
Writable Attribute:
* allows to define whether the property value can be changed from it's intial value.
* you can change the property attributes using the Object.defineProperty method (Ex: Object.defineProperty(cat,'name',{writable:false})).

Enumerable Attribute:
* by default properties on an object are enumerable.
* setting enumerable to false make the property does not show up in the object keys.
* setting enumerable to false affects JSON serialization of the object.
* note that you can still look at the property with bracket notation.
* setting enumerable to false does not change the ability to look at the property.
ex: Object.defineProperty method (Ex: Object.defineProperty(cat,'name',{enumerable:false})).
* memebers of classes are not ebumerable by default.

Configurable Attribute: 
* locks down a property to prevent certain attributes from being changed.
* also prevents the property from being deleted from the object.
* Object.defineProperty method (Ex: Object.defineProperty(cat,'name',{configurable:false})). 
* once you made a property non-configurable you can't make it configurable again however still you can change the writable attribute.

Getters and Setters:
* attributes on a property allows you to specify the return value of the property using a function or set the value of a property.

JavaScript ProtoTypes and Inheritance:
* prototype is an object that exists in memory on every function in javascript.
* object do not have a prototype property but does have (__proto__) property.
* when a function is created it gets a prototype object created and attached to it behind the scenes.
* if that function is used as a constructor function with the new keyword the object that is created has a proto property that is pointing to the same object that is the function prototype.

* when we changed the prototype of our function it will create a new object in memory.

fuction's prototype:
* is the object instance that will become the prototype for all objects created using this function as as constructor.
* wheneern we create a function javascript also created another object in memory.(just an empty object at this point and does have a proto property)

Object's Prototype:
* is the object instance from which the object is inherited.
* By default all objects in javascript inherit from Object.
* Add object has no prototype.

Prototype Inhertaince chians:
Animal.call(this)  -set Animal constructor in cat constructor.
* ex: car.prototype = Object.create(Animal.prototype) 
cat.prototype.constructor = Cat





why [] notation?
Ans:- if you have property with comma seperated (ex: cat['Eye color']).



Javascript strict mode:
* 'use strict' in javascript file to enable strict mode.
* allows javascript to throw errors and disallows the use of deprecated parts of javascript.


this:
* this keyword refers to current object.
* by default that is the global object.(in web browser that's the window object).
* 

To say that you are fluent in JavaScript, it's important to understand how JavaScript's **native inheritance** capabilities work. This is often an overlooked area of JavaScript writing and learning, but understanding it can be very useful. 

A delegate prototype is an object that serves as a base for another object. When you inherit from a delegate prototype, the new object gets a reference to the prototype. 

Concatenative inheritance is the process of copying the properties from one object to another, without retaining a reference between the two objects. 

Functional inheritance makes use of a factory function, and then tacks on new properties using concatenative inheritance. Functions created for the purpose of extending existing objects are commonly referred to as _functional mixins_.The main advantage of using functions for extension is that it allows you to use the function closure to encapsulate private data. 

* Stamps are **composable factory functions**.
* A **composable** is a stamp or POJO (Plain Old JavaScript Object) stamp. 
* Composable descriptor (or just descriptor) is a meta data object which contains the information necessary to create an object instance.

**Functional Programming** 
* Functional programming is a style of writing programs by simply composing a set of functions.
* Functional programming asks us to wrap almost everything in functions, write lots of small reusable functions and simply call them one after the other. 

* Ex. A JS class is a "Functor" if it uses a "map" method. 
* Ex. A JS class is an "Apply Functor" if it implements "map" and "ap" functions as per spec.
* Ex. A JS class is a "Monad", if it implements requirements of "Functor", "Apply", "Applicative", "Chain" and "Monad". 



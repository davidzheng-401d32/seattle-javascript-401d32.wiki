# Event Driven Programming
Event-Driven Programming follows these concepts:
- An Event Handler is a "callback function" that will be called when an event is triggered. 
- A Main Loop listens for event triggers and calls the associated event handler for that event. 

## Node.js Event Emitter

Node.js core API is based on asynchronous event-driven architecture in which certain kinds of objects called _emitters_ periodically emit events that cause listener objects to be called. 

All Objects that emit events are members of EventEmitter class. These objects expose an `eventEmitter.on()` function that allows one or more functions to be attached to named events emitted by the object. 

When the EventEmitter object emits an event, all of the functions attached to that specific event are called synchronously. All values returned by the called listeners are ignored and will be discarded. 

## Combining Object Oriented Programming and Event Driven Programming
The Object Oriented approach promotes the idea that all behavior of an individual unit(or object) be handled from code within that unit. Using this approach, applications are built with many different units that all speak to and interact with each other. 


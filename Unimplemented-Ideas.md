Some ideas and features planed for DataWiz couldn't be implemented by @codingcremer and can be read here.
All the listed content is theorectical and has no proof of concept within DataWiz, yet everything is founded in research and language understanding.

### Crudable should initiate entities

There is an really silly problem with object creation in Php.
You can't overload `__construct()` like you could in Java.
This has profound meaning for how you initiate objects.
If you give `__construct` parameters, you can't iniate an empty object anymore.
What if you need multiple ways to iniate the same class?
That's not covered with Php 7+, at least not that i know. 

So we need our own code to cover those aspects.
This would be done best by a set naming schema to a suit of initializer methods.
Like `createEmpty()`, `createFrom(param1, param2)` and so on.
The two method mentioned could further be part of an interface.
Every class within DataWiz needs to be created empty and with all attributes as parameters.
If we have a unified interface to create empty objects, we can let the crud-service initiate entities.
This removes all initialization logic from the controllers and other services.
Additionally to the interface, i would set the `__construct()` to private and force one way of object creation.

### All API calls should be separated into their own controller

This change is necessary because with annoation for routing, we can't prefix individuell methods as easily as with config files.
So instead of letting `methodNameCall` and `methodNameAction` run wild together in one controller, we get closer to Symfony's default.
An `ApiController` just for RESTful or more correctly HTTP supported communication.
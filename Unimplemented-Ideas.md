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

### All Data-Import should follow one method pattern and be accessed over one interface

This is a critical and hard to implement idea.
DataWiz won't stay limited to `csv` and `spss` files in the long term.
So however we import files, 
which means for us reading out relevant metadata and fusing this metadata into a codebook, 
we should follow a set process.
This can be accomplish in a range of abstraction levels and deciding which abstraction will serve best is the hardest part.
Ideally all functionally would be collected within an `DataImportService`.
There a just the essential generic method for importing data into DataWiz for the controller that uses the service.
Internally the service would require several child service which would be called over events.
There are many question about how to do this:
- How to use inhereritance to scaffold the methods of the child services?
- How to call/create the events?
- How to adapt the service to longer running imports?
- How to teach an developer/contributor the control-flow if this proposal works?
- How to translate import data into entity attributes?

### All Data-Export should be enabled over interfaces and run over one service

This is basically the flipside of the Data-Import.
There are just different formats.
While we import `csv` and `spss` and just create codebooks from it, we could create a wide range of exports.
So the same questions can be applied here:
- How to use inhereritance to scaffold the methods of the child services?
- How to call/create the events?
- How to call/create/unify all the interfaces needed for all the different export formats?
- How to adapt the service to longer running exports?
- How to teach an developer/contributor the control-flow if this proposal works?
- How to translate entity attributes into export data?

### OpenId integration

SSO is really nice, because we don't have to create the basic user management functions.
It falls flat on its face tho, if we need any custom way of handling user data.
This could be the case for DataWiz.
While discussing the DataWiz Domain knowledge, it was mentioned several times, that a user could change their email-adress due to work related changes.
While this is no problem for the SSO, it could be a problem for the DataWiz export.
If we have someone documenting a study with `edelgard.H@uni-trier.de` and the export happens after the change of the workplace,
we may export the study with `edelgard.H@new-university.de` and prevent the common marker for who gets the credit for the publication.
Under which university the creator worked seemed like a big deal in our meetings.
If we don't cache this information and just use the SSO data we may disappoint or event offend a minority of the users.
Therefore the user management in DataWiz should be able to solve this without leaving SSO useless.

### Better fixtures to save time testing manually

One pillar of DataWiz 2 is how easy new developers can contribute.
Therefore the whole application can run locally without any vendor software and configuration.
Thats the default and brings additional perks.
Tests can be done locally as well.
And all tests can be setup with fixtures.
Yes, with enough time, you should make your tests independend from everything, but you most likely don't have that time.
So you can initialize dummy values for everything in DataWiz and test against them.
This is especially useful for quick manual tests.
No more clicking create and typing 1234 as a study name.
If DataWiz ever sees full functional tests, the fixtures can support those too.

### The codebook service

Codebooks are the most important feature of DataWiz, thats why we implemented them with the least time and without much discussion.
Yet, the logic to provide codebooks for the user is to complex to be done in a controller.
All logic about codebooks, including asking for them in the database, manipulating them, creating, updating or deleting them should be done in a service.

#### Data transfer object for codebooks

Don't save codebooks in a table.
Just safe the data you need in a json object and put that in your database.
You don't even need to manipulate it from within your database.

#### Validation

With all codebooks represented as json for the frontend and as a DTO within Php you can run validation at any point.
All setter can be transformed into validation methods and prevent invalid codebooks.
Logic dependend on multiple fields can be outsourced into a validation service.
This is and should be independend from Symfony's validation.


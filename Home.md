**Extending Rails: Getting past the “one true way” sentiment, the fact is the Rails core team doesn’t stick to vanilla Rails, and (provided you have a need) neither should you.**
***

So one of the biggest issues with large ruby on rails applications is the large code base, now the "Rails Way" is to to have a couple of instance variable in the controller that get populated by calls to the model and in turn the model should have all the value objects, service objects, form objects, query objects and policy objects.

But the problem with that is it keeps your controllers skinny and your models fat and in time they get fatter and fatter until they also become unmanageable. Usually the next logical step is to start creating classes for some of the logic and then just dumping these classes into a classes directory and these classes can be kept small, which seems fine, but given enough time and development this classes directory is also going to become to big and unmanageable.

Same counts for view logic and view helpers, if you try to keep the logic out of the views the helpers just keep on getting bigger and bigger.

So the solution is extending rails, but first you should get past the “one true way” sentiment, the fact is the Rails core team doesn’t stick to vanilla Rails, and (provided you have a need) neither should you.

In the following articles we are going to be looking into ways to keep class size balanced and split into view objects by object extraction out of models and presenters to keep those view helpers in check and view logic in ruby classes.

A couple of things we are going to look at are: 
* Introducing the Presenter Pattern
* Extracting value objects, service objects, form objects, query objects and policy objects from models and controllers and introducing View Objects.
* Modules

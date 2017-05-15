**Extending Rails: Getting past the “one true way” sentiment, the fact is the Rails core team doesn’t stick to vanilla Rails, and (provided you have a need) neither should you.**
***

One of the biggest issues we face with large scale ruby on rails applications is the code base.

The fact is, if you keep to the "Rails Way" the code files and directories just become unmanageable. 

The "Rails Way" would have a couple of instance variable in the controller action that get populated by calls to the model and in turn the model should have all the value objects, service objects, form objects, query objects and policy objects.

The problem with that is, yes it keeps your controllers skinny and your models fat, but in time the models get fatter and fatter until they also become unmanageable. 

Usually the next logical step is to start creating classes for some of the logic and then just dumping these classes into a classes directory. 

These classes can be kept small, which seems fine, but given enough time and development your classes directory is also going to become to big and unmanageable.

Same counts for view logic and view helpers, if you try to keep the logic out of the views the helpers just keep on getting bigger and bigger.

The solution is extending rails. 

But first, you should get past the “one true way” sentiment, the fact is the Rails core team doesn’t stick to vanilla Rails, and (provided you have a need) neither should you.

In the following articles we are going to be looking into 

1. Presenters to keep those view helpers in check and the view logic in ruby classes 
2. Ways to keep class size balanced and split into view objects by object extraction out of models.
3. Modules for those truly generic classes

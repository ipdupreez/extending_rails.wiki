**Extending Rails: Getting past the “one true way” sentiment, the fact is the Rails core team doesn’t stick to vanilla Rails, and (provided you have a need) neither should you.**
***

A couple of things we are going to look at are **Introducing the Presenter Pattern**, **Modules**, **Extracting value objects, service objects, form objects, query objects and policy objects from models** and **Introducing View Objects**.

## Presenter Pattern


For those not familiar with the Presenter pattern, its a way to keep your view and controller logic as clean as possible by having a Ruby class serve as the interface between your model and the view/controller.

Another way to think of a Presenter in Rails is as a serializer for your Views. 

Much like how ActiveModel::Serializers enable you to build a clean API and encapsulate API logic within methods that are easily testable, Presenters keep your model-specific view logic in one class that you can test like you would any other Rails model.

The simplest way to think of a presenter is as a simple class which has knowledge of both the view and the model.

Its a create object orientated way of handling complex view logic.


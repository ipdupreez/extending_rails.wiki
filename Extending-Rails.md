**Extending Rails: Getting past the “one true way” sentiment, the fact is the Rails core team doesn’t stick to vanilla Rails, and (provided you have a need) neither should you.**
***

A couple of things we are going to look at are: 
* Introducing the Presenter Pattern
* Extracting value objects, service objects, form objects, query objects and policy objects from models and controllers and introducing View Objects.
* Modules

## Presenter Pattern


For those not familiar with the Presenter pattern, its a way to keep your view and controller logic as clean as possible by having a Ruby class serve as the interface between your model and the view/controller.

Another way to think of a Presenter in Rails is as a serializer for your Views. 

Much like how ActiveModel::Serializers enable you to build a clean API and encapsulate API logic within methods that are easily testable, Presenters keep your model-specific view logic in one class that you can test like you would any other Rails model.

The simplest way to think of a presenter is as a simple class which has knowledge of both the view and the model.

Its a great object orientated way of handling complex view logic.

## Value Objects


A value object is a object whose equality is dependent on their value rather than an identity by official definition, an example for ruby core libraries of a value object is the Date class.

In Rails these are grate when you have a attribute or small group of attributes that have logic associated with them.

This is a example of a plain value object

```ruby
def self.watch_list(cost)
    case cost
    when 1
      'list 1'
    when 2
      'list 2'
    when 3
      'list 3'
    when 4
      'list 4'
    else
      'none'
    end
end
```

Adding this to a model is an acceptable practice, but anything more than basic text fields and counters are candidates for Value Object extraction which we will get to a bit later on
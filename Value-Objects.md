## Value Objects


A value object is a object whose equality is dependent on their value rather than an identity by official definition, an example for ruby core libraries of a value object is the Date class.

In Rails these are great when you have a attribute or small group of attributes that have logic associated with them.

This is a example of a plain value object

```ruby
def self.watch_list_name(watch_list_id=nil)
    case watch_list_id
    when 1
      'Cold'
    when 2
      'Warm'
    when 3
      'Freezing'
    else
      'None'
    end
end
```
OR

```ruby
def watch_list_name
    case self.watch_list_id
    when 1
      'Cold'
    when 2
      'Warm'
    when 3
      'Freezing'
    else
      'None'
    end
end
```
Adding this to a ActiveRecord Model is an acceptable practice, but anything more than basic text fields and counters are candidates for Value Object extraction which we will get to a bit later on
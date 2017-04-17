**Extending Rails: Getting past the “one true way” sentiment, the fact is the Rails core team doesn’t stick to vanilla Rails, and (provided you have a need) neither should you.**
***

A couple of things we are going to look at are: 
* Introducing the Presenter Pattern
* Extracting value objects, service objects, form objects, query objects and policy objects from models and controllers and introducing View Objects.
* Modules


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

## Service Objects

Sometimes when creating actions in the controller it warrants for the creation of a service object instead of writing all of the functionality straight up in the controller.

Criteria for service object extraction and the rules I like to follow *(Curtesy of Bryan Helmkamp)* include when:

* The action is complex.
* The action reaches across multiple models.
* The action interacts with an external service.
* The action is not a core concern of the underlying model.
* There are multiple ways of performing the action.

This is an example of an action that qualifies for Service Object Extraction which also partially uses Service Objects but not to the full extend of what should be done:

```ruby
def login

    @user = User.new(user_params)
    user_email = @user.email.downcase if @user.email.present?
    @user = User.authenticate(user_email, @user.password)

    if @user
      session[:user_id] = @user.id
      session[:branch_id] = @user.branch_id

      if params[:remember_me]
        @user.generate_token(:auth_token, SecureRandom.urlsafe_base64)
        @user.skip_before_save = true
        @user.save
        cookies.permanent.signed[:auth_token] = @user.auth_token
      end

      redirect_to :dashboard

    else
      @loginfailed = true
      @user = User.new(user_params)
      render 'welcome/index', :layout => 'welcome'
    end
  end
```

Two examples of Service Objects here are:

```ruby
User.authenticate(user_email, @user.password)
```

```ruby
@user.generate_token(:auth_token, SecureRandom.urlsafe_base64)
```

But the problem with this is that these two methods are only extracted to the model but they fall under the **action reaches across multiple models** as well seeing that these are only backend user and we need to use the same code to authenticate customers using the customer portal on this system as well.
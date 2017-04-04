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
    @customer = Customer.new
    @customer.email = @user.email
    user_email = @user.email.nil? ? nil : @user.email.downcase
    @customer.password = @user.password
    customer_email = @customer.email.nil? ? nil : @customer.email.downcase
    @user = User.authenticate(user_email, @user.password)

    if @user

      session[:user_id] = @user.id
      session[:user_role_id] = @user.role_id
      session[:branch_id] = @user.branch_id
      session[:customer_id] = nil
      if @user.is_bulk
        session[:user_bulk_mail] = @user.is_bulk
      else
        if @user.id == 1
          session[:user_bulk_mail] = true
        else
          session[:user_bulk_mail] = @user.is_bulk
        end
      end

      session[:user_is_hourly] = @user.is_hourly
      session[:expire_minutes] = Role.where(id: @user.role_id).first.inactivity_minutes
      session[:expires_at] = session[:expire_minutes].to_i.minutes.from_now

      if @user.branch_id == 0
        session[:branch_id] = cookies.permanent.signed[:branch]
      end

      if params[:remember_me]
        @user.generate_token(:auth_token, SecureRandom.urlsafe_base64)
        @user.skip_before_save = true
        @user.save
        cookies.permanent.signed[:auth_token] = @user.auth_token
      end

      redirect_to :dashboard

    else
      @customer = Customer.authenticate(@customer.password, customer_email)

      if @customer
        session[:customer_id] = @customer.id
        session[:customer_login_count] = 0
        session[:user_id] = nil
        session[:user_bulk_mail] = nil
        session[:user_is_hourly] = nil
        session[:branch_id] = @customer.branch_id
        session[:expire_minutes] = Role.where(id: 1).first.inactivity_minutes
        session[:expires_at] = session[:expire_minutes].to_i.minutes.from_now

        if params[:remember_me]
          @customer.generate_token(:auth_token, SecureRandom.urlsafe_base64)
          @customer.save
          cookies.permanent.signed[:auth_token] = @customer.auth_token
        end

        audit_trail = AuditTrail.new
        audit_trail.customer_id = @customer.id
        audit_trail.description_for_non_fk_logs = 'Logged in to customer front-end.'
        audit_trail.date_time = Time.now
        audit_trail.save

        redirect_to :dashboard
      else
        @loginfailed = true
        @user = User.new(user_params)
        render 'welcome/index', :layout => 'welcome'
      end
    end
  end
```
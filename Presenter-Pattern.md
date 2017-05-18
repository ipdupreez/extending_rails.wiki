## Presenter Pattern


For those not familiar with the Presenter pattern.

> The Presenter pattern its a way to keep your view and controller logic as clean as possible by having a Ruby class serve as the interface between your model and the view/controller.

Another way to think of a Presenter in Rails is as a serializer for your Views. 

Much like how ActiveModel::Serializers enable you to build a clean API and encapsulate API logic within methods that are easily testable, presenters keep your model-specific view logic in one class that you can test like you would any other Rails model.

The simplest way to think of a presenter is as a simple class which has knowledge of both the view and the model. 

Its a great object orientated way of handling complex view logic.

The first thing we need to do is to create a helper method in your application helper file. Some people prefer to add this to the application controller and call the presenters directly out of the controller into a instance variable, but I prefer to to keep everything to do with the view together.

*/app/helpers/application_helper.rb*

```ruby
module ApplicationHelper
  def present(model, presenter_class=nil)
    klass = presenter_class || "#{model.class}Presenter".constantize
    presenter = klass.new(model, self)
    yield(presenter) if block_given?
  end
end
```

If we look at the declaration of the method what we are doing here is firstly accepting a model (class) instance that we want to present, secondly we accept an optional parameter called presenter_class.

If the presenter_class parameter is not present we take the class name of the variable and append "Presenter" to it and then we constantize the string.

the local variable `klass` we have is now a constant with the same value as the name of the presenter we are going to be using.

Now we can call `.new` on the variable to create new instance of the presenter and then pass the model (class) instance as well as the view context into it.

You will see how we implement this a bit later on.

The next thing we need to do is create a base presenter class for all the global methods we need for all presenters.

*/app/presenters/base_presenter.rb*
```ruby
class BasePresenter
  def initialize(object, template)
    @object = object
    @template = template
  end

  def self.presents(name)
    define_method(name) do
      @object
    end
  end

  def h
    @template
  end

  def method_missing(*args, &block)
    @template.send(*args, &block)
  end
end
```
Our first method is our constructor ```initialize``` where we accept both the object which is a class instance and the template which is the view context that we pass in from our present helper we created earlier on in our application helper.

We then just assign the parameter values to two instance variables named `@object` the class instance and `@template` the view context so that we can access them in other methods.

Then we have a class method called ```presents``` that we will be using later on, this accepts a string name that we pass into ```define_method``` which creates a dynamic method with the same name as the string value we passed in to it and returns the class instance a.k.a `@object`

Next is the ```h``` method, this basically just returns the view context so that we are able to call view helpers like `link_to` in the presenter, but we don't wan't to call every link or helper we use in our presenter by saying i.e. ```h.link_to``` which brings us to our final method `method_missing`. 

So what we do with ```method_missing``` is we override the default `method_missing` for the class so that when it cant find a method on our base presenter it will firs call `@template.send(*args, &block)` which will first try to find the method on the view context instead of throwing an error and only if it can't find the method on the view context will it throw an error, thus removing the need for us to say ```h.link_to``` to be able to access a view helper, instead we can just call ```link_to``` and it will go and look for it on the view context.

Okay so lets get started creating our persenter. 

The model we want to present is our ```Invoice``` model. So let create a invoice presenter.

*/app/presenters/invoices/invoice_presenter.rb*

```ruby
class InvoicePresenter < BasePresenter

end
```
So above we can see our class `InvoicePresenter` that inherits our `BasePresenter` class that we just created.

So first let us add this line to our presenter: ```presents :invoice```.

*/app/presenters/invoices/invoice_presenter.rb*
```ruby
class InvoicePresenter < BasePresenter
    presents :invoice

end
```

What this does is call the presents method on our base presenter that then adds the dynamic method `invoice` to our base presenter that returns the class instance and removes the need for user to keep on using the `@object` variable and replaces it with `invoice.what_ever_attribute`

So one of the requirements for our invoice screen is a cell in our invoices table with 4 buttons edit, approve, void and download, but these buttons must be displayed only when certain conditions are met.

So lets add an ```invoice_actions``` method to our presenter.

```ruby
class InvoicePresenter < BasePresenter
    presents :invoice

    def invoice_actions

    end
end
```

What we want to do is have our `invoice_actions` render buttons from our presenter, but we don't want to write actual html as string in our presenter, so here is were our view helpers come in to play.

Lets add a ```custom_button``` and ```fa_icon``` (font awesome icon) helper in our ```application_helper.rb``` file.

*/app/helpers/application_helper.rb*

```ruby
module ApplicationHelper
  def present(model, presenter_class=nil)
    klass = presenter_class || "#{model.class}Presenter".constantize
    presenter = klass.new(model, self)
    yield(presenter) if block_given?
  end

  def custom_button(val='', options={})
    if options.present?
      attributes = []
      options.keys.sort.each do |key|
        attributes << "#{key}=\"#{options[key]}\""
      end
      "<button #{attributes.join(' ')} >#{val}</button>".html_safe
    else
      "<button>#{val}</button>".html_safe
    end
  end

  def fa_icon(options)
    attributes = []
    options.keys.sort.each do |key|
      attributes << "#{key}=\"#{options[key]}\""
    end
    "<i #{attributes.join(' ')} ></i>".html_safe
  end
end
```

Looking at the `custom_button' method we accept a val parameter which is just the text of the button and an optional options parameter which is a hash of the html properties / attributes you want to add to the button.

When this method is call it first checks whether the options parameter is present if not it just renders a button with the val parameter as the text. If the options parameter is present we first create an attributes array then we loop through the keys of the options hash to build the html property / attribute and push it into our attributes array.

When this is done we merge the attributes array into a string and interpolate it into the open tag op the button as our properties / attributes and then we interpolate the val as the text of the button and then render the button

So back to the presenter. Lets add the logic to our ```invoice_actions``` method.

```ruby
class InvoicePresenter < BasePresenter
    presents :invoice

    def invoice_actions
       html = custom_button(fa_icon({class: 'ace-icon fa fa-eye bigger-120'}), {class: 'btn btn-xs btn-success'})
       unless invoice.is_void
         unless invoice.approved
           html += custom_button(fa_icon({class: 'ace-icon fa fa-pencil bigger-12'}), {class: 'btn btn-xs btn-info'})
           html += custom_button('Approve', {class: 'btn btn-xs btn-success'})
         end
         if invoice.total.present? && invoice.outstanding.present?
           if invoice.total == invoice.outstanding
             html += custom_button('Void', {class: 'btn btn-xs btn-danger delete-confirm', action: 'void', object: 'invoice'})
           end
         else
           html += custom_button('Void', {class: 'btn btn-xs btn-danger delete-confirm', action: 'void', object: 'invoice'})
         end
         html += link_to fa_icon({class: 'fa fa-download'})
       end
       html.html_safe
    end
end
```
Looking at the the above code block, you can see what mess this could create putting it in an erb file, but only moving a mess from a view into a class isn't solving the issue. Lets brake this down some more. 

What we are going do is move each conditional statement and html element into its own private method to brake the logic down a bit more, then we are going to replace the html element and conditional statement in the ```invoice_actions``` methods with the private methods we have creates and add a couple of extra methods we are going to need.

First we are going to need to add an attribute with which we are going to be building out html.

```ruby
class InvoicePresenter < BasePresenter
  presents :invoice
  class << self
    attr_accessor :invoice_actions_html
  end

  def invoice_actions

  end
end
```

All we are doing here is creating a static class method that we can access with the instance variable @invoice_actions_html anywhere in our class.

Now let create a private method we can use to build the html object using the invoices_actions_html attribute.

```ruby
  private

  def invoice_actions_h(html)
    if @invoice_actions_html.present?
      @invoice_actions_html += html
    else
      @invoice_actions_html = ''
      @invoice_actions_html += html
    end
  end
```
What we do here is just accept an html parameter which will just be the string for an html element.

Now lets brake down our `invoice_actions` method's logic. Each button and boolean statement in its own method.

```ruby
  def invoice_actions_html
    @invoice_actions_html.html_safe if @invoice_actions_html.present?
  end

  def view_button
    custom_button(fa_icon({class: 'ace-icon fa fa-eye bigger-120'}), {class: 'btn btn-xs btn-success'})
  end

  def edit_button
    custom_button(fa_icon({class: 'ace-icon fa fa-pencil bigger-12'}), {class: 'btn btn-xs btn-info'})
  end

  def approve_button
    custom_button('Approve', {class: 'btn btn-xs btn-success'})
  end

  def void_button
    custom_button('Void', {class: 'btn btn-xs btn-danger delete-confirm', action: 'void', object: 'invoice'})
  end

  def download_link
    link_to fa_icon({class: 'fa fa-download'})
  end

  def void
    invoice.is_void
  end

  def approved
    invoice.approved
  end

  def total_and_outstanding
    invoice.total.present? && invoice.outstanding.present?
  end

  def total_equals_outstanding
    invoice.total == invoice.outstanding
  end

  def yes_no(var)
    var ? 'Yes' : 'No'
  end
```
Looking at these methods above all they are doing is either returning the a html object or returning a boolean according to a statement presented except for the first one `invoice_actions_html` which returns the entire `invoice_actions` html object and the last one `yes_no` that accepts a boolean and returns `yes` for `true` and `no` for `false`

Lets now implement these private methods in our `invoice_actions` method.

```ruby

  def invoice_actions
    invoice_actions_h(view_button)
    unless void
      unless approved
        invoice_actions_h(edit_button)
        invoice_actions_h(approve_button)
      end
      if total_and_outstanding
        if total_equals_outstanding
          invoice_actions_h(void_button)
        end
      else
        invoice_actions_h(void_button)
      end
      invoice_actions_h(download_link)
    end
    invoice_actions_html
  end
```
As you now can see we are using our statement methods that return those booleans for the conditional logic in our action and using `invoice_actions_h` to build our html object by passing our private html methods into it and then returning our `invoice_actions_html` object.

But we need to display some other attributes of the invoice in our view as well, so lets add them to our presenter.

```ruby
  def total
    number_with_precision(invoice.total, precision: 2)
  end

  def vat_total
    number_with_precision(invoice.vat_total, precision: 2)
  end

  def sub_total
    number_with_precision(invoice.sub_total, precision: 2)
  end

  def outstanding
    number_with_precision(invoice.outstanding, precision: 2)
  end

  def is_approved
    yes_no(approved)
  end

  def is_sent
    yes_no(invoice.sent)
  end

  def is_void
    yes_no(void)
  end

  def is_paid
    yes_no(invoice.paid)
  end
```
Here you can see us using the `yes_no` private method as wel as `number_with_precision` which is a stander view helper in rails.

Now we have a completed presenter:

```ruby
class InvoicePresenter < BasePresenter
  presents :invoice
  class << self
    attr_accessor :invoice_actions_html
  end


  def invoice_actions
    invoice_actions_h(view_button)
    unless void
      unless approved
        invoice_actions_h(edit_button)
        invoice_actions_h(approve_button)
      end
      if total_and_outstanding
        if total_equals_outstanding
          invoice_actions_h(void_button)
        end
      else
        invoice_actions_h(void_button)
      end
      invoice_actions_h(download_link)
    end
    invoice_actions_html
  end

  def total
    number_with_precision(invoice.total, precision: 2)
  end

  def vat_total
    number_with_precision(invoice.vat_total, precision: 2)
  end

  def sub_total
    number_with_precision(invoice.sub_total, precision: 2)
  end

  def outstanding
    number_with_precision(invoice.outstanding, precision: 2)
  end

  def is_approved
    yes_no(approved)
  end

  def is_sent
    yes_no(invoice.sent)
  end

  def is_void
    yes_no(void)
  end

  def is_paid
    yes_no(invoice.paid)
  end


  private

  def invoice_actions_h(html)
    if @invoice_actions_html.present?
      @invoice_actions_html += html
    else
      @invoice_actions_html = ''
      @invoice_actions_html += html
    end
  end

  def invoice_actions_html
    @invoice_actions_html.html_safe if @invoice_actions_html.present?
  end

  def view_button
    custom_button(fa_icon({class: 'ace-icon fa fa-eye bigger-120'}), {class: 'btn btn-xs btn-success'})
  end

  def edit_button
    custom_button(fa_icon({class: 'ace-icon fa fa-pencil bigger-12'}), {class: 'btn btn-xs btn-info'})
  end

  def approve_button
    custom_button('Approve', {class: 'btn btn-xs btn-success'})
  end

  def void_button
    custom_button('Void', {class: 'btn btn-xs btn-danger delete-confirm', action: 'void', object: 'invoice'})
  end

  def download_link
    link_to fa_icon({class: 'fa fa-download'})
  end

  def void
    invoice.is_void
  end

  def approved
    invoice.approved
  end

  def total_and_outstanding
    invoice.total.present? && invoice.outstanding.present?
  end

  def total_equals_outstanding
    invoice.total == invoice.outstanding
  end

  def yes_no(var)
    var ? 'Yes' : 'No'
  end
end
```
So now we have a functional presenter lets look at the controller, for now we are just going to create a index method that returns all the invoices.

```ruby
class InvoicesController < ApplicationController
  def index
    @invoices = Invoice.all
  end
end
```
So now lets look at the view, we are just going to create a view with a table that displays all the invoices.

```ruby
<h1>Invoices</h1>

<table id="data_table" class="table table-striped table-bordered table-hover">
  <thead>
  <tr>
    <th>Invoice Number</th>
    <th>Invoice Date</th>
    <th>Total</th>
    <th>Approved</th>
    <th>Vat Total</th>
    <th>Customer Name</th>
    <th>Sent</th>
    <th>Is Void</th>
    <th>Paid</th>
    <th>Outstanding</th>
    <th>Sub Total</th>
    <th>Actions</th>
  </tr>
  </thead>
  <tbody>
  <% @invoices.each do |invoice| %>
      <tr>
        <% present(invoice) do |inv| %>
            <td><%= invoice.invoice_number %></td>
            <td><%= invoice.invoice_date %></td>
            <td><%= inv.total %></td>
            <td><%= inv.is_approved %></td>
            <td><%= inv.vat_total %></td>
            <td><%= invoice.customer_name %></td>
            <td><%= inv.is_sent %></td>
            <td><%= inv.is_void %></td>
            <td><%= inv.is_paid %></td>
            <td><%= inv.outstanding %></td>
            <td><%= inv.sub_total %></td>
            <td><%= inv.invoice_actions %></td>
        <% end %>
      </tr>
  <% end %>
  </tbody>
</table>

<script>
    $(document).ready(function() {
        $('#data_table').DataTable( {
        });
    } );
</script>
```

Here you can see we are looping through `@invoices` and creating a table row for each one, then we pass our `invoice` object into our `present` helper we created in our action helper as the class instance and then we are able to call the methods we created on our presenter as well as still be able to access methods directly on our invoice.

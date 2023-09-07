Operational is meant to enhance your Rails application, it can be included in your application and only used where you want it.

## 1. Start by including Operational in your Gemfile:

```ruby
gem "operational"
```

## 2. Create a Form Object. 

A Form Object allows you to decouple your UI and API from the persistence/database. It is much the same as a regular ActiveRecord model, but it is not limited to a single one. You can present forms and endpoints with any params without coupling multiple models together.

```ruby
module Lists
  class CreateForm < Operational::Form
    # Define attributes and type that this form will accept. Replaces the implicitly
    # defined ActiveRecord attributes with an explicit list not coupled to any model.
    # Strong Parameters is no longer required.
    attribute :description, :string

    # Define active model validations as normal.
    validates :description, presence: true, length: { maximum: 500 }
  end
end
```

See [[Form Objects]] for more information.

## 3. Create an operation.

An operation sits between a controller and an ActiveRecord model (or any other business process). It _orchestrates_ the action by executing steps in order. Here we setup a new ActiveRecord model to be persisted, instantiate the Form Object we built in step 2, validate it, sync the attributes from the form back to the ActiveRecord model and finally persist the changes.

```ruby
module Lists
  class CreateOperation < Operational::Operation
    step :setup_new_entry
    step Contract::Build(contract: CreateForm, model_key: :entry)
    step Contract::Validate()
    step Contract::Sync(model_key: :entry)
    step :persist

    def setup_new_entry(state)
      state[:entry] = ListEntry.new(user: state[:current_user])
    end

    def persist(state)
      state[:entry].save!
    end
  end
```

See [[Operations]] for more information.

## 4. Run the Operation

An operation can be run from anything, an async job process, the console, etc. but primarily you will use them in controllers. They replace the logic within a controller. Here we mix-in the `Operational::Controller` module and use the `run` method to execute the operation and set the instance variable `@state`, so the results of your operation can be used in the controller or views.

```ruby
class ListsController < ActionController::Base
  include Operational::Controller

  def create
    if run Lists::CreateOperation
      return redirect_to todo_path(@state[:entry].id), notice: "Created Successfully."
    else
      render :new
    end
  end
end
```

See [[Controller Mixin]] for more information.

## Thats it.

Explore more of this wiki, especially [[Concepts]] and [[Examples]] if some of these concepts are new to you, or dive right into [[Operations]] to see all that you can do.

---

Next: [[Concepts]]

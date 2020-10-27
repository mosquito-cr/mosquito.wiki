Job parameters can be declared with the `params` macro. Parameters are serialized, stored in Redis, and de-serialized before the `#perform` method is called. A typed constructor is also declared so that enqueuing jobs is defended by type safe code. 

```crystal
class SendEmailJob < Mosquito::QueuedJob
  # Declaring parameters also declares a typed constructor and getter methods
  params(email_address : String)

  # These will be generated:
  # def email_address; ... end
  # def email_address!; ... end
  # def initialize(@email_address : String); ... end
end
```

## Default Value Parameters

Optionally a job parameter can have a default value. The generated constructor will take that value as a default as well. Take care to follow the usual semantics for default value parameters on a method. Required parameters should be first, followed by optional parameters.

```crystal
class SendEmailJob < Mosquito::QueuedJob
  params(to : String, from : String = "no-reply@mosquito")

  # generated code:
  # def initialize(@to : String, @from : String = "no-reply@mosquito"); ... end
end
```

Parameter values are stored in instance variables of the same name, as with the [Object#parameter](https://crystal-lang.org/api/0.35.1/Object.html#property(*names,&block)-macro) macro.

## Caveats

Be careful when adding parameters to a Job definition when jobs are already running in production. Tasks which are stored for later execution in redis will fail because the parameters don't all exist in the serialized task. Consider this contrived example:

- RemindUserAboutAbandonedCartJob with params: email_address, last_active_date
- A user joins, and the task is enqueued 
- new code is deployed, RemindUserAboutAbandonedCartJob now has params: email_address, last_active_date, join_date
- when the task is popped off the queue, it doesn't contain a serialized join_date
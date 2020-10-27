Job parameters can be declared with the `params` macro. Parameters are serialized, stored in Redis, and de-serialized before the `#perform` method is called. A typed constructor is also declared so that enqueuing jobs is defended by type safe code. 

class SendEmailJob < Mosquito::QueuedJob
   params
end

### Caveats

Be careful when adding parameters to a Job definition when jobs are already running in production. Tasks which are stored for later execution in redis will fail because the parameters don't all exist in the serialized task. Consider this contrived example:

- RemindUserAboutAbandonedCartJob with params: email_address, last_active_date
- A user joins, and the task is enqueued 
- new code is deployed, RemindUserAboutAbandonedCartJob now has params: email_address, last_active_date, join_date
- when the task is popped off the queue, it doesn't contain a serialized join_date
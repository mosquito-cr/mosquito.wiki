AKA Background jobs

Mosquito Queued jobs are executed on demand. 

## Job Design

Queued jobs needn't be fast or immune to failure, but they should be tolerant of retries. A failed job is [retried up to 4 times](https://github.com/robacarp/mosquito/wiki/Job-Failures-and-Retries) on a predictable schedule before mosquito gives up.

Nonetheless, it is best to keep your application logic in your application and simply use a background job to trigger that logic:

```crystal
class SendWelcomeEmailJob < Mosquito::QueuedJob
  params(user : User | Nil)

  def perform
    user.send_email
  end
end
```

## Execution

Queued jobs are manually enqueued and then expected to be executed _later_ but with no specification about how soon that execution will take place. 

In order to execute a job, simply ask it to be enqueued:

```crystal
new_user = User.create email: "someone@somewhere.com"
SendWelcomeEmailJob.new(user: new_user).enqueue
```

## Failure

Any exceptions thrown during the course of a #perform are logged and the job is [scheduled for a retry](https://github.com/robacarp/mosquito/wiki/Job-Failures-and-Retries). 

A job can also be failed manually with the `fail` method:

```crystal
class SendWelcomeEmailJob < Mosquito::QueuedJob
  params(user : User | Nil)

  def perform
    if user.ready_to_welcome?
      user.send_welcome
    else
      fail
    end
  end
end
```

[Retries can also be prevented](https://github.com/robacarp/mosquito/wiki/Job-Failures-and-Retries#per-job-retry-configuration) if desired.

## Logs

Each job provides a `log` method which can be used to output information which should be logged as part of a task. Usage is similar to `puts`. Mosquito prefixes log messages with the job name:

```crystal
class PutsJob < Mosquito::QueuedJob
  def perform
    puts "ohai background job"
  end
end
```

```diff
2017-11-06 17:07:29 - Mosquito is buzzing...
2017-11-06 17:07:51 - Running task puts_job<...> from puts_job
+2017-11-06 17:07:51 - [PutsJob] ohai background job
2017-11-06 17:07:51 - task puts_job<...> succeeded, took 0.0 seconds
```
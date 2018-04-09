In mosquito, jobs which fail are automatically scheduled for a retry later. The default retry algorithm is:

- Retry at most 4 times
- Delay 2^n seconds between retries, where n is the number of failed executions

Assuming a job that always fails, the retry algorithm produces roughly this timeline:

```text
mm:ss
00:00 - job run #1
00:02 - job run #2
00:10 - job run #3
00:28 - job run #4
00:50 - job run #5 (no further retry)
```

As tasks created by this job run, the log output will look something like this:

```text
Running task background_job<...> from background_job
Failure: task background_job<...> failed, taking no discernible time at all and will run again in 00:00:02
Found 1 delayed tasks
Running task background_job<...> from background_job
Failure: task background_job<...> failed, taking no discernible time at all and will run again in 00:00:08
Found 1 delayed tasks
Running task background_job<...> from background_job
Failure: task background_job<...> failed, taking 9.0ms and will run again in 00:00:18
Found 1 delayed tasks
Running task background_job<...> from background_job
Failure: task background_job<...> failed, taking no discernible time at all and will run again in 00:00:32
Found 1 delayed tasks
Running task monitor_job<...> from monitor_job
Failure: task monitor_job<...> failed, taking no discernible time at all and cannot be rescheduled
```

The failure and retry logic is defined by two methods in [task.cr](https://github.com/robacarp/mosquito/blob/master/src/mosquito/task.cr). These methods can easily be overridden application wide:

```crystal
module Mosquito
  class Task
    def rescheduleable?
      @job.rescheduleable? && @retry_count < 5
    end

    def reschedule_interval
      2.seconds * (@retry_count ** 2)
      # retry 1 = 2
      #       2 = 8
      #       3 = 18
      #       4 = 32
    end
  end
end
```

## Per-job retry configuration

Job definitions can be configured to _never_ retry failed tasks by adding this method to the job definition:

```crystal
def rescheduleable?
  false
end
```

Granular configuration of the retry schedule is not available on a per-job basis.

## Scheduled jobs and retries

By default scheduled jobs are not retried. Overriding this behavior is not recommended. Jobs which perform according to a schedule should be idempotent, fail-safe, and simple.
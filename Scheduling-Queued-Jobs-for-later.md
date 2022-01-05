Delayed job systems often provide the ability to run a job at a specific time. Mosquito provides to overloads to `#enqueue` which allow job scheduling.

For example:

```crystal
# Enqueue a job after a Time::Span
PutsJob.new(message: "ohai background job").enqueue(in: 30.seconds)
```

```crystal
# Enqueue a job at a specific Time
PutsJob.new(message: "ohai background job").enqueue(at: Time.utc(2022, 1, 1, 0, 0,0))
```

This delayed execution logic is used to implement the [geometric back-off retry](/mosquito-cr/mosquito/wiki/Job-Failures-and-Retries) flow.

### Caveats

Mosquito is not a precise scheduler. The Mosquito Runner checks to see what tasks are overdue at _most_ once every second but there is no guarantee that it will happen at _least_ every second. If the worker is bogged down with jobs it is possible that a job will not be processed at the specified time. 

Scheduled jobs are enqueued with equal priority to other "on demand" jobs at the scheduled time. They have equal priority to the worker as other jobs, including jobs which have failed and will be retried.

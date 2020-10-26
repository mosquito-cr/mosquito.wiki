For a fine grained control of the way Mosquito runs jobs extra parameters may be passed in the `Mosquito.configure` block. The default values for these settings should suffice most runner configurations.

- `idle_wait` - (Float | Time::Span) the time Mosquito waits between checking for pending jobs.
- `successful_job_ttl` - (Int, Seconds) how long a job config is persisted in Redis after a task succeeds.
- `failed_job_ttl` - (Int, Seconds) how long a job config is persisted in Redis after a task fails.

Example:

```crystal
Mosquito.configure do |settings|
  settings.idle_wait = 3.seconds
  settings.successful_job_ttl = 300 # 5 minutes
  settings.failed_job_ttl = 86400 # 1 day
end
```
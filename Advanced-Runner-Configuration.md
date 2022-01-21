For a fine grained control of the way Mosquito runs jobs extra parameters may be passed in the `Mosquito.configure` block. The default values for these settings should suffice most runner configurations.

- `redis_url : String` - a redis connection string, eg `rediss://password@host/database_number`.
- `idle_wait : Float | Time::Span = 0.1` (Seconds, default: 0.1s) - the time Mosquito `sleep`s between checking for pending jobs.
- `successful_job_ttl : Int = 1` (Seconds, default: 1s) - how long a job config is persisted in Redis after a task succeeds.
- `failed_job_ttl : Int = 86400` (Seconds, default: 1 day) - how long a job config is persisted in Redis after a task fails.
- `run_cron_scheduler : Bool = true` - toggle the cron scheduler on or off.
- `run_from : Array(String) = []` - a list of queue names to pull jobs from.

Example:

```crystal
Mosquito.configure do |settings|
  settings.idle_wait = 3.seconds
  settings.successful_job_ttl = 300 # 5 minutes
  settings.failed_job_ttl = 86400 # 1 day
end
```
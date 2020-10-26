For a fine grained control of the way Mosquito runs jobs, the following parameters may be passed in the `Mosquito.configure` block:

- `idle_wait` - (Float | Time::Span) the time Mosquito waits between checking for pending jobs.
- `successful_job_ttl` - (Int, Seconds) how long a job config is persisted in Redis after a task succeeds.
- `failed_job_ttl` - (Int, Seconds) how long a job config is persisted in Redis after a task fails.
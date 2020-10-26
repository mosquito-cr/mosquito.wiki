## Installation

Follow installation steps [in the readme](https://github.com/robacarp/mosquito/blob/master/README.md#installation), then add this file to your project as `src/worker.cr`:

```crystal
# require your application here
require "./my_application/*.cr"

Mosquito.configure do |settings|
  settings.redis_url = "redis://path-to-your-redis:6379"
end

Mosquito::Runner.start
```

Your worker can then be run using `crystal run src/worker.cr`, which is useful for development.

## Triggering jobs

Elsewhere in your application:

```crystal
ProcessDataJob.new(param: data).enqueue
```
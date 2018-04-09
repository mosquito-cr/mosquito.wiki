## Installation

Follow installation steps [in the readme](https://github.com/robacarp/mosquito/tree/master/readme.md#installation), then add this file to your project as `src/worker.cr`:

```crystal
# require your application here
require "./my_application/*.cr"
Mosquito::Runner.start
```

Your worker can then be run using `crystal run src/worker.cr`, which is useful for development.

## Triggering jobs

Elsewhere in your application:

```crystal
ProcessDataJob.new(param: data).enqueue
```
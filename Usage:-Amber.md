Using mosquito with [Amber](https://github.com/amberframework/amber) is simple.

## Installation

Add this line to your `config/application.cr`, near the top:

```diff
require "amber"
+require "mosquito"
```

Add this file to your project as `src/worker.cr`:

```crystal
require "../config/*"
Granite::ORM.settings.logger = Mosquito::Base.logger

# if not using Quartz, remove
Quartz.config.logger         = Mosquito::Base.logger
Mosquito::Runner.start
```

## Creating jobs

It makes sense to put jobs in their own folder, for example at `src/jobs`. 

## Running in development

Your worker can be run using `crystal run src/worker.cr`, which is useful for development.

## Triggering jobs

In a controller or model:

```crystal
user = User.find #...
WelcomeEmailJob.new(user: user).enqueue
```

## Running in production

And add these lines to your applications `shard.yml`:

```diff
targets:
+  worker:
+    main: src/worker.cr
```

In production, run `shards build worker` to emit a binary at `src/worker`. Then start the worker with `bin/worker`.

## Notes

> Take note that no code reloading for jobs exists, so when a job is changed you must restart the worker.


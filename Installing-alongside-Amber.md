Using mosquito with [Amber](https://github.com/amberframework/amber) is simple.

Add this file to your project as `src/worker.cr`:

```crystal
require "../config/*"
Granite::ORM.settings.logger = Mosquito::Base.logger

# if not using Quartz, remove
Quartz.config.logger         = Mosquito::Base.logger
Mosquito::Runner.start
```

And add these lines to your applications `shard.yml`:

```diff
targets:
+  worker:
+    main: src/worker.cr
```

Your worker can be run using `crystal run src/worker.cr`, which is useful for development.

In production, run `shards build worker` to emit a binary at `src/worker`. Then start the worker with `bin/worker`.

> Take note that no code reloading for jobs exists, so when a job is changed you must restart the worker.


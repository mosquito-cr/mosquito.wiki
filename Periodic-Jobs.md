AKA CRON style jobs

Periodic jobs run according to a predefined period rather than manually enqueued.

## Job Design

Periodic jobs should be minimal and fast, but more important, they should be:

1. [Idempotent](https://en.wikipedia.org/wiki/Idempotence) - should be resilient enough to be run at _any_ frequency, regardless of the requested interval.
1. Immune to failure - no condition should exist in the job which leads to a broken application state.
1. Self sufficient - any input required to complete the task must be acquired as part of the task run.

## Execution Frequency

Jobs are declared so that they are run _at least_ every interval. No guarantee is provided they will not run more frequently. Specifically, a worker restart will execute every periodic job once.

Specify the execution frequency with the `run_every` method:

```crystal
class PeriodicallyPutsJob < Mosquito::PeriodicJob
  run_every 1.minute

  def perform
    emotions = %w{happy sad angry optimistic political skeptical epuhoric}
    puts "The time is now #{Time.now} and the wizard is feeling #{emotions.sample}"
  end
end
```

## Execution Environment

Periodic jobs are similar to CRON. The periodic scheduler has no application context and cannot imbue scheduled jobs with any knowledge about the application state. As a result, no inputs are available to periodic jobs. Any input required must be fetched during the #perform method.

## Retries

Periodic jobs are not retried. A periodic job is expected to run again later on a pre-existing schedule.
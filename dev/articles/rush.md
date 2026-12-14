# rush - Quick Reference

A quick reference cheatsheet for `rush`. See the
[tutorial](https://rush.mlr-org.com/dev/articles/tutorial.md) for a
detailed introduction.

## Worker Loop

``` r

library(rush)

worker_loop = function(rush) {
  while (!rush$terminated) {

    xs = list(x = runif(1L))
    key = rush$push_running_tasks(xss = list(xs))

    ys = list(y = sqrt(xs$x))
    rush$finish_tasks(key, yss = list(ys))
  }
}
```

## Rush Manager

``` r

config = redux::redis_config()

rush = rsh(network_id = "my_network", config = config)
rush
```


    ── <Rush> ──────────────────────────────────────────────────────────────────────
    • Running Workers: 0
    • Queued Tasks: 0
    • Running Tasks: 0
    • Finished Tasks: 0
    • Failed Tasks: 0

## Start Workers

``` r

mirai::daemons(n = 2L)

rush$start_workers(
  worker_loop = worker_loop,
  n_workers = 2L)
```

## Wait for Workers

``` r

rush$wait_for_workers(n = 2L)
```

## Fetch Results

``` r

rush$fetch_finished_tasks()
```

                   worker_id         x         y               keys
                      <char>     <num>     <num>             <char>
       1: freaky_pooch_38... 0.2320916 0.4817589 413d92cc-ecc7-4...
       2: freaky_pooch_38... 0.5504017 0.7418906 74184b6d-7743-4...
       3: freaky_pooch_38... 0.5007669 0.7076488 8e5cc273-713c-4...
       4: freaky_pooch_38... 0.6591247 0.8118649 864ad9ce-0708-4...
       5: snowy_adder_f25... 0.0682329 0.2612143 c7630333-0ce2-4...
      ---
    7690: freaky_pooch_38... 0.6044948 0.7774927 6dd99e67-017b-4...
    7691: snowy_adder_f25... 0.5451078 0.7383142 5973d44b-e3ae-4...
    7692: freaky_pooch_38... 0.5965500 0.7723665 563fe3bd-ee71-4...
    7693: snowy_adder_f25... 0.3050596 0.5523220 8676d131-a58a-4...
    7694: freaky_pooch_38... 0.8213312 0.9062732 e958f558-83cc-4...

## Stop Workers

``` r

rush$stop_workers(type = "kill")
```

## Tasks

| Component   | Description                                         |
|-------------|-----------------------------------------------------|
| `key`       | Unique task identifier                              |
| `xs`        | Named list of inputs                                |
| `ys`        | Named list of results                               |
| `state`     | `"running"`, `"finished"`,`"failed"`, or `"queued"` |
| `worker_id` | ID of the worker that ran the task                  |

## More fetch methods

``` r

rush$fetch_tasks()
```

                  x         y          worker_id condition               keys
              <num>     <num>             <char>    <list>             <char>
       1: 0.2320916 0.4817589 freaky_pooch_38...    [NULL] 413d92cc-ecc7-4...
       2: 0.0682329 0.2612143 snowy_adder_f25...    [NULL] c7630333-0ce2-4...
       3: 0.5504017 0.7418906 freaky_pooch_38...    [NULL] 74184b6d-7743-4...
       4: 0.5007669 0.7076488 freaky_pooch_38...    [NULL] 8e5cc273-713c-4...
       5: 0.6591247 0.8118649 freaky_pooch_38...    [NULL] 864ad9ce-0708-4...
      ---
    8184: 0.9739334 0.9868807 snowy_adder_f25...    [NULL] 8b362868-c0bc-4...
    8185: 0.8706344 0.9330779 freaky_pooch_38...    [NULL] 004f00c2-cb9e-4...
    8186: 0.9567252 0.9781233 snowy_adder_f25...    [NULL] 5d524c30-c024-4...
    8187: 0.9314886        NA freaky_pooch_38... <list[1]> 856d0c36-bb77-4...
    8188: 0.6745135 0.8212877 snowy_adder_f25...    [NULL] a1d8c2ef-f8b0-4...

``` r

rush$fetch_queued_tasks()
```

    Null data.table (0 rows and 0 cols)

``` r

rush$fetch_running_tasks()
```

    Null data.table (0 rows and 0 cols)

``` r

rush$fetch_failed_tasks()
```

               x          worker_id condition               keys
           <num>             <char>    <list>             <char>
    1: 0.9314886 freaky_pooch_38... <list[1]> 856d0c36-bb77-4...

``` r

rush$fetch_tasks_with_state(states = c("running", "finished"))
```

             state          worker_id         x         y               keys
            <char>             <char>     <num>     <num>             <char>
       1: finished freaky_pooch_38... 0.2320916 0.4817589 413d92cc-ecc7-4...
       2: finished freaky_pooch_38... 0.5504017 0.7418906 74184b6d-7743-4...
       3: finished freaky_pooch_38... 0.5007669 0.7076488 8e5cc273-713c-4...
       4: finished freaky_pooch_38... 0.6591247 0.8118649 864ad9ce-0708-4...
       5: finished snowy_adder_f25... 0.0682329 0.2612143 c7630333-0ce2-4...
      ---
    8183: finished freaky_pooch_38... 0.9389231 0.9689804 a898eea9-6a4e-4...
    8184: finished snowy_adder_f25... 0.9739334 0.9868807 8b362868-c0bc-4...
    8185: finished freaky_pooch_38... 0.8706344 0.9330779 004f00c2-cb9e-4...
    8186: finished snowy_adder_f25... 0.9567252 0.9781233 5d524c30-c024-4...
    8187: finished snowy_adder_f25... 0.6745135 0.8212877 a1d8c2ef-f8b0-4...

## Task Counts

``` r

rush$n_queued_tasks
```

    [1] 0

``` r

rush$n_running_tasks
```

    [1] 0

``` r

rush$n_finished_tasks
```

    [1] 8187

``` r

rush$n_failed_tasks
```

    [1] 1

## Push Tasks to Queue

``` r

xss = replicate(25, list(x = runif(1L)), simplify = FALSE)

rush$push_tasks(xss = xss)
```

## Pop Task from Queue

Only a `RushWorker` can pop tasks from the queue.

``` r

rush_worker = RushWorker$new("my_network")

task = rush_worker$pop_task()
task
```

    $xs
    $xs$x
    [1] 0.8166185


    $key
    [1] "7093268e-e1bd-4698-81f7-86b8415bf0e6"

``` r

worker_loop = function(rush) {
  repeat {
    task = rush$pop_task()
    if (is.null(task)) break

    ys = list(y = sqrt(task$xs$x))
    rush$finish_tasks(task$key, yss = list(ys))
  }
}
```

## Local Workers

``` r

rush$start_local_workers(
  worker_loop = worker_loop,
  n_workers = 2)
```

## Script Workers

``` r

script = rush$worker_script(worker_loop = worker_loop)
cat(script)
```

    Rscript -e 'rush::start_worker(network_id = "my_network", config = list(scheme = "redis", host = "127.0.0.1", port = "6379"))'

## Heartbeats

``` r

script = rush$worker_script(
  worker_loop = worker_loop,
  heartbeat_period = 10,
  heartbeat_expire = 30)
```

## Reset Network

``` r

rush$reset()
```

## Handling R Errors

``` r

worker_loop = function(rush) {
  while (!rush$terminated) {

    xs = list(x = runif(1))
    key = rush$push_running_tasks(xss = list(xs))

    tryCatch({
      ys = list(y = some_function(xs$x))
      rush$finish_tasks(key, yss = list(ys))
    }, error = function(e) {
      rush$fail_tasks(key, conditions = list(list(message = e$message)))
    })
  }
}
```

## Detecting Lost Workers

``` r

rush$detect_lost_workers()
```

    character(0)

## Logging

``` r

worker_loop = function(rush) {
  lg = lgr::get_logger("mlr3/rush")
  lg$info("Worker %s started on %s", rush$worker_id, rush$hostname)
}

rush$start_workers(
  worker_loop = worker_loop,
  n_workers = 2,
  lgr_thresholds = c(rush = "info"))
```

``` r

rush$print_log()
```

## Debugging

``` r

rush_worker = RushWorker$new("test-network")

worker_loop(rush_worker)
```

``` r

mirai::daemons(1L)

worker_ids = rush$start_workers(
  worker_loop = worker_loop,
  n_workers = 1,
  message_log = "message",
  output_log = "output")
```

## Rush Plan

``` r

rush_plan(
  n_workers = 4,
  config = redux::redis_config(),
  worker_type = "mirai")
```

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

                   worker_id           x          y               keys
                      <char>       <num>      <num>             <char>
       1: mauve_rhino_a2b... 0.947938784 0.97362148 36979de1-a590-4...
       2: baryte_zorilla_... 0.607246076 0.77925995 3803e7e5-12d6-4...
       3: mauve_rhino_a2b... 0.817478379 0.90414511 a69dc6ed-db67-4...
       4: mauve_rhino_a2b... 0.644947665 0.80308634 a7a24104-2270-4...
       5: baryte_zorilla_... 0.251462904 0.50146077 3ec370f8-dab2-4...
      ---
    8391: baryte_zorilla_... 0.461645900 0.67944529 a4a87dea-d416-4...
    8392: mauve_rhino_a2b... 0.546254265 0.73909016 59f0acdd-15e1-4...
    8393: baryte_zorilla_... 0.304761397 0.55205199 7e26caf1-867c-4...
    8394: mauve_rhino_a2b... 0.957813804 0.97867962 2125154d-e168-4...
    8395: baryte_zorilla_... 0.006765401 0.08225206 3b77532d-2f91-4...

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

                   x         y          worker_id               keys
               <num>     <num>             <char>             <char>
       1: 0.60724608 0.7792600 baryte_zorilla_... 3803e7e5-12d6-4...
       2: 0.94793878 0.9736215 mauve_rhino_a2b... 36979de1-a590-4...
       3: 0.81747838 0.9041451 mauve_rhino_a2b... a69dc6ed-db67-4...
       4: 0.25146290 0.5014608 baryte_zorilla_... 3ec370f8-dab2-4...
       5: 0.64494766 0.8030863 mauve_rhino_a2b... a7a24104-2270-4...
      ---
    9028: 0.17632599 0.4199119 mauve_rhino_a2b... f59e217d-9397-4...
    9029: 0.72174372 0.8495550 mauve_rhino_a2b... de091039-22a8-4...
    9030: 0.04469082 0.2114020 baryte_zorilla_... 1998677d-807f-4...
    9031: 0.82374745 0.9076053 mauve_rhino_a2b... 3669b107-ac95-4...
    9032: 0.71795321 0.8473212 baryte_zorilla_... 2bc7d452-ecbd-4...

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

    Null data.table (0 rows and 0 cols)

``` r

rush$fetch_tasks_with_state(states = c("running", "finished"))
```

             state          worker_id          x         y               keys
            <char>             <char>      <num>     <num>             <char>
       1: finished mauve_rhino_a2b... 0.94793878 0.9736215 36979de1-a590-4...
       2: finished baryte_zorilla_... 0.60724608 0.7792600 3803e7e5-12d6-4...
       3: finished mauve_rhino_a2b... 0.81747838 0.9041451 a69dc6ed-db67-4...
       4: finished mauve_rhino_a2b... 0.64494766 0.8030863 a7a24104-2270-4...
       5: finished baryte_zorilla_... 0.25146290 0.5014608 3ec370f8-dab2-4...
      ---
    9028: finished mauve_rhino_a2b... 0.17632599 0.4199119 f59e217d-9397-4...
    9029: finished baryte_zorilla_... 0.04469082 0.2114020 1998677d-807f-4...
    9030: finished mauve_rhino_a2b... 0.72174372 0.8495550 de091039-22a8-4...
    9031: finished mauve_rhino_a2b... 0.82374745 0.9076053 3669b107-ac95-4...
    9032: finished baryte_zorilla_... 0.71795321 0.8473212 2bc7d452-ecbd-4...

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

    [1] 9032

``` r

rush$n_failed_tasks
```

    [1] 0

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
    [1] 0.429334


    $key
    [1] "528ffeb2-ee5d-43f8-9bb5-ffc9401e328a"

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

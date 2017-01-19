### Example 1: Simple Random number control

```
f <- function(a){rnorm(a)}
set.seed(104)
gapply(f, a=1:3)

```

### Example 2: Running Chunks of Replications

This runs `f` 6 times (2 chunks of 3 replications) for each value of `a`.
 
```
f <- function(a, chunk){rnorm(a)}
gapply(f, a=1:2, chunk=1:2, .reps=3)

# runs replications in parallel, requesting 3 cores
gapply(f, a=1:2, chunk=1:2, .reps=3, .mc.cores=3)  

```


### Example 3: Using `SGE_TASK_ID` for random number control and caching

Since each `SGE_TASK_ID` is a unique identifier for each job, it can be used to set seeds for jobs.

```
f <- function(a){
  id <- as.numeric(Sys.getenv("SGE_TASK_ID"))
  set.seed(id)
  res <- rnorm(a)
  return(res)
}
plan <- gapply(f, a=1:3, .eval=F)
setup(plan, .reps=5)
submit()
collect(plan) %>% tidy
```

`SGE_TASK_ID` can also be used to save intermediate results (or caching). Simply build directories using `paste`.

```
f <- function(a, rep){
  id <- as.numeric(Sys.getenv("SGE_TASK_ID"))
  res <- rnorm(a)
  system("mkdir -p dir")
  fn <- paste0("dir/", id, ".Rdata")
  save(res, file=fn) 
  return(res)
}
plan <- gapply(f, a=1:3, rep=1:5, .eval=F)
plan <- setup(plan)
submit()
collect(plan) %>% tidy
```

When testing locally, it's helpful to test if `SGE_TASK_ID` is set. For this, one option is:

`is.na(as.numeric(Sys.getenv("SGE_TASK_ID")))`

### Example 4: Replication chunking, caching, and random number control of each replication.

The goal is to run multiple replications within each job, cache the intermediate results of each replication, and control random numbers for each replication. One option for this is as follows.

To tidy results, simply stack the results with `stack_list` and merge with the arguments in `do_one`.

```
library(parallel)

do_one <- function(a, chunk, reps=3){
  f <- function(rep, a, chunk){
    set.seed(rep + chunk)
    res <- rnorm(1)
    fn <- paste0("fldr/", chunk, "/", rep, ".Rdata")
    system(paste0("mkdir -p ", fn))
    save(res, fn=fn) # caches the results of each replication and chunk
    return(res)
  }

  res <- mclapply(1:reps, f, chunk=chunk, a=a, mc.cores=reps)
  args <- data.frame(a=a, chunk=chunk)
  data.frame(args[rep(1, reps), ], stack_list(res)) # used to tidy results
}

# Instead of 'tidy', now just bind_rows directly

grid_apply(do_one, a=1:2, chunk=1:2, .verbose=0) %>% bind_rows
grid_apply(do_one, a=1:2, chunk=1:2, .verbose=0) %>% bind_rows

# SGE:

plan <- grid_apply(do_one, a=1:2, chunk=1:2, .verbose=0, .eval=F)
setup(plan)
collect(plan, ...) %>% bind_rows

### Example 1: Simple Random number control

```
f <- function(a){rnorm(a)}
set.seed(104)
gapply(f, a=1:3)

```

### Example 2: Using `SGE_TASK_ID` for random number control and caching

Since each `SGE_TASK_ID` is unique, it can be used to set seeds for jobs

```
f <- function(a){
  id <- as.numeric(Sys.getenv("SGE_TASK_ID"))
  set.seed(id)
  res <- rnorm(a)
  return(res)
}
plan <- gapply(f, a=1:3, .eval=F)
setup(plan, .reps=5)
```

Here is an example of caching:

```
f <- function(a, rep){
  id <- as.numeric(Sys.getenv("SGE_TASK_ID"))
  res <- rnorm(a)
  fn <- paste0("dir/", rep, ".Rdata')
  save(res, file=fn) 
  return(res)
}
plan <- gapply(f, a=1:3, rep=1:5, .eval=F)
setup(plan)
```

To see if `SGE_TASK_ID` is set you can:

`is.na(as.numeric(Sys.getenv("SGE_TASK_ID")))`

### Example 3: Chunking, caching, and random number control of each replication.

The goal is to run multiple replications within each job, cache the intermediate results, and control random numbers for each replication. This can be done like the following:

```
library(parallel)

f <- function(rep, a, chunk){
  set.seed(rep + chunk)
  res <- rnorm(1)
  fn <- paste0("fldr/", chunk, "/", rep, ".Rdata")
  system(paste0("mkdir -p ", fn))
  save(res, fn=fn) # caches the results of each replication and chunk
  return(res)
}

do_one <- function(a, chunk, reps=3){
  set.seed(chunk)
  res <- mclapply(1:reps, f, chunk=chunk, a=a, mc.cores=reps)
  args <- data.frame(a=a, chunk=chunk)
  data.frame(args[rep(1, reps), ], stack_list(res))
}

# Instead of 'tidy', now just bind_rows directly

grid_apply(do_one, a=1:2, chunk=1:2, .verbose=0) %>% bind_rows
grid_apply(do_one, a=1:2, chunk=1:2, .verbose=0) %>% bind_rows

# SGE:

plan <- grid_apply(do_one, a=1:2, chunk=1:2, .verbose=0, .eval=F)
setup(plan)
collect(plan, ...) %>% bind_rows

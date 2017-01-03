### Example 1: Random number control of each chunk
f <- function(a){
  id <- as.numeric(Sys.getenv("SGE_TASK_ID"))
  set.seed(id)
  rnorm(a)
}
plan <- gapply(f, a=1:3, .eval=F)
setup(plan)

### Example 1: Chunking, caching, and random number control of each replication.

```library(distributr)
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

plan <- grid_apply(do_one, a=1:2, chunk=1:2, .verbose=0, .eval=F)
setup(plan)
collect(plan, ...) %>% bind_rows

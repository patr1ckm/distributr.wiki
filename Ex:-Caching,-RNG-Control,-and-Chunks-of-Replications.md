## Example 1: Simple Random number control
Simply setting the seed before a call to `gapply` makes results reproducible, as expected.

```
f <- function(a){rnorm(a)}
set.seed(104)
o1 <- gapply(f, a=1:3)

set.seed(104)
o2 <- gapply(f, a=1:3)

all.equal(o1, o2)
```
```
[1] TRUE
```

## Example 2: Running Chunks of Replications

Rather than running all replications at once, running chunks of replications in an SGE job can help with efficiency or memory use. The following example runs `f` 6 times (2 chunks of 3 replications) for each value of `a`.
 
```
f <- function(a, chunk){rnorm(1, a)}
gapply(f, a=1:2, chunk=1:2, .reps=2) %>% head
```

```
....# A tibble: 6 × 5
      a chunk  .rep   key      value
  <int> <int> <int> <chr>      <dbl>
1     1     1     1    V1  2.2694706
2     1     1     2    V1 -0.5362543
3     2     1     1    V1  1.3827863
4     2     1     2    V1  1.7818914
5     1     2     1    V1  1.2527536
6     1     2     2    V1  1.0179351
```

## Example 3: Using `SGE_TASK_ID` for random number control and caching

When submitting task arrays on sun grid engine, the environment variable `SGE_TASK_ID` is a unique identifier that is set for each job. It can be used to set seeds or cache results.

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


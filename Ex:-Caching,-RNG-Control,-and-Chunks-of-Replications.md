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

### SGE
Setting the `.seed` argument in `setup` uses L'ecuyer-CMRG streams for reproducible random number generation by saving and accessing seeds from `seeds.Rdata`. 

A unique seed is generated for each independent job in the argument grid. Subsequent calls to `setup` using the same `.seed` generate the same seeds and reproducible results. See `parallel::nextRNGStream` for details.

```
f <- function(a, rep){
  res <- rnorm(a)
  return(res)
}
plan <- gapply(f, a=1:3, rep=1:5, .eval=F)
plan <- setup(plan, .seed=104)
submit()
```

## Example 2: Running Chunks of Replications

Rather than running all replications at once, running chunks of replications in an SGE job can help with efficiency or memory use. The following example runs `f` 6 times (2 chunks of 3 replications) for each value of `a`.
 
```
f <- function(a, chunk){rnorm(1, a)}
head(gapply(f, a=1:2, chunk=1:2, .reps=2))
```

```
....# A tibble: 6 × 5
  a chunk .rep     value
1 1     1    1 0.8123378
2 1     1    2 1.5249328
3 2     1    1 0.8540056
4 2     1    2 1.5088507
5 1     2    1 0.6316989
6 1     2    2 0.9915852
```

## Example 3: Using `SGE_TASK_ID` for caching intermediate results


The environmental variable `SGE_TASK_ID` can be used to save intermediate results (or caching). It can be accessed easily using the function `sge_task_id()`. Directories and filenames can be constructed using `paste`.

```
f <- function(a, rep){
  id <- sge_task_id()
  res <- rnorm(a)
  system("mkdir -p dir")
  fn <- paste0("dir/", id, ".Rdata")
  save(res, file=fn) 
  return(res)
}
plan <- gapply(f, a=1:3, rep=1:5, .eval=F)
plan <- setup(plan)
submit()
tidy(collect(plan))
```

When testing locally, it's helpful to test if `SGE_TASK_ID` is set using `on_sge()`. See `?sge_env` for other environmental variables set by SGE.


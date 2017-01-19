When the `do.one` doesn't take very much time, it can be helpful to submit more than one set of arguments to SGE in each job, or to parallelize locally over a larger number of conditions. The easiest way to do that is to nest `gapply` within `do.one`. `do.one` will contain the parameters to run in parallel by separate jobs or cores, while the inner `gapply` contains the arguments to run within each job.

Since the result of `do.one` is already tidy, we use `tidy(., stack=FALSE)` to merge the results with the argument grid.

## Local execution

```
  
  do.one <- function(a, b){
    do.inner <- function(x, y){x+y}
    gapply(do.inner, x=c(a, a+b), y=c(b, b+a), .reps=2)
  }
  res <- grid_apply(do.one, a=1:2, b=1:2, .reps=1) %>% tidy(., stack=FALSE)

```

## SGE

```
res <- grid_apply(do.one, a=1:2, b=1:2, .reps=1, .eval=FALSE)
setup(res, .mc.cores=2)
collect(res) %>% tidy(., stack=FALSE)

```

Produces

```
# A tibble: 32 × 8
       a     b  .rep     x     y  .rep   key value
*  <int> <int> <int> <int> <int> <int> <chr> <int>
1      1     1     1     1     1     1    V1     2
2      1     1     1     1     1     2    V1     2
3      1     1     1     2     1     1    V1     3
4      1     1     1     2     1     2    V1     3
5      1     1     1     1     2     1    V1     3
6      1     1     1     1     2     2    V1     3
7      1     1     1     2     2     1    V1     4
8      1     1     1     2     2     2    V1     4
9      2     1     1     2     1     1    V1     3
10     2     1     1     2     1     2    V1     3
# ... with 22 more rows
```
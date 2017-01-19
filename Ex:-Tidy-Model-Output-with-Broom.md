If you are fitting many models within an inner loop of a grid search, it can be helpful to produce tidy model output using packages like `broom`. Since the result is already tidy, use `distributr::tidy(., stack=FALSE)` to merge the results. Here's an example:

```
library(broom)
library(distributr)

do.one <- function(n, sig){
  e <- rnorm(n, 0, sig)
  x <- rnorm(n)
  y <- x * 5 + e
  o <- broom::tidy(lm(y ~ x))
  return(o)
}

grid_apply(do.one, n=500, sig=10, .reps=5) %>% tidy(., stack=F)
```

Produces

```
.# A tibble: 4 × 8
      n   sig  .rep        term   estimate std.error  statistic
* <dbl> <dbl> <int>       <chr>      <dbl>     <dbl>      <dbl>
1   500    10     1 (Intercept) -0.2223223 0.4597081 -0.4836163
2   500    10     1           x  6.0651053 0.4626427 13.1096963
3   500    10     2 (Intercept) -0.3524494 0.4247464 -0.8297878
4   500    10     2           x  4.7877477 0.4189717 11.4273774
# ... with 1 more variables: p.value <dbl>
```

Currently you need to use `broom::tidy` within `do.one` so that R knows what `tidy` method is being referred to.
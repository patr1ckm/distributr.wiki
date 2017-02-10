
Sometimes, operations in `f` fail. When running `f` repeatedly in parallel, the best way to handle these failures is to wrap unsafe operations in `try`. Consider the following example, which simulates an operation that only fails sometimes:

```
f <- function(x){
  if(x < 3){ x <- try(stop("ERRRRRR!")) }
  x
}
res <- mclapply(1:4, f, mc.cores=2)
```

```
[[1]]
[1] "Error in try(stop(\"ERRRRRR!\")) : ERRRRRR!\n"
attr(,"class")
[1] "try-error"
attr(,"condition")
<simpleError in doTryCatch(return(expr), name, parentenv, handler): ERRRRRR!>

[[2]]
[1] "Error in try(stop(\"ERRRRRR!\")) : ERRRRRR!\n"
attr(,"class")
[1] "try-error"
attr(,"condition")
<simpleError in doTryCatch(return(expr), name, parentenv, handler): ERRRRRR!>

[[3]]
[1] 3

[[4]]
[1] 4
```

If the unsafe operation is not wrapped in `try`, all affected cores will fail. This is bad, because no results are returned from the affected processes.

```
f <- function(x){
  if(x < 3){ x <- stop("ERRRRR!") }
  x
}

res <- mclapply(1:6, f, mc.cores=2)
```
```
Warning message:
In mclapply(1:4, try(f), mc.cores = 2) :
  all scheduled cores encountered errors in user code
```

Note that wrapping *the assignment* with `try` will cause `x` to not be assigned, and can also fail catastrophically: 

```
f <- function(x){
  if(x < 3){ try(x <- stop("ERRRRR!"))}
  x
}
res <- mclapply(1:4, f, mc.cores=2)
```
```
Warning message:
In mclapply(1:4, try(f), mc.cores = 2) :
  all scheduled cores encountered errors in user code
```
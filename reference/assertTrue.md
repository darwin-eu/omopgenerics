# Assert that an expression is TRUE.

Assert that an expression is TRUE.

## Usage

``` r
assertTrue(
  x,
  null = FALSE,
  empty = TRUE,
  nm = deparse1(substitute(x), backtick = TRUE),
  call = parent.frame(),
  msg = NULL
)
```

## Arguments

- x:

  Expression to check.

- null:

  Whether it can be `NULL`.

- empty:

  Whether zero elements or rows are allowed. If `FALSE` and no size
  constraint is supplied, at least one element or row is required.

- nm:

  Name to use in error messages. Defaults to the expression supplied to
  `x`.

- call:

  Call argument passed to `cli` functions.

- msg:

  Custom error message.

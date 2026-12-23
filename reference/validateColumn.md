# Validate whether a variable points to a certain existing column in a table.

Validate whether a variable points to a certain existing column in a
table.

## Usage

``` r
validateColumn(
  column,
  x,
  type = c("character", "date", "logical", "numeric", "integer"),
  validation = "error",
  null = FALSE,
  empty = TRUE,
  nm = deparse1(substitute(column), backtick = TRUE),
  call = parent.frame()
)
```

## Arguments

- column:

  Name of a column that you want to check exists in `x` table.

- x:

  Table to check if the column exists.

- type:

  Type of the column.

- validation:

  How to perform validation: "error", "warning".

- null:

  Whether `NULL` is accepted.

- empty:

  Whether zero elements or rows are allowed. If `FALSE` and no size
  constraint is supplied, at least one element or row is required.

- nm:

  Name to use in error messages. Defaults to the expression supplied to
  `column`.

- call:

  Call argument passed to `cli` functions.

## Value

the validated name

## Examples

``` r
x <- dplyr::tibble(a = 1, b = "xxx")

validateColumn("a", x, validation = "warning")
#> [1] "a"
validateColumn("a", x, type = "character", validation = "warning")
#> Warning: ! a type must be a choice of: `character`; but it is numeric.
#> [1] "a"
validateColumn("a", x, type = "numeric", validation = "warning")
#> [1] "a"
validateColumn("not_existing", x, type = "numeric", validation = "warning")
#> Warning: ! not_existing column does not exist.
#> [1] "not_existing"
```

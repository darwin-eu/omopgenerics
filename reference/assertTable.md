# Assert that an object is a table.

Assert that an object is a table.

## Usage

``` r
assertTable(
  x,
  class = NULL,
  numberColumns = NULL,
  numberRows = NULL,
  columns = character(),
  allowExtraColumns = TRUE,
  null = FALSE,
  empty = TRUE,
  unique = FALSE,
  nm = deparse1(substitute(x), backtick = TRUE),
  call = parent.frame(),
  msg = NULL
)
```

## Arguments

- x:

  Variable to check.

- class:

  A class that the table must have: "tbl", "data.frame", "tbl_sql", ...

- numberColumns:

  A single value for the exact number of columns, or two values for the
  inclusive minimum and maximum number of columns.

- numberRows:

  A single value for the exact number of rows, or two values for the
  inclusive minimum and maximum number of rows.

- columns:

  Name of the columns required.

- allowExtraColumns:

  Whether extra columns are allowed.

- null:

  Whether it can be `NULL`.

- empty:

  Whether zero elements or rows are allowed. If `FALSE` and no size
  constraint is supplied, at least one element or row is required.

- unique:

  Whether it has to contain unique rows.

- nm:

  Name to use in error messages. Defaults to the expression supplied to
  `x`.

- call:

  Call argument passed to `cli` functions.

- msg:

  Custom error message.

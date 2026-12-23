# Helper for consistent documentation of assertion functions.

Helper for consistent documentation of assertion functions.

## Arguments

- x:

  Variable to check.

- length:

  Required length or an inclusive range of lengths. A single value
  requires an exact length; two values specify the minimum and maximum
  allowed lengths. If `NULL`, length is not checked.

- na:

  Whether it can contain NA values.

- null:

  Whether it can be NULL.

- empty:

  Whether zero elements or rows are allowed. If `FALSE` and no size
  constraint is supplied, at least one element or row is required.

- unique:

  Whether it has to contain unique elements.

- named:

  Whether it has to be named.

- nm:

  Name to use in error messages. Defaults to the expression supplied to
  `x`.

- call:

  Call argument that will be passed to `cli`.

- msg:

  Custom error message.

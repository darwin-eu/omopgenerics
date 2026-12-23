# Log a message to a logFile

The message is written to the logFile and displayed in the console, if
`logFile` does not exist the message is only displayed in the console.
*cli* formatting is preserved in the console and removed from the text
file.

## Usage

``` r
logMessage(
  message = "Start logging file",
  logLevel = NULL,
  logFile = getOption("omopgenerics.logFile")
)
```

## Arguments

- message:

  Message to log. *cli* expressions in braces are evaluated in the
  calling environment.

- logLevel:

  Optional label for the log file: "INFO", "ERROR", "WARN", or a
  non-negative integerish number, rounded to the nearest integer.
  Numeric levels are written as `M-01`, `M-02`, etc. Named levels add a
  symbol to the console output; all levels are displayed as messages,
  without filtering or signalling warnings or errors.

- logFile:

  File path to write logging messages. Create a logFile with
  [`createLogFile()`](https://darwin-eu.github.io/omopgenerics/reference/createLogFile.md).

## Value

Invisible TRUE if the logging message is written to a log file.

## Examples

``` r
library(dplyr)

logFile <- tempfile(pattern = "log_{date}_{time}", fileext = ".txt")
createLogFile(logFile = logFile)
#> ! Overwriting current log file
#> ℹ Creating log file: /tmp/RtmpzuMl5M/log_2026_12_23_22_09_381b5b3d947475.txt.
#> ℹ [2026-12-23 22:09:38] - Log file created

logMessage("Starting analysis")
#> [2026-12-23 22:09:38] - Starting analysis
1 + 1
#> [1] 2
logMessage("Analysis finished")
#> [2026-12-23 22:09:38] - Analysis finished

x <- c("a", "b", "c")
for (i in seq_along(x)) {
  logMessage("{x[i]}")
}
#> [2026-12-23 22:09:38] - a
#> [2026-12-23 22:09:38] - b
#> [2026-12-23 22:09:38] - c

res <- summariseLogFile()
#> ℹ [2026-12-23 22:09:38] - Exporting log file

glimpse(res)
#> Rows: 13
#> Columns: 13
#> $ result_id        <int> 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1
#> $ cdm_name         <chr> "unknown", "unknown", "unknown", "unknown", "unknown"…
#> $ group_name       <chr> "overall", "overall", "overall", "overall", "overall"…
#> $ group_level      <chr> "overall", "overall", "overall", "overall", "overall"…
#> $ strata_name      <chr> "log_id", "log_id", "log_id", "log_id", "log_id", "lo…
#> $ strata_level     <chr> "1", "1", "2", "2", "3", "3", "4", "4", "5", "5", "6"…
#> $ variable_name    <chr> "Log file created", "Log file created", "Starting ana…
#> $ variable_level   <chr> "INFO", "INFO", NA, NA, NA, NA, NA, NA, NA, NA, NA, N…
#> $ estimate_name    <chr> "date_time", "elapsed_time", "date_time", "elapsed_ti…
#> $ estimate_type    <chr> "character", "integer", "character", "integer", "char…
#> $ estimate_value   <chr> "2026-12-23 22:09:38", "0", "2026-12-23 22:09:38", "0…
#> $ additional_name  <chr> "overall", "overall", "overall", "overall", "overall"…
#> $ additional_level <chr> "overall", "overall", "overall", "overall", "overall"…

tidy(res)
#> # A tibble: 7 × 6
#>   cdm_name log_id variable_name      variable_level date_time       elapsed_time
#>   <chr>    <chr>  <chr>              <chr>          <chr>                  <int>
#> 1 unknown  1      Log file created   INFO           2026-12-23 22:…            0
#> 2 unknown  2      Starting analysis  NA             2026-12-23 22:…            0
#> 3 unknown  3      Analysis finished  NA             2026-12-23 22:…            0
#> 4 unknown  4      a                  NA             2026-12-23 22:…            0
#> 5 unknown  5      b                  NA             2026-12-23 22:…            0
#> 6 unknown  6      c                  NA             2026-12-23 22:…            0
#> 7 unknown  7      Exporting log file INFO           2026-12-23 22:…           NA
```

# Summarise and extract the information of a log file into a `summarised_result` object.

Summarise and extract the information of a log file into a
`summarised_result` object.

## Usage

``` r
summariseLogFile(
  logFile = getOption("omopgenerics.logFile"),
  cdmName = "unknown",
  exportMessage = "Exporting log file"
)
```

## Arguments

- logFile:

  File path to the log file to summarise. Create a logFile with
  [`createLogFile()`](https://darwin-eu.github.io/omopgenerics/reference/createLogFile.md).

- cdmName:

  Name of the cdm for the `summarised_result` object.

- exportMessage:

  String with the final message of log file export. *cli* expressions in
  braces are evaluated in the calling environment.

## Value

A `summarised_result` with the information from the log file.

## Examples

``` r
library(dplyr)

logFile <- tempfile(pattern = "log_{date}_{time}", fileext = ".txt")
createLogFile(logFile = logFile)
#> ! Overwriting current log file
#> ℹ Creating log file: /tmp/RtmpoYi7xl/log_2026_12_23_22_14_161a347c1d0644.txt.
#> ℹ [2026-12-23 22:14:16] - Log file created

logMessage("Starting analysis")
#> [2026-12-23 22:14:16] - Starting analysis
1 + 1
#> [1] 2
logMessage("Analysis finished")
#> [2026-12-23 22:14:16] - Analysis finished

res <- summariseLogFile()
#> ℹ [2026-12-23 22:14:16] - Exporting log file

glimpse(res)
#> Rows: 7
#> Columns: 13
#> $ result_id        <int> 1, 1, 1, 1, 1, 1, 1
#> $ cdm_name         <chr> "unknown", "unknown", "unknown", "unknown", "unknown"…
#> $ group_name       <chr> "overall", "overall", "overall", "overall", "overall"…
#> $ group_level      <chr> "overall", "overall", "overall", "overall", "overall"…
#> $ strata_name      <chr> "log_id", "log_id", "log_id", "log_id", "log_id", "lo…
#> $ strata_level     <chr> "1", "1", "2", "2", "3", "3", "4"
#> $ variable_name    <chr> "Log file created", "Log file created", "Starting ana…
#> $ variable_level   <chr> "INFO", "INFO", NA, NA, NA, NA, "INFO"
#> $ estimate_name    <chr> "date_time", "elapsed_time", "date_time", "elapsed_ti…
#> $ estimate_type    <chr> "character", "integer", "character", "integer", "char…
#> $ estimate_value   <chr> "2026-12-23 22:14:16", "0", "2026-12-23 22:14:16", "0…
#> $ additional_name  <chr> "overall", "overall", "overall", "overall", "overall"…
#> $ additional_level <chr> "overall", "overall", "overall", "overall", "overall"…

tidy(res)
#> # A tibble: 4 × 6
#>   cdm_name log_id variable_name      variable_level date_time       elapsed_time
#>   <chr>    <chr>  <chr>              <chr>          <chr>                  <int>
#> 1 unknown  1      Log file created   INFO           2026-12-23 22:…            0
#> 2 unknown  2      Starting analysis  NA             2026-12-23 22:…            0
#> 3 unknown  3      Analysis finished  NA             2026-12-23 22:…            0
#> 4 unknown  4      Exporting log file INFO           2026-12-23 22:…           NA
```

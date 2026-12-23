# Changelog

## omopgenerics 1.4.3

CRAN release: 2026-12-23

- Add logLevel for logging by
  [@catalamarti](https://github.com/catalamarti) in
  [\#904](https://github.com/darwin-eu/omopgenerics/issues/904)
- Allow tidyselect expressions and renaming when subsetting codelists by
  [@catalamarti](https://github.com/catalamarti) in
  [\#903](https://github.com/darwin-eu/omopgenerics/issues/903)
- explicitly export dates using %Y-%m-%d format by
  [@catalamarti](https://github.com/catalamarti) in
  [\#898](https://github.com/darwin-eu/omopgenerics/issues/898)
- Customise log messages by
  [@catalamarti](https://github.com/catalamarti) in
  [\#896](https://github.com/darwin-eu/omopgenerics/issues/896)
- Report better errors for result ids by
  [@catalamarti](https://github.com/catalamarti) in
  [\#909](https://github.com/darwin-eu/omopgenerics/issues/909)
- Prevent preserved words to be included in settings by
  [@catalamarti](https://github.com/catalamarti) in
  [\#908](https://github.com/darwin-eu/omopgenerics/issues/908)
- better error message for codelists by
  [@catalamarti](https://github.com/catalamarti) in
  [\#907](https://github.com/darwin-eu/omopgenerics/issues/907)
- fix edge case for empty vectors by
  [@catalamarti](https://github.com/catalamarti) in
  [\#906](https://github.com/darwin-eu/omopgenerics/issues/906)
- safe parsing columns at import codelists by
  [@catalamarti](https://github.com/catalamarti) in
  [\#905](https://github.com/darwin-eu/omopgenerics/issues/905)
- update assert functionalities by
  [@catalamarti](https://github.com/catalamarti) in
  [\#910](https://github.com/darwin-eu/omopgenerics/issues/910)

## omopgenerics 1.4.2

CRAN release: 2026-09-08

- Use read.csv to import codelsits by
  [@edward-burn](https://github.com/edward-burn) in
  [\#885](https://github.com/darwin-eu/omopgenerics/issues/885)
- Add support for OMOP CDM 5.5 by
  [@catalamarti](https://github.com/catalamarti) in
  [\#887](https://github.com/darwin-eu/omopgenerics/issues/887)

## omopgenerics 1.4.1

CRAN release: 2026-07-23

- Insert only the first 5 lines of cars dataset by
  [@catalamarti](https://github.com/catalamarti) in
  [\#870](https://github.com/darwin-eu/omopgenerics/issues/870)
- Allow to import files from a url by
  [@catalamarti](https://github.com/catalamarti) in
  [\#871](https://github.com/darwin-eu/omopgenerics/issues/871)
- Export `supportedCdmVersions` by
  [@catalamarti](https://github.com/catalamarti) in
  [\#876](https://github.com/darwin-eu/omopgenerics/issues/876)
- Insert concept ids as table by
  [@catalamarti](https://github.com/catalamarti) in
  [\#879](https://github.com/darwin-eu/omopgenerics/issues/879)
- Ungroup in newSummarisedResult to prepent uninfromative error message
  by [@catalamarti](https://github.com/catalamarti) in
  [\#881](https://github.com/darwin-eu/omopgenerics/issues/881)
- Add softValidation options by
  [@catalamarti](https://github.com/catalamarti) in
  [\#875](https://github.com/darwin-eu/omopgenerics/issues/875)
- Add `cli` evaluate in log messages by
  [@catalamarti](https://github.com/catalamarti) in
  [\#883](https://github.com/darwin-eu/omopgenerics/issues/883)
- Create
  [`guessCdmVersion()`](https://darwin-eu.github.io/omopgenerics/reference/guessCdmVersion.md)
  function by [@catalamarti](https://github.com/catalamarti) in
  [\#882](https://github.com/darwin-eu/omopgenerics/issues/882)

## omopgenerics 1.4.0

CRAN release: 2026-06-17

- Create importCodelistWithDetails and exportCodelistWithDetails by
  [@catalamarti](https://github.com/catalamarti) in
  [\#839](https://github.com/darwin-eu/omopgenerics/issues/839)
- Provide better error message by
  [@catalamarti](https://github.com/catalamarti) in
  [\#834](https://github.com/darwin-eu/omopgenerics/issues/834)
- Use type = NULL (json + csv) by default in inport function by
  [@catalamarti](https://github.com/catalamarti) in
  [\#841](https://github.com/darwin-eu/omopgenerics/issues/841)
- Add methods for cdm_table (read, drop, insert, list, indexes) by
  [@catalamarti](https://github.com/catalamarti) in
  [\#837](https://github.com/darwin-eu/omopgenerics/issues/837)
- Assign method for cdmName by
  [@catalamarti](https://github.com/catalamarti) in
  [\#833](https://github.com/darwin-eu/omopgenerics/issues/833)
- Change casted to cast by [@ablack3](https://github.com/ablack3) in
  [\#814](https://github.com/darwin-eu/omopgenerics/issues/814)
- Allow uniqueId(n = 0) to work by
  [@catalamarti](https://github.com/catalamarti) in
  [\#842](https://github.com/darwin-eu/omopgenerics/issues/842)
- Add integerish argument to validateWindowArgument by
  [@catalamarti](https://github.com/catalamarti) in
  [\#844](https://github.com/darwin-eu/omopgenerics/issues/844)
- Create filterResult function by
  [@catalamarti](https://github.com/catalamarti) in
  [\#845](https://github.com/darwin-eu/omopgenerics/issues/845)
- Add argument `nm` to assert and validate functions to allow naming of
  the input by [@catalamarti](https://github.com/catalamarti) in
  [\#847](https://github.com/darwin-eu/omopgenerics/issues/847)
- Add null = FALSE argument to validateColumn by
  [@catalamarti](https://github.com/catalamarti) in
  [\#848](https://github.com/darwin-eu/omopgenerics/issues/848)
- Correct message for cohort_end_date \< cohort_start_date by
  [@catalamarti](https://github.com/catalamarti) in
  [\#851](https://github.com/darwin-eu/omopgenerics/issues/851)
- Add recursive = FALSE option to import Concepts functions by
  [@catalamarti](https://github.com/catalamarti) in
  [\#854](https://github.com/darwin-eu/omopgenerics/issues/854)
- Create empty argument for assert and validate functions by
  [@catalamarti](https://github.com/catalamarti) in
  [\#849](https://github.com/darwin-eu/omopgenerics/issues/849)
- Attributes of cohort_table are not collected if not needed by
  [@catalamarti](https://github.com/catalamarti) in
  [\#857](https://github.com/darwin-eu/omopgenerics/issues/857)
- Create readOnly source by
  [@catalamarti](https://github.com/catalamarti) in
  [\#858](https://github.com/darwin-eu/omopgenerics/issues/858)
- Create compareOmopTableFields function by
  [@catalamarti](https://github.com/catalamarti) in
  [\#859](https://github.com/darwin-eu/omopgenerics/issues/859)
- Register result type by [@catalamarti](https://github.com/catalamarti)
  in [\#781](https://github.com/darwin-eu/omopgenerics/issues/781)
- Allow to validate codelists with the cdm by
  [@catalamarti](https://github.com/catalamarti) in
  [\#843](https://github.com/darwin-eu/omopgenerics/issues/843)
- Allow tidy expressions and negate expressions to work for
  dropSourecTable, readSourceTable, getCohortId functions by
  [@catalamarti](https://github.com/catalamarti) in
  [\#850](https://github.com/darwin-eu/omopgenerics/issues/850)
- Fix issues with NA in summarised_result by
  [@catalamarti](https://github.com/catalamarti) in
  [\#860](https://github.com/darwin-eu/omopgenerics/issues/860)
- Consistent documentation of arguments by
  [@catalamarti](https://github.com/catalamarti) in
  [\#855](https://github.com/darwin-eu/omopgenerics/issues/855)
- spell check by [@catalamarti](https://github.com/catalamarti) in
  [\#862](https://github.com/darwin-eu/omopgenerics/issues/862)
- add code_search by [@catalamarti](https://github.com/catalamarti) in
  [\#864](https://github.com/darwin-eu/omopgenerics/issues/864)

## omopgenerics 1.3.7

CRAN release: 2026-03-07

- Correct typo in import concept set expression in tibble format by
  [@catalamarti](https://github.com/catalamarti) in
  [\#808](https://github.com/darwin-eu/omopgenerics/issues/808)
- Correctly handle different cdm versions by
  [@catalamarti](https://github.com/catalamarti) in
  [\#811](https://github.com/darwin-eu/omopgenerics/issues/811),
  [\#812](https://github.com/darwin-eu/omopgenerics/issues/812)

## omopgenerics 1.3.6

CRAN release: 2026-01-28

- Allow codelist and concept set import in tibble format by
  [@catalamarti](https://github.com/catalamarti) in
  [\#806](https://github.com/darwin-eu/omopgenerics/issues/806)

## omopgenerics 1.3.5

CRAN release: 2025-12-10

- Eliminate repeated elements from codelists by
  [@catalamarti](https://github.com/catalamarti) in
  [\#800](https://github.com/darwin-eu/omopgenerics/issues/800)
- Add methods for empty concept sets by
  [@catalamarti](https://github.com/catalamarti) in
  [\#802](https://github.com/darwin-eu/omopgenerics/issues/802)
- Add log query to collect by
  [@catalamarti](https://github.com/catalamarti) in
  [\#804](https://github.com/darwin-eu/omopgenerics/issues/804)

## omopgenerics 1.3.4

CRAN release: 2025-12-01

- Handle edge case in concept set expression import by
  [@catalamarti](https://github.com/catalamarti) in
  [\#793](https://github.com/darwin-eu/omopgenerics/issues/793)
- Add elapsed time calculation to log summary by
  [@catalamarti](https://github.com/catalamarti) in
  [\#795](https://github.com/darwin-eu/omopgenerics/issues/795)
- Remove specimen_source_concept_id from fieldTablesColumns by
  [@catalamarti](https://github.com/catalamarti) in
  [\#797](https://github.com/darwin-eu/omopgenerics/issues/797)
- Add methods for concept classes by
  [@catalamarti](https://github.com/catalamarti) in
  [\#796](https://github.com/darwin-eu/omopgenerics/issues/796)

## omopgenerics 1.3.3

CRAN release: 2025-11-11

- Add `unique` argument to
  [`assertLogical()`](https://darwin-eu.github.io/omopgenerics/reference/assertLogical.md)
  by [@catalamarti](https://github.com/catalamarti) in
  [\#782](https://github.com/darwin-eu/omopgenerics/issues/782)
- Fix non UTF-8 issues (any collected character non UTF-8 is eliminated)
  by [@catalamarti](https://github.com/catalamarti) in
  [\#778](https://github.com/darwin-eu/omopgenerics/issues/778)
- concept set to also import codelists by
  [@catalamarti](https://github.com/catalamarti) in
  [\#787](https://github.com/darwin-eu/omopgenerics/issues/787)
- logging explain is now TRUE/FALSE option to add in the same log file
  by [@catalamarti](https://github.com/catalamarti) in
  [\#785](https://github.com/darwin-eu/omopgenerics/issues/785)

## omopgenerics 1.3.2

CRAN release: 2025-10-13

- Fix typo in compute timing by
  [@edward-burn](https://github.com/edward-burn) in
  [\#763](https://github.com/darwin-eu/omopgenerics/issues/763)
- Add stable badge by [@catalamarti](https://github.com/catalamarti) in
  [\#769](https://github.com/darwin-eu/omopgenerics/issues/769)
- Allow extraction of all codelists of a cohort with
  [`cohortCodelist()`](https://darwin-eu.github.io/omopgenerics/reference/cohortCodelist.md)
  by [@catalamarti](https://github.com/catalamarti) in
  [\#770](https://github.com/darwin-eu/omopgenerics/issues/770)
- Export SQL and explain SQL can be added to the result object by
  [@catalamarti](https://github.com/catalamarti) in
  [\#765](https://github.com/darwin-eu/omopgenerics/issues/765)
- Create
  [`as_tibble()`](https://tibble.tidyverse.org/reference/as_tibble.html)
  method for `concept_set_expression` by
  [@catalamarti](https://github.com/catalamarti) in
  [\#774](https://github.com/darwin-eu/omopgenerics/issues/774)
- [`newConceptSetExpression()`](https://darwin-eu.github.io/omopgenerics/reference/newConceptSetExpression.md)
  accepts `codelists` as inputs by
  [@catalamarti](https://github.com/catalamarti) in
  [\#773](https://github.com/darwin-eu/omopgenerics/issues/773)
- [`exportConceptSetExpression()`](https://darwin-eu.github.io/omopgenerics/reference/exportConceptSetExpression.md)
  exports `codelists` as `concept_set_expression` by
  [@catalamarti](https://github.com/catalamarti) in
  [\#773](https://github.com/darwin-eu/omopgenerics/issues/773)

## omopgenerics 1.3.1

CRAN release: 2025-09-18

- The time a query takes to compute is included in the log file by
  [@edward-burn](https://github.com/edward-burn) in
  [\#737](https://github.com/darwin-eu/omopgenerics/issues/737)
- Create emptyConceptSetExpression function by
  [@edward-burn](https://github.com/edward-burn)
  [\#735](https://github.com/darwin-eu/omopgenerics/issues/735)
- Empty codelist has class codelist by
  [@edward-burn](https://github.com/edward-burn) in
  [\#734](https://github.com/darwin-eu/omopgenerics/issues/734)
- Correct typo for condition_era_id by
  [@catalamarti](https://github.com/catalamarti) in
  [\#727](https://github.com/darwin-eu/omopgenerics/issues/727)
- Add … argument to insertTable by
  [@catalamarti](https://github.com/catalamarti) in
  [\#725](https://github.com/darwin-eu/omopgenerics/issues/725)
- observation_period and person are no longer required in the cdm object
  [@catalamarti](https://github.com/catalamarti)
  [\#746](https://github.com/darwin-eu/omopgenerics/issues/746)
- Create function
  [`omopDataFolder()`](https://darwin-eu.github.io/omopgenerics/reference/omopDataFolder.md)
  for the management of OMOP related data
  [@catalamarti](https://github.com/catalamarti)
  [\#747](https://github.com/darwin-eu/omopgenerics/issues/747)
- Remove `tictoc` from suggests and use base R by
  [@catalamarti](https://github.com/catalamarti)
  [\#748](https://github.com/darwin-eu/omopgenerics/issues/748)
- Support end and start date for table payer_plan_period by
  [@catalamarti](https://github.com/catalamarti)
  [\#749](https://github.com/darwin-eu/omopgenerics/issues/749)
- validate cohortId in recordCohortAttrition by
  [@catalamarti](https://github.com/catalamarti)
  [\#750](https://github.com/darwin-eu/omopgenerics/issues/750)
- Add separate vignette for suppression by
  [@catalamarti](https://github.com/catalamarti)
  [\#751](https://github.com/darwin-eu/omopgenerics/issues/751)
- Depend on dbplyr 2.5.1 to be able to use the new translations of clock
  by [@catalamarti](https://github.com/catalamarti)
  [\#754](https://github.com/darwin-eu/omopgenerics/issues/754)
- Add methods to support local datasets by
  [@catalamarti](https://github.com/catalamarti) in
  [\#757](https://github.com/darwin-eu/omopgenerics/issues/757)
- Cast columns for local cdms by
  [@catalamarti](https://github.com/catalamarti)
  [\#758](https://github.com/darwin-eu/omopgenerics/issues/758)

## omopgenerics 1.3.0

CRAN release: 2025-07-15

- Write method for summary.cdm_source by
  [@catalamarti](https://github.com/catalamarti) in
  [\#719](https://github.com/darwin-eu/omopgenerics/issues/719)
  [\#720](https://github.com/darwin-eu/omopgenerics/issues/720)
- Add query id in logging files by
  [@catalamarti](https://github.com/catalamarti) in
  [\#716](https://github.com/darwin-eu/omopgenerics/issues/716)
- Expanding omopgenerics vignette by
  [@catalamarti](https://github.com/catalamarti) in
  [\#721](https://github.com/darwin-eu/omopgenerics/issues/721)
- Indexes experimental functions by
  [@catalamarti](https://github.com/catalamarti) in
  [\#722](https://github.com/darwin-eu/omopgenerics/issues/722)
  [\#723](https://github.com/darwin-eu/omopgenerics/issues/723)
  [\#724](https://github.com/darwin-eu/omopgenerics/issues/724)

## omopgenerics 1.2.0

CRAN release: 2025-05-19

- Remove NA in estimates in transformToSummarisedResult by
  [@catalamarti](https://github.com/catalamarti) in
  [\#702](https://github.com/darwin-eu/omopgenerics/issues/702)
- Create logging functions by
  [@catalamarti](https://github.com/catalamarti) in
  [\#700](https://github.com/darwin-eu/omopgenerics/issues/700)
- Allow strata to be a character by
  [@catalamarti](https://github.com/catalamarti) in
  [\#703](https://github.com/darwin-eu/omopgenerics/issues/703)
- Remove settings that are NA after filterSettings by
  [@catalamarti](https://github.com/catalamarti) in
  [\#704](https://github.com/darwin-eu/omopgenerics/issues/704)
- `validateWindowArgument` force snake_case names by
  [@catalamarti](https://github.com/catalamarti) in
  [\#711](https://github.com/darwin-eu/omopgenerics/issues/711)
- Keep cohort_table class after collect by
  [@catalamarti](https://github.com/catalamarti) in
  [\#710](https://github.com/darwin-eu/omopgenerics/issues/710)
- [`dplyr::as_tibble`](https://tibble.tidyverse.org/reference/as_tibble.html)
  for codelist by [@catalamarti](https://github.com/catalamarti) in
  [\#712](https://github.com/darwin-eu/omopgenerics/issues/712)
- `type` -\> `codelist_type` by
  [@catalamarti](https://github.com/catalamarti) in
  [\#709](https://github.com/darwin-eu/omopgenerics/issues/709)

## omopgenerics 1.1.1

CRAN release: 2025-03-16

- more general validation for cohorts by
  [@edward-burn](https://github.com/edward-burn) in
  [\#692](https://github.com/darwin-eu/omopgenerics/issues/692)
- change `grepl` to
  [`stringr::str_detect`](https://stringr.tidyverse.org/reference/str_detect.html)
  by [@catalamarti](https://github.com/catalamarti) in
  [\#689](https://github.com/darwin-eu/omopgenerics/issues/689)
- allow
  [`readr::guess_encoding`](https://readr.tidyverse.org/reference/encoding.html)
  to fail and default configuration by
  [@catalamarti](https://github.com/catalamarti) in
  [\#685](https://github.com/darwin-eu/omopgenerics/issues/685)
- keep codelist class when subsetting by
  [@catalamarti](https://github.com/catalamarti) in
  [\#693](https://github.com/darwin-eu/omopgenerics/issues/693)
- export summarised_results always as utf8 by
  [@catalamarti](https://github.com/catalamarti) in
  [\#690](https://github.com/darwin-eu/omopgenerics/issues/690)
- add option checkPermanentTable to `validateCohortArgument` by
  [@catalamarti](https://github.com/catalamarti) in
  [\#694](https://github.com/darwin-eu/omopgenerics/issues/694)

## omopgenerics 1.1.0

CRAN release: 2025-02-25

- more general cdm validation checks by
  [@edward-burn](https://github.com/edward-burn) in
  [\#674](https://github.com/darwin-eu/omopgenerics/issues/674)
- typo in validateConceptSet by
  [@catalamarti](https://github.com/catalamarti) in
  [\#673](https://github.com/darwin-eu/omopgenerics/issues/673)
- fix call argument by [@catalamarti](https://github.com/catalamarti) in
  [\#677](https://github.com/darwin-eu/omopgenerics/issues/677)
- fix tempdir(“…”) by [@catalamarti](https://github.com/catalamarti) in
  [\#679](https://github.com/darwin-eu/omopgenerics/issues/679)
- new function transformToSummarisedResult by
  [@catalamarti](https://github.com/catalamarti) in
  [\#676](https://github.com/darwin-eu/omopgenerics/issues/676)

## omopgenerics 1.0.0

CRAN release: 2025-02-14

- Stable release of the package.
- Added a `NEWS.md` file to track changes to the package.

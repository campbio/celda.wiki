## Rstudio Configuration
Below is a list of Rstudio (Version 1.1.463) settings and tricks that help with writing R codes consistent with the celda coding style guide.

Under `tools` -> `Global Options` -> `General`:
* Basic
  - [ ] Restore .RData into workspace at startup **(Unchecked)** **[IMPORTANT!]**
  - Save workspace to .RData on exit: `Never`

Under `tools` -> `Global Options` -> `Code`:
* Editing
  - [x] Insert spaces for tab (Checked)
    - Tab width 4
  - [x] Auto-indent code after paste (Checked)
  - [ ] Vertically align arguments in auto-indent (Unchecked)
* Display
  - [x] Show line numbers (Checked)
  - [x] Show Margin (Checked)
    - Margin column 80
  - [x] Show whitespace characters (Checked)
* Saving
  - [x] Strip trailing horizontal whitespaces when saving (Checked)

There is a built-in R code auto-format function available in Rstudio. It's `Code` -> `Reformat Code`. It fixes some but not all of the coding style issues.

There is an R package called [styler](http://styler.r-lib.org/) ([GitHub repo](https://github.com/r-lib/styler)) that does a similar job with more power.

### [styler](http://styler.r-lib.org/) example:

![styler_example](https://raw.githubusercontent.com/lorenzwalthert/some_raw_data/master/styler_0.1.gif)


## Robust and Efficient Code
See http://bioconductor.org/developers/how-to/efficient-code/

* Use `TRUE` or `FALSE`. Do not use `T` or `F`. 
* Use `vapply()`. Do not `sapply()`.
* Use `seq(5)`, `seq_len(5)`, and `seq_along()`. Do not use `1:5`.
 
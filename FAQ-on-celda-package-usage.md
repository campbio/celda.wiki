### How do I install **celda** on my computer?
To install the latest stable release of **celda** from **[Bioconductor](http://bioconductor.org/packages/celda)**, open **[R](https://www.r-project.org/)** or **[Rstudio](https://www.rstudio.com/)** and run the following command:
```
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("celda")
```
To install the most up-to-date version of **celda** (might be unstable) from [github](https://github.com/campbio/celda), open **[R](https://www.r-project.org/)** or **[Rstudio](https://www.rstudio.com/)** and run the following command:
```
if (!requireNamespace("devtools", quietly = TRUE)) {
    install_github("campbio/celda")
}
```
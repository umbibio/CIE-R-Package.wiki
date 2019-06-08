##Table of Contents
[Introduction](#introduction)

[Where to Get rcytoscapejs](where-to-get-rcytoscapejs)

[Legend](#legend)

[Additional Information](#additional-information)

### Introduction
Graphing is supported by the package so long as you install and load the library yourself.  Hopefully in the future the library will be readily accessible and bundled with the package.  Until then, this guide details information you may need to know about these features.

### Where to Get rcytoscapejs
rcytoscapejs can be downloaded as a .zip or a .tar.gz from their [releases page](https://github.com/cytoscape/cyjShiny/releases/tag/v0.0.7).
You can then do a local install with 
```R
install.packages("path/to/rcystoscapejs/", repos=NULL, type="source")
```
or
```R
devtools::install("path/to/rcytoscapejs/")
```
Before using graphing functionality, load the library with
```R
library(rcytoscapejs)
```

### Legend
Legends are not a feature allowed by the graphing packages we use.  The legend below indicates the meanings of colors.
<table class="image">
<caption align="bottom">Legend of default colors used</caption>
<tr><td><img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/legend.jpg'></td></tr>
</table>

### Additional Information
For more information on the graphing features use the following command in an R session where the package CIE is loaded
```R
?createCytoGraph
```

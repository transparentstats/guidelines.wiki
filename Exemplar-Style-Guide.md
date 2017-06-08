*I've incoporated this content in the overall [[Style Guide]] ---Matt*


We will adopt [tidyverse style guide](http://style.tidyverse.org/) with the following additions:


Concrete examples for this style guide is in the "Effect size" guide. Each of the following section may contain pointer to particular location in that guide.


## Default packages and header
For readability, we prefer to use packages in `tidyverse` over standard R or other packages when possible. Use `dplyr` for data manipulation and `ggplot2` for visualization.

At the beginning of the exemplar, add the following code chunk.

```{r}
library(tidyverse) # for data wrangling and plotting
library(broom) # for extracting model results in table format
o_ <- function(x, k = 2) format(round(x, k), nsmall = k)  # for decimal point formatting
```

Even if the header is actually executed prior to the beginning of the exemplar (e.g., in the FAQ), repeat this code chunk here. This will keep everything in the same locus of attention.


## Using functions from non-default packages
We expect random access to parts of the exemplar. For example, a user (of the guideline) already know that she should calculate Cohen's *d*. She just couldn't recall which function from which package to use. 

We wish to keep everything she need in one locus of attention: one code chunk. Such chunk should have a structure like this:

* The `library()` command loading the package necessary for the function.
* An in-line comment for the `library()` referring to the command used from that package.
* The use of that command.

If possible, add a separate code chunk below to show the manual calculation of the main result after the example reporting text.

*Example:* (Notice `library(effsize)`.)

## Code chunk output
Each code chunk should end with a line with one variable name. That variable is the main output of the chunk. Such variable may be a number, a plot (as `ggplot` object), a table (as `tibble` object), or a structure with special print function (e.g., the output from `cohen.d()` below). 

For model output (e.g., from `lm()`), use `tidy()` function from `broom` package to extract important parameters in table format.

*Example:* (Notice `cohen_d`.)

## Reporting text
For numerical output, write an example reporting text. Use R code chunk in the text to refer to actual values in the code. Use the `o_()` function (defined in the header above)



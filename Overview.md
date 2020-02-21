The **rsformat** package provides an alternative to `html_document`, called `rstrap_document`. You can simply replace `output: html_document` in an Rmd's YAML header with `output: rsformat::rstrap_document`. This new document format uses a pared down and lightly customized build of Bootstrap 4, which I've called "rstrap", and has some minor font and spacing differences, but should be functionally equivalent otherwise.

Note that I said rstrap is based on Bootstrap 4--not Bootstrap 3. The current version of rmarkdown (on both CRAN and GitHub master) doesn't work with Bootstrap 4; it has implicit dependencies on Bootstrap 3. Thus, to use rstrap_document, we need changes to rmarkdown that are currently sitting on a branch; this branch won't be merged for at least a few weeks, possibly a couple of months, due to upstream dependencies that we want to get on CRAN first (sass, htmltools, jquerylib, bootstraplib).

To be crystal clear, what I have _not_ done is modified the copy of Bootstrap in the rmarkdown package itself. If you prefer, you can go that route; instead of having people use `rsformat::rstrap_document`, you could just replace rmarkdown's bootstrap.css with rstrap.css, and bootstrap.js with rstrap.js. Then they could keep using `html_document` as usual.

## Licensing

Bootstrap 4 uses the MIT license, as does the rsformat package.

## Installing rsformat

Because rsformat currently requires the custom branch of rmarkdown, I highly recommend doing your testing in an isolated renv environment, for now. (If you aren't familiar with renv, it's analogous to Python's virtualenv or Ruby's bundler.)

In a new RStudio project:

```
# Install renv from CRAN
install.packages("renv")

# Create an isolated environment for this project
renv::init()

# Install rsformat package; this will also install
# dependencies, i.e. our special rmarkdown branch
renv::install("rstudio/rsformat")
```

## Using rsformat

In an .Rmd's yaml header, replace `output_format: html_document` with `output_format: rsformat::rstrap_document`. That's it.

## Implementation details

`rstrap_document` uses a slimmed-down and feature-reduced version of Bootstrap 4. Among the differences are:

* Reduced number of theme colors (success, danger, info, and warning have been removed)
* Responsive breakpoints reduced from 5 to 4
* Default fonts changed to Roboto (proportional) and Source Code Pro (monospace); these are loaded directly from https://fonts.googleapis.com. If that's not OK, let me know and I can either bundle them with the format, or remove the font customizations.
* Removal of CSS for many components: custom-forms, card, breadcrumb, pagination, badge, jumbotron, alert, progress, media, close, toasts, modal, popover, carousel, and spinners. I've retained all the features that R Markdown's standard `html_document` format (and thus the `rstrap_document` format) supports, including tabs, navbars, dropdowns, buttons.
* Removal of all unneeded Bootstrap JS; what remains is necessary for supporting tabsets and navigation. (jQuery and Popper.js are still required.)

The R code for `rstrap_document` is close to a straight passthrough to `html_document`, just adding jQuery 3 and rstrap. This should minimize fragility as rmarkdown evolves, for as long as it supports Bootstrap 4.

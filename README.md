# TRIALS UNPACKED

Companion exercises for **Adaptive Trial Designs: A Practical Introduction Using R**, presented by Ding Ma at the UQ Clinical Trials Centre webinar on 2 December 2026.

The exercises are self-paced. Each notebook introduces a decision, runs the design code and explains how to read the output. All examples use disease progression by day 30 as a hypothetical binary endpoint and require no participant data.

## Examples

| Notebook | What you can explore |
| --- | --- |
| [Fixed and group sequential designs](examples/01-two-arm-rpact.qmd) | Compare one final analysis with an efficacy-only interim look using `rpact`. |
| [Frequentist multi-arm multi-stage design](examples/02-frequentist-mams.qmd) | Use `MAMS` to set boundaries, then work through an interim arm-dropping decision with shared control. |
| [Bayesian multi-arm multi-stage design](examples/03-bayesian-mams.qmd) | Use `BATSS` to simulate posterior stopping rules and see how often an arm is dropped or declared effective. |

## Run the examples

On GitHub, click **Code**, then **Download ZIP**. Unzip the archive to get the RStudio project and all three notebooks.

Install [R](https://cran.r-project.org/) and [Quarto](https://quarto.org/docs/get-started/). Run this in the R Console to install the packages for the first two notebooks.

```r
install.packages(c("rmarkdown", "rpact", "MAMS"))
```

For the Bayesian notebook, follow the [INLA installation instructions](https://www.r-inla.org/download-install) for your R version, then run `install.packages("BATSS")`. The first two notebooks can be run before installing INLA and BATSS.

### Render in RStudio (recommended)

1. Open `20261202_trials_unpacked_webinar.Rproj` in RStudio.
2. Open the notebook you want from the `examples/` folder.
3. Click **Render** at the top of the editor to run the notebook and preview the HTML.

The HTML file is saved under `outputs/examples/`. The Bayesian notebook runs simulations during rendering, so allow a few minutes even with the default settings. Increasing the number of replicates will take longer.

### Render from the R Console (optional)

With the project open in RStudio, use the **Console** pane. Install the `quarto` R package once, then run the line for the notebook you want to render.

```r
install.packages("quarto")

quarto::quarto_render("examples/01-two-arm-rpact.qmd")
quarto::quarto_render("examples/02-frequentist-mams.qmd")
quarto::quarto_render("examples/03-bayesian-mams.qmd")
```

With all dependencies installed, you can run `quarto::quarto_render(".")` in the R Console to render all three.

To work through an analysis interactively, open its `.qmd` file in RStudio or Positron and run the R chunks from top to bottom.

The examples were developed with R 4.5.2, `rpact` 4.4.0 and `MAMS` 3.0.3. The full Bayesian starter run used `BATSS` 2.0.3 and `INLA` 25.10.19. The Bayesian notebook was also checked with CRAN `BATSS` 1.2.1 and the same version of `INLA` using two trials per scenario.

The sample sizes, boundaries and simulation settings are for teaching.

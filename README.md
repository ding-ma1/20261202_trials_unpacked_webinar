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

Install [R](https://cran.r-project.org/) and [Quarto](https://quarto.org/docs/get-started/). In R, install the packages for the first two notebooks:

```r
install.packages(c("rmarkdown", "rpact", "MAMS"))
```

For the Bayesian notebook, follow the [INLA installation instructions](https://www.r-inla.org/download-install) for your R version, then run `install.packages("BATSS")`. The first two notebooks can be run before installing INLA and BATSS.

Open a `.qmd` file in RStudio or Positron and run the R chunks from top to bottom. To render a standalone HTML copy, run one of these commands from the repository root:

```sh
quarto render examples/01-two-arm-rpact.qmd
quarto render examples/02-frequentist-mams.qmd
quarto render examples/03-bayesian-mams.qmd
```

With all dependencies installed, `quarto render` builds the full set. Open the generated HTML files under `outputs/examples/`. The Bayesian notebook starts with a small simulation so you can check that it runs before increasing the number of replicates.

The examples were developed with R 4.5.2, `rpact` 4.4.0, `MAMS` 3.0.3 and `BATSS` 2.0.3. The sample sizes, boundaries and simulation settings are teaching inputs and outputs.

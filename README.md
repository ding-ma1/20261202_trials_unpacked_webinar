# A Guide to Three Adaptive Trial Design Examples

Self-paced illustrations accompanying **Adaptive Trial Designs: A Practical Introduction Using R**, the TRIALS UNPACKED webinar on 2 December 2026.

Each notebook illustrates a trial design decision, shows the R code and explains how to read the results. All examples use disease progression by day 30 as a hypothetical binary endpoint and require no participant data.

## Examples

To read the examples without installing R or Quarto, download an HTML file below and open it in your web browser. The downloads include the code, results and figures. The [webinar release](https://github.com/ding-ma1/20261202_trials_unpacked_webinar/releases/tag/webinar-2026-12-02) collects all three files.

| Example | What it shows | Download |
| --- | --- | --- |
| Fixed and group sequential designs | Compares a fixed design with a group sequential design that allows early stopping for efficacy, using `rpact`. | [HTML](https://github.com/ding-ma1/20261202_trials_unpacked_webinar/releases/download/webinar-2026-12-02/01-two-arm-rpact.html) · [Quarto source](examples/01-two-arm-rpact.qmd) |
| Frequentist multi-arm multi-stage design | Shows how `MAMS` sets boundaries for an interim arm-dropping decision with a shared control. | [HTML](https://github.com/ding-ma1/20261202_trials_unpacked_webinar/releases/download/webinar-2026-12-02/02-frequentist-mams.html) · [Quarto source](examples/02-frequentist-mams.qmd) |
| Bayesian multi-arm multi-stage design | Uses `BATSS` to illustrate how often posterior stopping rules drop an arm or declare it effective. | [HTML](https://github.com/ding-ma1/20261202_trials_unpacked_webinar/releases/download/webinar-2026-12-02/03-bayesian-mams.html) · [Quarto source](examples/03-bayesian-mams.qmd) |

## Run the examples locally

On GitHub, click **Code**, then **Download ZIP**. Unzip the archive to get the RStudio project and all three notebooks.

Install [R](https://cran.r-project.org/) first, then install [RStudio Desktop](https://docs.posit.co/ide/user/download.html). Current versions of RStudio Desktop include Quarto, so you can open a `.qmd` notebook in RStudio and use the **Render** button in the editor.

Open RStudio and run this in the **Console**. It installs `rmarkdown` for rendering the notebooks and `rpact` and `MAMS` for the first two examples.

```r
install.packages(c("rmarkdown", "rpact", "MAMS"))
```

For the Bayesian notebook, we recommend installing the **stable release of INLA**. Depending on your R version, you may need a specific INLA release. See the [INLA installation instructions](https://www.r-inla.org/download/) for the stable release command and the table matching R versions to INLA releases. Once INLA is installed, run `install.packages("BATSS")` in the Console.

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

To follow the R code step by step, open the `.qmd` file in RStudio or Positron and run the chunks from top to bottom.

The examples were developed with R 4.5.2, `rpact` 4.4.0 and `MAMS` 3.0.3. The downloadable Bayesian example uses CRAN `BATSS` 1.2.1 and `INLA` 25.10.19, with 10 simulated trials per scenario. The same starter run was also checked with `BATSS` 2.0.3.

The sample sizes, boundaries and simulation settings are for illustration.

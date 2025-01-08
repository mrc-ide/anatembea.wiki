mamasante introduction
================
Joseph Hicks
2025-01-08

mamasante is a tool for applying Dust, Odin, and MCState to fit a
semi-stochastic mechanistic disease transmission model to continuously
collected prevalence data using particle Markov chain Monte Carlo
(pMCMC). Specifically, this package has been developed to fit a
semi-stochastic version of ‘malariasimulation’ to monthly malaria
prevalence among pregnant women at first antenatal care (ANC) visit.
This vignette walks through a simple example and describes various
options and settings that can be applied.

## Understanding

In the deterministic version of ‘malariasimulation,’ seasonal variation
in malaria transmission intensity is controlled by a Fourier series
whose coefficients have been previously estimated from historical
rainfall data. Different Fourier series equations have been estimated
for each administrative area (level 1) across 80 countries, but as these
are smoothed averages of rainfall, year-on-year differences in rainfall
and therefore malaria transmission intensity are not captured resulting
in non-realistic, rigidly cyclical model estimates. While this provides
a decent seasonal profile for fitting cross-sectional data collected
every few years (as occurs with Demographic Health Surveys and Malaria
Indicator Surveys), this method is not flexible enough for fitting the
model to monthly prevalence data, as collected at ANC1.

To provide more flexibility, we have replaced this seasonal mechanism
with a stochastic process, in which the emergence rate of adult
mosquitoes from pupae varies in a random-walk. Each month, the change in
mosquito emergence rate is determined by a normally distributed random
variable, *δ*, and a volatility constant, *σ*. To ensure *β* values
remains realistic, the upper limit of the random walk was restricted to
*β_max*. The pMCMC then filters likely trajectories of the emergence
rate by comparing observed prevalence with that estimated by the model,
given the emergence rate trend. The output provides a posterior
distribution of likely model trajectories. Because the relationship
between mosquito emergence rate and infection prevalence is defined by a
mechanistic model, we can extract trends in other relevant indicators,
such as the entomological inoculation rate (EIR) or clinical incidence,
which are difficult to observe directly.

## Input Data

In this simple example, we will fit our model to simulated monthly
prevalence data in children under 5 years old. Data for fitting should
be a data frame with at least three columns:

1.  `month`: Month (here formatted as ‘yearmon’, provided by the package
    ‘zoo’)
2.  `tested`:The number of individuals tested
3.  `positive`: Of those tested, the number of positive test results

Like so,

``` r
head(data_slim, 5)
#>      month positive tested
#> 1 2017.000      204   1000
#> 2 2017.083      224   1000
#> 3 2017.167      234   1000
#> 4 2017.250      256   1000
#> 5 2017.333      284   1000
```

## Running a pMCMC fitting

The `run_pmcmc` function is the central tool to fit our model to
observed data. It formats the provided data set, sets up required
functions and parameters, and finally runs the pMCMC. Broadly, the flow
of actions is as follows:

1.  Process provided data set, specifically formatting necessary time
    variables.
2.  Format and declare parameters. These include both constant or known
    parameter values needed for malariasimulation as well as pMCMC
    parameters that will be fit.
3.  Set particle filter and pMCMC settings.
4.  Run the pMCMC.
5.  Format output.

``` r
result <- mamasante::run_pmcmc(data_raw=data_slim,
                       n_particles=50,
                       target_prev = 0.4,
                       n_steps = 10)
#> ── R CMD INSTALL ───────────────────────────────────────────────────────────────
#>   ─  installing *source* package 'odin.model.stripped.seasonal9f89af4b' ...
#>      ** using staged installation
#>      ** libs
#>      using C compiler: 'gcc.exe (GCC) 13.2.0'
#>      gcc  -I"C:/PROGRA~1/R/R-44~1.1/include" -DNDEBUG     -I"C:/rtools44/x86_64-w64-mingw32.static.posix/include"     -O2 -Wall -gdwarf-2 -mfpmath=sse -msse2 -mstackrealign  -UNDEBUG -Wall -pedantic -g -O0 -c odin.c -o odin.o
#>      odin.c: In function 'odin_model_stripped_seasonal_initial_conditions':
#>      odin.c:2286:10: warning: unused variable 't' [-Wunused-variable]
#>     2286 |   double t = scalar_real(t_ptr, "t");
#>          |          ^
#>      gcc  -I"C:/PROGRA~1/R/R-44~1.1/include" -DNDEBUG     -I"C:/rtools44/x86_64-w64-mingw32.static.posix/include"     -O2 -Wall -gdwarf-2 -mfpmath=sse -msse2 -mstackrealign  -UNDEBUG -Wall -pedantic -g -O0 -c registration.c -o registration.o
#>      gcc -shared -static-libgcc -o odin.model.stripped.seasonal9f89af4b.dll tmp.def odin.o registration.o -LC:/rtools44/x86_64-w64-mingw32.static.posix/lib/x64 -LC:/rtools44/x86_64-w64-mingw32.static.posix/lib -LC:/PROGRA~1/R/R-44~1.1/bin/x64 -lR
#>      installing to C:/Users/jthicks/AppData/Local/Temp/Rtmpmi00Wr/devtools_install_634c1e812c39/00LOCK-file634c50154b93/00new/odin.model.stripped.seasonal9f89af4b/libs/x64
#>   ─  DONE (odin.model.stripped.seasonal9f89af4b)
#> ── R CMD INSTALL ───────────────────────────────────────────────────────────────
#>   ─  installing *source* package 'dusta76758ba' ...
#>      ** using staged installation
#>      ** libs
#>      using C++ compiler: 'G__~1.EXE (GCC) 13.2.0'
#>      g++ -std=gnu++17  -I"C:/PROGRA~1/R/R-44~1.1/include" -DNDEBUG  -I'C:/Users/jthicks/AppData/Local/R/win-library/4.4/cpp11/include'   -I"C:/rtools44/x86_64-w64-mingw32.static.posix/include"  -I"C:/Users/jthicks/AppData/Local/R/win-library/4.4/dust/include" -DHAVE_INLINE -fopenmp    -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign  -Wall -pedantic -c cpp11.cpp -o cpp11.o
#>      g++ -std=gnu++17  -I"C:/PROGRA~1/R/R-44~1.1/include" -DNDEBUG  -I'C:/Users/jthicks/AppData/Local/R/win-library/4.4/cpp11/include'   -I"C:/rtools44/x86_64-w64-mingw32.static.posix/include"  -I"C:/Users/jthicks/AppData/Local/R/win-library/4.4/dust/include" -DHAVE_INLINE -fopenmp    -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign  -Wall -pedantic -c dust.cpp -o dust.o
#>      g++ -std=gnu++17 -shared -s -static-libgcc -o dusta76758ba.dll tmp.def cpp11.o dust.o -fopenmp -LC:/rtools44/x86_64-w64-mingw32.static.posix/lib/x64 -LC:/rtools44/x86_64-w64-mingw32.static.posix/lib -LC:/PROGRA~1/R/R-44~1.1/bin/x64 -lR
#>      installing to C:/Users/jthicks/AppData/Local/Temp/Rtmpmi00Wr/devtools_install_634c7d4d5dd2/00LOCK-file634c630340a/00new/dusta76758ba/libs/x64
#>   ─  DONE (dusta76758ba)
#> 
#> Optimizing initial EIR based on target prevalence.
#> Initial EIR set to 29.3.
#> Running chain 1 / 1
#> Finished 10 steps in 42 secs
#> Time difference of 46.30365 secs
```

## Visualising output

We can then visualise how well the pMCMC fit to the prevalence data, as
well as unobserved transmission metrics like clinical incidence in the
entire population and the entomological inoculation rate (EIR).

    #> 
    #> Attaching package: 'dplyr'
    #> The following objects are masked from 'package:stats':
    #> 
    #>     filter, lag
    #> The following objects are masked from 'package:base':
    #> 
    #>     intersect, setdiff, setequal, union
    #> Warning: package 'cowplot' was built under R version 4.4.2
    #> 
    #> Attaching package: 'cowplot'
    #> The following object is masked from 'package:patchwork':
    #> 
    #>     align_plots

``` r
result$output
```

![](./mamasante.wiki/images/unnamed-chunk-2-1.png)<!-- -->

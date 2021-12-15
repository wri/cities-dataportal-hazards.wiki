# Context
This resource provides climate hazard risk data relevant to city-level climate resilience planning. It is aprt of the Data Portal for Cities project, a partnership between [WRI](https://wri.org) and the [Global Covenant of Mayors](https://globalcovenantofmayors.org).

The following document describes the methods behind the calculation of the climate-hazard indicators, hazard-category assessments, and probabilities of indicator magnitudes.

# Probabilistic approach
The NEX-GDDP dataset provides simulated temperature and precipitation according to an ensemble of 21 different global climate models. Simulation ensembles allow us to estimate not only simulated indicator magnitudes, but also the probability distributions of those magnitudes.

Suppose that for any particular climate indicator, for any given geographical location, there is a probability distribution &theta; that maps all possible magnitudes of the indicator to a probability that the location has or exceeds that magnitude. For any _&theta;_, there is a likelihood P(_D_|_&theta;_) of observed indicators _D_ (for "data"). We wish to find the particular _&theta;_ for which this likelihood is maximized:
<img src="https://latex.codecogs.com/svg.latex?\large\hat{\theta}=argmax_{\theta} P(D|\theta)" title="\hat{\theta}=argmax_{\theta} P(D|\theta)" />

(Add equation, context for equation, and overview of where parameters come from.)

# Climate-hazard indicators
|Hazard category|Indicator|Definition|Data sources|
|-----|------|------|------|
|drought|dryspells|number occurrences of dryspells ≥ 5 d where dryspell is day with precip=0|NEX-GDDP|
|drought|max-dryspell|duration of longest dryspell|NEX-GDDP|
|heat|mtt35|number of occurrences of tasmax ≥ 35C|NEX-GDDP|
|heat|maxtemp|annual max tasmax|NEX-GDDP|
|cold|mintemp|annual min tasmax|NEX-GDDP|
|precip|totalPR|annual cumulative precipitation|NEX-GDDP|
|precip|maxPR|max daily precipitation|NEX-GDDP|
|landslide|LS|num days spent in moderate or greater landslide risk|NEX-GDDP; [LHASA](https://svs.gsfc.nasa.gov/4631) landslide hazard map|
|flooding|coastFLOOD|inundation depth from coastal flooding|[Aqueduct Floods](https://www.wri.org/applications/aqueduct/floods/)|
|flooding|riverFLOOD|inundation depth from riverine flooding|[Aqueduct Floods](https://www.wri.org/applications/aqueduct/floods/)|

# Data workflow
![hazard MAPprob calculation workflow](https://github.com/wri/cities-dataportal/blob/main/workflow.png)
| |Script|Purpose|Inputs|Primary method|Outputs|
|-|------|-------|------|-------|--------|
|1|[01_nex_hazard-magnitudes.ipynb](https://github.com/wri/cities-dataportal/blob/main/01_nex_hazard-magnitudes.ipynb)|Calculate climate-hazard indicators|NEX-GDDP daily tasmax, tasmin, pr; 2010-2099; 21 models|application of indicator definitions|annual indicators; 2010-2099; 21 models|
|2|[02_era5_hazard-magnitudes.ipynb](https://github.com/wri/cities-dataportal/blob/main/02_era5_hazard-magnitudes.ipynb)|Calculate historical indicator magnitudes from ERA5 reanalysis data|ERA5 daily tasmax, tasmin, precip; 1980-2019; annual indicators averaged over 1980-2019|application of indicator definitions|historical annual indicator averages|
|3|[03_hazard-magnitudes_naive-probs.ipynb](https://github.com/wri/cities-dataportal/blob/main/03_hazard-magnitudes_naive-probs.ipynb)|Calculate historically naive indicator-magnitude probabilities|annual indicator magnitudes; 2010-2099; 21 models|averaging over year-windows and over models|indicator probabilities for 2030 and 2065|
|4|[04_histmags_hyperparams.ipynb](https://github.com/wri/cities-dataportal/blob/main/04_histmags_hyperparams.ipynb)|Calculate hyperparameters &alpha; and &beta; for use in MAP probability calculation|historical indicator magnitudes as output from 2|For each theoretically possible magnitude, consider a year in which the realized magnitude equals or exceeds the possible magnitude to be a _success_; otherwise a _failure_. Let &alpha; = _successes_ + 1 and &beta; = _failures_ + 1.| &alpha; and &beta; for every possible magnitude|
|5|[05_MAPprobs.ipynb](https://github.com/wri/cities-dataportal/blob/main/05_MAPprobs.ipynb)|Calculate maximum a-posteriori (MAP) probability of each indicator magnitude in each year|indicator magnitudes; naive probabilities as output from 2 as output from 3; hyperparameters &alpha; and &beta; as output from 4|MAP prob is calculated by <img src="https://latex.codecogs.com/svg.latex?\large\hat{\theta}=\frac{n_{H}+\alpha}{n_{H}+n_{T}+\alpha+\beta}" title="\hat{\theta}=\frac{n_{H}+\alpha}{n_{H}+n_{T}+\alpha+\beta}" /> where n_H and n_T are success and failure probabilities based on linear interpolation from the naive probabilities to the years in question |MAP probabilities of each indicator magnitude for each year|


# Datasets
|Dataset|Provider|URL|GEE URL|Data description|Temporal availability|Spatial resolution|Variables|Uses|
|-------|--------|---|-------|----------------|---------------------|------------------|---------|----|
|NEX-GDDP|NASA|https://www.nccs.nasa.gov/services/data-collections/land-based-products/nex-gddp|https://developers.google.com/earth-engine/datasets/catalog/NASA_NEX-GDDP|downscaled GCM CMIP5 ensembles|daily 1950-2099|0.25deg (~25km)|tasmax, tasmin, pr|temp and precip indicators|
|ERA5-daily|ECMWF|https://www.ecmwf.int/en/forecasts/datasets/reanalysis-datasets/era5|https://developers.google.com/earth-engine/datasets/catalog/ECMWF_ERA5_DAILY|reanalyzed satellite observations|daily 1950-present|0.25deg (~25km)|tasmax, tasmin, pr|historical temp and precip indicators for Bayesian calculation|
|Aqueduct Floods|WRI|https://www.wri.org/applications/aqueduct/floods/||modeled inundation depths|historical, 2030, 2050, 2080|30" × 30"|inundation depth|flooding indicators|
|LHASA landslide susceptibility map|NASA|https://gpm.nasa.gov/landslides/projects.html#LHASA||landslide risk based on topography and substrate material|static|30" × 30"|numerical risk score|landslide indicator|

**Today we will discuss:**

1. Traffic model(s) - comparison of GLMM, traffic SEM, full SEM (Eric)
2. Data/layers available - what we want vs what we have vs whats possible to get 
3. A start on the Shiny app!
* add predicted sites too?
* conservation versus restoration sites
* eventually want map...
4. Meeting with Phil next week (May 22, 11am)

**Ailene's notes from the meeting:**

Nat, Eric, Blake, Emily and Ailene present.
1. Traffic data remains elusive! We may resort to the full SEM, barring a major advance or change. We discussed options of using human population density directly instead, assuming that it should be correlated with traffic. A longer-term goal that may yield improved traffic estimates would be modelling traffic via a network model. Ailene will talk to Marina Alberti, John Marzluff and/or Carl Bergstrom about traffic data and network modelling. 

1b. Emily pointed out that the Puget Sound Regional Council's [Trip-Based Travel Model version 4k](https://www.psrc.org/trip-based-travel-model-4k) might be what we're looking for. The underlying structure (number of trips generated in different sectors and the endpoints and mode choice of those trips) and software implementation appear to be state-of-the-art. The main questions are whether it is spatially explicit (linked to a road network) and what the spatial frame is (Fig. 2 in the [doc](https://www.psrc.org/sites/default/files/4kmodeldocumentation4.0.3.pdf) suggests it doesn't cover all of Puget Sound). We could follow up with Craig Helmann @ PSRC. 
2. Nat updated us on the latest findings about chemical signatures of the toxins at play. He said the chemical signature lines up well spatially with mapping in Feist et al. Ongoing work on sampling water-quality features might give us a direct mechanistic predictor of PSM to include in future models. 
3. We will make a "wish list" slide for Nat- what data would we ideally have to do this work better: So far:
  * Detailed traffic data
  * Time series of coho population data to build integrated population model
    * Spawner escapement
    * Spawner age composition (jack/age-3)
    * Spawner hatchery/wild composition
    * Spawning habitat area or length (only required if multiple [sub]populations are modeled)
    * Harvest rates
    * (optional) Smolt abundance
    * (optional) Straying rates among subpopulations
    * Spatial scale? If whole population, IPM is relatively straightforward but need to scale up impacts. If subpopulation, need straying data which are likely unavailable.
4. Eric will keep plugging away at the LOO comparisons, as he's nearly done.
5. Ailene will add draft/mock up benefits plots to the shiny app to show Phil.
6. Blake will make maps, using prioritization scores from Ailene (will send by Tuesday at the latest!)
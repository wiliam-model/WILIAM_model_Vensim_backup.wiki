_(Previous version of this page (WILIAM v1.3 version) is [here](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/Climate-change-impacts-and-adaptation-v1.3).)_

1. [General description](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/Climate-change-impacts-and-adaptation#general-description)

2. [Further information](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/Climate-change-impacts-and-adaptation#further-information)

3. [References](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/Climate-change-impacts-and-adaptation#references)

# General description
The high level of interrelationships in WILIAM allows it to be a powerful tool for evaluating the impacts of climate change, both direct and indirect, as well as for assessing their causal chains. In contrast to methods commonly used in other IAMs, such as highly aggregated damage functions that directly affect macroeconomic variables like GDP (referred to as top-down approaches), WILIAM enables the implementation of climate change impacts in a bottom-up manner, i.e., impacts can affect different variables, differentiated by sector and region (Piontek et al., 2021). Ultimately, this approach allows for the observation of aggregate effects, such as GDP losses transmisted through diverse channels and causal chains.
Here, we succinctly summarize the current status of the climate change impacts integrated in WILIAM, along with ongoing developments and proposed additional features for the mid-term. This information is structured according to the WILIAM modules. For the moment no adaptation measures have been modelled. For details check each module description.

The climate module computes indicators of climate change:
* This module calculates the main climate outputs that are inputs of the climate change impact functions. Currently, the climate module calculates the global surface mean temperature (GSMT) increase (both global and regional) and the sea level rise (both global and regional).
* Efforts are underway to improve the modelling of the tipping points and other climate phenomena such as extreme weather events.

## Society Module
Currently, the society module does not include direct climate change impacts.

## Demography Module
Currently, the demography module includes a feature linking CO2 emissions with life expectancy; however, these impacts have not been validated and are deactivated by default.

Effects of heat stress and cold stress on mortality rates are modelled by using the damage functions developed by Bressler et al. (2021). Some modifications and assumptions are carried out to go from country level to WILIAM region leven when necessary. More information on this and on the validation of the functions is included in the Deliverables 4.3 and 4.5 of the NEVERMORE Project ([available here](https://www.nevermore-horizon.eu/public-deliverables)). Since these impacts can significantly alter baseline trends and the underlying impact data are inherently uncertain, they are deactivated by default but can be enabled via the corresponding switch.

## Economy Module

Currently, the economy module incorporates endogenous climate change impacts on capital stock and labor productivity. Since these impacts can significantly alter trends and the underlying impact data are inherently uncertain, they are deactivated by default but can be enabled via the corresponding switch:

* Climate change impacts on capital stock are contingent upon regional temperature increases and encompass the effects of heat-related extreme weather events (such as heatwaves, droughts, and wildfires) on the destruction and depreciation of critical infrastructure. Data is based on Forzieri et al. (2018). These impacts are disaggregated regionally and by sector, with varying uncertainty levels reflecting differences in the climate models used for calibration.

* Climate change impacts on labor productivity are linked to global temperature increases and encompass the decline in productivity resulting from heat stress and vector-borne diseases. Data for vector-bone diseases is based on Roson & Sartori (2015). These impacts are disaggregated regionally. Heat stress impacts are estimated using a methodology that constructs damage functions by integrating climatic data from  [ISIMIP](https://www.isimip.org/) with impact data derived from various exposure-response functions widely used in the literature, which are the so-called Hothaps and ISO exposure-response functions (Orlov et al. 2020; García-León et al. 2021), which also account for different metabolic workloads across economic sectors. The results are different damage functions that can be activated depending on the level of damage and uncertainty scenario we want to implement. This can be controlled through the scenario_parameters excel file.More information of the methodology followed to integrate these impacts is included in López-Muñoz et al., 2021 and in the Deliverables 4.3 and 4.5 of the NEVERMORE Project (available [here](https://www.nevermore-horizon.eu/public-deliverables)). A paper is also under development which will be cited here once it is published or under review. 


## Land Module
* The land module incorporates endogenous climate change impacts from sea level rise on agricultural land area.  
* It includes climate change impacts on crop yields based on the data of Waldhoff et. al., with two options: based on climate change scenarios or endogenous temperature. 



# Further information
In addition to the information provided, each module view can offer more detailed insights into outputs relevant for assessing variables indirectly influenced by climate change impacts. For instance, the society module may provide indicators of wellbeing and inequality, which can be affected by climate change impacts on the economic module.
Adaptation policies and measures have not been modelled so far, although it is also planned to integrate some of them in  the mid-term.

# References

* Bressler RD, Moore FC, Rennert K, Anthoff D (2021) Estimates of country level temperature-related mortality damage functions. Sci Rep 11:. https://doi.org/10.1038/s41598-021-99156-5

* Forzieri, G., Bianchi, A., Silva, F. B. e, Marin Herrera, M. A., Leblois, A., Lavalle, C., Aerts, J. C. J. H., & Feyen, L. (2018). Escalating impacts of climate extremes on critical infrastructures in Europe. Global Environmental Change, 48, 97–107. https://doi.org/10.1016/j.gloenvcha.2017.11.007

* García-León D, Casanueva A, Standardi G, et al (2021) Current and projected regional economic impacts of heatwaves in Europe. Nat Commun 12:5807. https://doi.org/10.1038/s41467-021-26050-z

* Kjellstrom T, Gabrysch S, Lemke B, Dear K (2009) The ‘Hothaps’ programme for assessing climate change impacts on occupational health and productivity: an invitation to carry out field studies. Global Health Action 2:2082. https://doi.org/10.3402/gha.v2i0.2082

* López-Muñoz, P., Capellán-Perez, Í., Carpintero, Ó., de Castro, C., Lobejón, L. F., Llases, L., Kratena, K., Sainz de Murieta, E., Arto, I., Morales, A., Markandya, A., Rueda, M., Cazcarro, I., Papagianni, S., & Hirtl. (2021). Endogenous climate change impacts and adaptation of the economic system. https://www.locomotion-h2020.eu/resources/main-project-reports/
* Piontek, F., Drouet, L., Emmerling, J., Kompas, T., Méjean, A., Otto, C., Rising, J., Soergel, B., Taconet, N., & Tavoni, M. (2021). Integrated perspective on translating biophysical to economic impacts of climate change. Nature Climate Change, 11(7), Article 7. https://doi.org/10.1038/s41558-021-01065-y

* Orlov A, Sillmann J, Aunan K, et al (2020) Economic costs of heat-induced reductions in worker productivity due to global warming. Global Environmental Change 63:102087. https://doi.org/10.1016/j.gloenvcha.2020.102087

* Roson, R., & Sartori, M. (2015). Estimation of Climate Change Damage Functions for 140 Regions in the GTAP9 Database.

* Waldhoff ST, Wing IS, Edmonds J, Leng G, Zhang X. Future climate impacts on global agricultural yields over the 21st century. Environ Res Lett 2020;15:114010. https://doi.org/10.1088/1748-9326/abadcb.

* NEVERMORE D4.3. D4.3 Report on the Design and Modelling of Damage Functions and Adaptation and Mitigation Policies. D4.3 NEVERMORE. Https://cordis.europa.eu/project/id/101056858/results, 2025. https://www.nevermore-horizon.eu/.

*NEVERMORE D4.5. D4.5 – Upgraded WILIAM IAM after climate damages integration. D4.5 NEVERMORE. Https://cordis.europa.eu/project/id/101056858/results, 2025. https://www.nevermore-horizon.eu/.
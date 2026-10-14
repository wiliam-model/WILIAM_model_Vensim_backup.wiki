1. [General description](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/Climate-change-impacts-and-adaptation-v1.3#general-description)



2. [Further information](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/Climate-change-impacts-and-adaptation-v1.3#further-information)

3. [References](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/Climate-change-impacts-and-adaptation-v1.3#references)

# General description
The high level of interrelationships in WILIAM allows it to be a powerful tool for evaluating the impacts of climate change, both direct and indirect, as well as for assessing their causal chains. In contrast to methods commonly used in other IAMs, such as highly aggregated damage functions that directly affect macroeconomic variables like GDP (referred to as top-down approaches), WILIAM enables the implementation of climate change impacts in a bottom-up manner, i.e., impacts can affect different variables, differentiated by sector and region (Piontek et al., 2021). Ultimately, this approach allows for the observation of aggregate effects, such as GDP losses transmisted through diverse channels and causal chains.
Here, we succinctly summarize the current status of the climate change impacts integrated in WILIAM, along with ongoing developments and proposed additional features for the mid-term. This information is structured according to the WILIAM modules. For the moment no adaptation measures have been modelled. For details check each module description.

The climate module computes indicators of climate change:
* This module calculates the main climate outputs that are inputs of the climate change impact functions. Currently, the climate module calculates the global surface mean temperature (GSMT) increase (both global and regional) and the sea level rise (both global and regional).
* Efforts are underway to improve the modelling of the tipping points and other climate phenomena such as extreme weather events.

## Society Module
* Currently, the society module does not include direct climate change impacts.

## Demography Module
* Currently, the demography module includes a feature linking CO2 emissions with life expectancy; however, these impacts have not been validated and are deactivated by default.
* Effects of temperature change on mortality rates are modelled but are only partially validated and are deactivated by default..

## Economy Module
* Currently, the economy module incorporates endogenous climate change impacts on capital stock and labor productivity. However, these impacts are deactivated by default pending validation of their interrelationships with economic dynamics.
* Climate change impacts on capital stock are contingent upon regional temperature increases and encompass the effects of heat-related extreme weather events (such as heatwaves, droughts, and wildfires) on the destruction and depreciation of critical infrastructure. Data is based on Forzieri et al. (2018). These impacts are disaggregated regionally and by sector, with varying uncertainty levels reflecting differences in the climate models used for calibration.
* Climate change impacts on labor productivity are linked to global temperature increases and encompass the decline in productivity resulting from heat stress and vector-borne diseases. Data is based on Roson & Sartori (2015). These impacts are disaggregated regionally and by sector. 
* Efforts are underway to enhance the full validation of these impacts.
* More information of the methodology followed to integrate these impacts is included in (López-Muñoz et al., 2021).


## Land Module
* The land module incorporates endogenous climate change impacts from sea level rise on agricultural land area.  
* It includes climate change impacts on crop yields, with two options: based on climate change scenarios or endogenous temperature. 



# Further information
In addition to the information provided, each module view can offer more detailed insights into outputs relevant for assessing variables indirectly influenced by climate change impacts. For instance, the society module may provide indicators of wellbeing and inequality, which can be affected by climate change impacts on the economic module.
Adaptation policies and measures have not been modelled so far, although it is also planned to integrate some of them in  the mid-term.

# References
* Forzieri, G., Bianchi, A., Silva, F. B. e, Marin Herrera, M. A., Leblois, A., Lavalle, C., Aerts, J. C. J. H., & Feyen, L. (2018). Escalating impacts of climate extremes on critical infrastructures in Europe. Global Environmental Change, 48, 97–107. https://doi.org/10.1016/j.gloenvcha.2017.11.007
* López-Muñoz, P., Capellán-Perez, Í., Carpintero, Ó., de Castro, C., Lobejón, L. F., Llases, L., Kratena, K., Sainz de Murieta, E., Arto, I., Morales, A., Markandya, A., Rueda, M., Cazcarro, I., Papagianni, S., & Hirtl. (2021). Endogenous climate change impacts and adaptation of the economic system. https://www.locomotion-h2020.eu/resources/main-project-reports/
* Piontek, F., Drouet, L., Emmerling, J., Kompas, T., Méjean, A., Otto, C., Rising, J., Soergel, B., Taconet, N., & Tavoni, M. (2021). Integrated perspective on translating biophysical to economic impacts of climate change. Nature Climate Change, 11(7), Article 7. https://doi.org/10.1038/s41558-021-01065-y
* Roson, R., & Sartori, M. (2015). Estimation of Climate Change Damage Functions for 140 Regions in the GTAP9 Database.
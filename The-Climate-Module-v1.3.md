1. [General description](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Climate-module#general-description)
2. [Methodological approach](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Climate-module#methodological-approach)
3. [Data sources](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Climate-module#data-sources)
4. [Implemented policies](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Climate-module#implemented-policies)
5. [Key outputs](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Climate-module#key-outputs)
6. [References](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Climate-module#references)

# General description
The Climate module is closely linked to the Land module, which is structured according to the submodules shown in the Land Use module. Below, in the zoom of the previously mentioned figure, it is possible to see the link of the Climate module with the rest of the modules and submodules of WILIAM, including also the Society, Economy and Energy modules.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/47f8bc95-e1f5-402a-8040-35653740129c)

Figure: Interactions of the climate module with the rest of the WILIAM model.

The interactions of the Climate module with the rest of the model (Figure 42) are the following:

* With Energy: The Climate module takes the emissions related to fossil fuel uses (transport, energy consumption, etc.) calculated in the Energy submodule.
* With Land: The Climate module takes the emissions related to agriculture, land use change, and forestry emissions. From the submodule “LULUCF and agriculture emissions submodule”. 
* Climate change impacts: it provides with the change in main climate variables, such as global and regional mean temperature changes. This allows to estimate climate change impacts in several modules through damage functions. In particular with the Economy, Water, Land and Society modules.  In this case, the direction in this case is “FROM” the Climate module to the rest of the modules affected. 

The Climate module in WILIAM can be subdivided in the following parts:

* Energy, agriculture and LULUCF emissions.  The emissions coming from energy, economy and land modules enter in the climate module as inputs. The different emissions calculated endogenously in WILIAM can be seen in Figure below.

  * CO2 emissions due to land use changes
  * CO2 emissions/uptake due to change in the type of management of cropland and in grassland. 
  * CO2 emissions/uptake derived from forestry practices.
  * CO2, N2O, and CH4 emissions from energy consumptions (including transport).
  * CH4 emissions related to agriculture activities (rice cultivation, livestock: manure management and enteric fermentation) 
  * N2O emissions related to agriculture activities (livestock: manure management, and synthetic fertilizers)

  The greenhouse (GHG) emissions not calculated endogenously are consistent with the RCP scenarios (Representative Concentration Pathways).

* Climate variables modelling. The main subparts including in this part of the Climate module are based in C-ROADS simple climate model, which is an emulator of complex climate models (Capellán-Pérez et al., 2020; Fiddaman et al., 2018), and which has been adapted and integrated into WILIAM structure and requirements. This includes:

  * GHG cycles. The cycle of each GHG is modelled separately, as well as the interactions between cycles. The cycles included in WILIAM are the carbon cycle, CH4 (methane), N2O (nitrous oxide), PFCs (perfluorocarbons), SF6 (sulphur hexafluoride), and HFCs (hydrofluorocarbons).
  * The modelling of climate variables. This includes the modelling of carbon (C) and other GHG gases concentration, to calculate the total radiative forcing of each gas. The main outputs of the climate module are the total radiative forcing, the mean global temperature change (relative to pre-industrial levels), the seal level rise and the ocean acidification.

* Climate change impacts modelling, which includes:

  * Regionalisation of climate variables at each climate zone, to model impacts considering the heterogeneity of climate in different areas of the Earth. 
  * Modelling of impacts on forests (on Net Primary Productivity), on water availability, on the land area occupied due to sea level rise, and in crop yields. This part links the Climate module with the “Land and Water” modules.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/eed35bf1-dc33-4c4e-a11c-67f56c4cc9bb)

Figure: Structure and main parts of the Climate module.

Finally, five tipping points are also assessed in the Climate Module, with increasing probabilities depending on the temperature increase in future climate. Specifically, the Atlantic Meridional Overturning Circulation (AMOC) weakening is a tipping point that can be activated and has impacts in regional temperature changes in the northern hemisphere, with low probability. The other modelled tipping points are the Melt of the Greenland Ice Sheet, the Disintegration of the West Antarctic Ice Sheet, the Dieback of the Amazon Rainforest and the Shift to a more persistent El Niño Southern Oscillation. On the other hand, the permafrost tipping points whose effects will feed directly into the carbon and methane cycles is by default deactivated due to its uncertainty. 

# Methodological approach
Although the emissions entering into the Climate module of WILIAM are at regional scale, it is necessary to mention that the climate module is at global scale. The GHG cycles, the radiative forcing, and the energy balance that allow to calculate the impact of the radiative forcing in the mean temperature change, need to be modelled at global level. In this sense, the main climate variables obtained are at global level. However, when dealing with the modelling of climate change impacts, it was detected the need for downscaling (or distribution among the regions) the global climate variables obtained, and specifically the temperature change, to represent better the different climates and therefore unequal distribution of the impacts of climate change among global regions.

The main equations used in the Climate module, and specifically, for obtaining key climate variables, are the following:  

**The main and general equation for introducing the emissions and modelling GHG cycles is the following:**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/e2415fee-8c60-46ef-82a4-ead0345d5c3b)

Where GHG_conc (Mtons) is the GHG concentration in the atmosphere (mass of the gas in the atmosphere), which depends on the natural and anthropogenic emissions (Mtons/Year), and the uptake of the gas  (GHGuptake,in Mtons/Year) which depends on the time constant for each GHG.

For the global carbon cycle, the main equations are the following two equations:

* The net primary productivity in the global biomass, which reflects the carbon uptake from the atmosphere by the biomass:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/9af10c51-c88f-4289-be0e-7f30b30c537c)

  Where NPP0 is the reference Net Primary Production, βb is the bio stimulation coefficient and Ca,0 is the reference C in atmosphere (preindustrial).

* The concentration of carbon in the atmosphere, considering the fluxes of carbon that interact with the atmosphere carbon pool, including the uptake by the biomass and the ocean: 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/b0001e54-ec0e-4134-bcdd-46a3814dc634)

  Where C_conc (GtC) is the concentration of carbon in the atmosphere, which dependes on 1) the emissions of carbon (total anthropogenic emissions, emissions due to CH4 oxidation, the flux of carbon from biomass to atmosphere, the flux from hummus to atmosphere, and the carbon emissions from permafrost), and 2) the carbon uptake by sinks (by the biomass and the ocean).

**The main equations for modelling specific output climate variables are the following:**

* Sea level rise depends on global mean temperature change (main output of the climate module):

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/b70573e4-fa0a-4340-a64d-2326abeea68b)

Where, Equilib.change(sea level) is the equilibrium change in sea level, and Sensitivity(SRL to T)  is the sensitivity of sea level rise rate to temperature change.

* Ocean acidification, which also depends on the global mean temperature change:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/f3dcabd7-a230-4d5e-950c-d692e715fc90)

Where, α, β, γ, δ are “pH constants” for the function that estimates pH based on CO2 concentration.

Finally, as explained before, the temperature change has been distributed among WILIAM political regions to better quantify climate change impacts:

* Regionalization of climate variables: In this submodule, we included the equation:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/955b49ac-869f-46f9-bc75-e9ed93727cc9)

Where used ΔTceg(°C) represents the Temperature change by region and climate, b represents the slope values shown in Table 13 of the Deliverable 6.3 (Pastor et al., 2021) and ΔTworld(°C) is the World temperature change.

Therefore, we also performed the following equation:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/095ba176-411f-4f36-ac73-e3c6476abede)

Where ΔTreg is the Temperature change by region, computed as the sum of the respective climatic zones percentage (Climate) versus the result of the previous equation. Climate percentages for each Locomotion Region are described in Table 2 of Deliverable 6.3 (Pastor et al., 2021). 

**Finally, the main equations for the modelling of biophysical climate change impacts are the following:**

The main equation for modelling the climate change impacts on forest are the following:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/9c928a7e-bf0c-4170-bf80-8a09a5b1ff36)

Where NPP(kg/ha·año) represents the Net Primary Productivity value of each type of forest. The coefficients a, b, c, a1, b1 are the adjusted values obtained by regression and calibration procedures for each region and type of forest. T is the regional temperature value in degrees Celsius for each region and ∆〖CO〗_2 is the global change in the concentration of carbon dioxide (in ppm). 

The main equation for modelling the climate change impacts on crop yields is the following:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/88aad478-c88f-4e5f-8599-cf9b6b6a46b8)

Where Crop_yield(kg/ha) represents the crop yield for different crop types affected by temperature change, while Crop_yield_reference is the reference crop yield. The coefficients a1, a2, b1, b2 are the adjusted values obtained by regression and calibration procedures. T is the change in temperature, and ∆CO2 is the global change in the concentration of carbon dioxide (ppm), which refers to the same reference year of the Crop_yield_reference.

The main equation for modelling the climate change impacts on land due to sea level rise based on (Roson & Sartori, 2016) is the following:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/cd38c454-dbe7-4cd1-8b20-549982bb03dc)

Where LRT_i is the percent of agricultural land lost for the sea level rise in each country “I” (ha), and LR_i is the effective percent of land change per meter of sea level rise (ha/m) 




 
# Data sources
Most relevant data of the Climate module is described in the following points. Specially the data collected are from 2005 and 2020 intervals:

* Main data for sources used for introducing the emissions and calibrating and validating of GHG cycles and climate variables are the following:
  * Exogenous GHG emissions. Data from RCPs, processed and   validated with EDGAR database (European Commission, n.d.). Sources: 1) RCP database and 2) European Commission, Joint Research Centre (JRC)/Netherlands Environmental Assessment Agency (PBL). Emission Database for Global Atmospheric Research (EDGAR)(European Commission, n.d.).
  * Initial and historical GHG concentration, for the start year of the simulation come from the historical data from “Forcings in GISS Climate Model” from NASA (National Aeronautics and Space Administration), Goddard Institute for Space Studies. Available in https://data.giss.nasa.gov/modelforce/ghgases/ 
  * Global mean CO2 concentration (records). For calibrating and validating CO2 concentration the data from the Global Monitoring Laboratory from NOAA has been used. (*1)   
  * [Global Annual Mean Surface Air Temperature Change](https://data.giss.nasa.gov/gistemp/graphs/).  For calibrating and validating global temperature change. Sources: 
    * GISS Surface Temperature Analysis (GISTEMP): Analysis Graphs and Plots. Available at: [https://data.giss.nasa.gov/gistemp/graphs/#](https://data.giss.nasa.gov/gistemp/graphs/) . 
    * HadCRUT4 near surface temperature data set. Met Office Hadley Centre observations datasets. Available at: https://www.metoffice.gov.uk/hadobs/hadcrut4/data/current/download.html.
* Main data sources for climate change impacts:
  * Data for calibrating the equations of climate change impacts on crops and on forests were obtained from simulations of the LPJmL model (Schaphoff et al., 2018). These simulation results of the LPJmL model are freely available at ISIMIP database in a geo-located gridded format.

*1 - Dr. Pieter Tans, NOAA/GML (gml.noaa.gov/ccgg/trends/) and Dr. Ralph Keeling, Scripps Institution of Oceanography (scrippsco2.ucsd.edu/).  Available at https://gml.noaa.gov/ccgg/trends/mlo.html 

# Implemented policies
The Climate module does not contain strictly policies, as it is mainly a module that calculates outputs based on the climate policies applied in the rest of modules (or sectors). However, it includes hypothesis or assumptions that has uncertainty (e.g., have a “likely” range of values) and therefore can be changed. However, the default values are based on literature, so for changing the default values expert knowledge should be applied.  The list of hypotheses is the following:

* Climate sensitivity.  This parameter takes values in a “likely range”. In particular, it reflects the increase of the global temperature with a doubling of atmospheric CO2 equivalent. The range is based in the last report of IPCC AR6 (Forster et al., 2021), and takes a default value of 3°C, within a likely range between 2°C  (high confidence) and 5°C (medium confidence). 
* Select RCP for setting the GHG emissions of those gases not being modelled endogenously. There are for options:  RCP 2.6, 2. RCP 4.5, 3. RCP, 6.0 4. or RCP 8.5. This allows to set a default RCP (Representative Concentration Pathway) which reflects the pathway of emissions of GHGs in the years to come of those GHG emissions that are not calculated within the scenario of WILIAM. This hypothesis allows to drive the evolution of those dimensions that have not been fully endogenized in WILIAM (e.g., some GHG emissions as for example some specific coming from industry). 
* Global Warming Potential (GWP) time frame. This refers to this parameter that allow comparisons of the global warming impacts of different gases relative to the CO2. As the gases are kept in the atmosphere absorbing energy during a specific time period (depending on the gas) it is necessary to consider a time frame for this comparison and calculation of the forcing of all the GHGs together. There are two options: 20 years or 100 years. By default, 100 year is selected because it is more used, although a shorter time could be also selected (e.g., CH4 has a much higher short-term warming effect that CO2). 

# Key outputs
The most relevant outputs of the Climate module are as follows:

* Total GHG emissions (sum and alignment of the emissions coming from the rest of modules)
* GHGs concentrations: “C in Atmosphere", “CH4 in Atmosphere”, “N2O in Atmosphere”, “PFC in Atmosphere”, “SF6 in Atmosphere”, and “HFCs in Atmosphere”. Units: Gt, or Mtons 
* Total Radiative Forcing.  Units: watt/(meter*meter)
* Mean global temperature change. Units: DegreesC.
* pH_ocean. Units: pH. 
* Global sea Level Rise. Units: mm.
* Temperature change by region and climate; and Temperature change by region, both in degrees Celsius (°C)

# References
* European Commission. (n.d.). EDGAR - The Emissions Database for Global Atmospheric Research. Retrieved July 28, 2023, from https://edgar.jrc.ec.europa.eu/emissions_data_and_maps
* Pastor, A., Capela Lourenço, T., Samsóm, R., Martín, E., Ferreras-Alonso, N., Ramos, I., Papagianni, S., Mediavilla, M., Miguel González, L. J., Parrado-Hernando, G., Reyes, L., & Oakes, R. (2021). LOCOMOTION Deliverable 6.3: Climate change impacts  and adaptation module. Delliverable 6.3 LOCOMOTION. https://www.researchgate.net/publication/353286611_Climate_change_impacts_and_adaptation_moduleRoson, R., & Sartori, M. (2016). Estimation of Climate Change Damage Functions for 140 Regions in the GTAP 9 Database. Journal of Global Economic Analysis, 1(2). https://doi.org/10.21642/jgea.010202af
* Schaphoff, S., Von Bloh, W., Rammig, A., Thonicke, K., Biemans, H., Forkel, M., Gerten, D., Heinke, J., Jägermeyr, J., Knauer, J., Langerwisch, F., Lucht, W., Müller, C., Rolinski, S., & Waha, K. (2018). LPJmL4 - A dynamic global vegetation model with managed land - Part 1: Model description. Geoscientific Model Development, 11(4), 1343–1375. https://doi.org/10.5194/gmd-11-1343-2018

Documentation of version 1.3 beta is found  [here](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-water-module-(v1.3))  (the Land module was called "Land and Water" module in previous versions)


**1.	General description**


The Land module is the part of WILIAM tghat manages the issues related to land uses, food demand, crop production, forest extraction and land and agriculture related emissions. A complete description of this module is found in Mediavilla et. al. 2025.
 
It is structured according to several submodules as shown in the Figure 1, which reflects, as well, the relationships of Land module with the rest of the WILIAM model. The Land module is working in 9 global regions (EU27, UK, CHINA, EASOC, INDIA, LATAM, RUSSIA, USMCA, and LROW).



![F1](https://github.com/user-attachments/assets/52b7052e-6e4c-4255-99d1-e32a4b82c47c)

**Figure 1:** Main features and relations of Land module with the rest of the WILIAM model.


The interactions between the Land module and the rest of WILIAM model are (see Figure 1):

•	With the Economy module: receive the Gross Domestic Product per capita (GDPpc) to calculate the demand for land products for food. It also receives the production of the sectors (output real) to calculate the demand for wood for industry.

•	With the Society and Demography modules: takes the value of the population to calculate the  demand of food and land for urbanization and provides the variable availability of food that is used to calculate nutritional indicators.

•	With the Energy module: takes the demand of bio energy (from crops and forestry products) and the land demanded for solar energy.  Land gives to the Energy module two feedback signals of availability of bioenergy and land for solar. 

•	With the Climate module: gives the emissions derived from land use changes, forest use, methane from livestock and fertilizers and gives the impacts of climate change on crop yields and sea level rise.



**2.	Features and policies**


The Land module incorporates a wide range of features which  are shown in Table 1.


![T1](https://github.com/user-attachments/assets/8f64cddf-a8f0-4023-8cfd-49ea1fb91f23)

**Table 1:** main features and policies of the Land module of WILIAM



**3.	Description of Submodules**


The Land module is structured into several submodules that are described in the following sections.


**3.1 Land Uses submodule**


The Land Uses submodule calculates the available land by region by allocating it among 12 uses categories. These categories are primarily based on FAO's land uses classification with additions from land cover FAO categories to ensure completeness. 
Figure 2 shows a diagram of the main variables calculated in this submodule. Land use changes are driven by the continuation of observed past trends and from the following factors:

* Urban expansion (driven by population growth)

* Solar energy (driven by the demand for solar electricity)

* Cropland loss due to sea level rise

* Reforestation and forest plantations (driven by policies) 

* New cropland (driven by the global shortage of crops)

The Land Uses submodule is fundamentally based on the maintenance of trends of land evolution coupled with policies of demand and land protection. The allocation between the demands of different uses occurs within a dynamic of “all against all” competition in which priorities may be established. 



![F2](https://github.com/user-attachments/assets/f45a2ee6-f92f-48a1-8e98-57504e76456e)

**Figure 2:** Land uses submodule: information flows. 



**3.2	Crops and Yields submodule**

The Crops and Yields submodule manages the agricultural production (see Figures 3 and 4). Once the Land Uses submodule has calculated the area of cropland, the Crops and Yields submodule calculates the percentage of cropland dedicated to each crop. It is driven by the relative shortage of each crop and reallocates land   to those crops with the highest shortage, thereby, equilibrating demand and supply. 
The agricultural production is calculated by multiplying the area dedicated to each crop by the yields. Mixed or separated yields can be chosen for irrigated and rainfed crops, the selector SWITCH SEPARATE IRRIGATED RAINFED enables to choose between these options (in present version of the model only combined yields are operational).



![F3](https://github.com/user-attachments/assets/b57ccb62-3853-43f5-9935-f54d8d1ad854)

**Figure 3:** Crops  submodule: flows of information.



WILIAM Land module considers various types of agricultural management. Developed regions are almost 100% based on high input industrial techniques, while developing nations still have significant shares of low inputs traditional agriculture. The rising price of fertilizers due to scarcity of natural gas and oil might also force farmers to produce with low inputs. The transition to regenerative ecological management might also be driven by policies adopted by governments. All these possibilities have been included by considering five types of agricultural management: 

* Industrial: high input agriculture. 
* Traditional: low input agricultural techniques based on extensive use of manual labor. 
* Low input:  low input agriculture that would result from the eventual lack of fertilizers.
* Regenerative: agriculture that uses advanced ecological techniques.
* In transition: agriculture that has started the transition to regenerative practices but has not completed it.

The impact of climate change on crop yields is incorporated endogenously, drawing on the work published by Waldhoff et al.  
and data on GHG concentrations from the WILIAM Climate module. Soil degradation on yields is also considered in a stylized way, according to FAO 2021 and Mutopo et al. 2011.  	
Two essential policies are applied in the Crops and Yields submodule: the change from tradition to industrialized agriculture and the transition to agroecological management. The eventual effect of oil and gas prices on agriculture, at present, is introduced as a policy since the endogenous relation with oil and gas prices   has not been established yet. Data on the historical share of agriculture and relative yields of each crop and region under traditional and low input  regime have been taken from the Map Spam database (MapSpam 2024).  



![F4](https://github.com/user-attachments/assets/a0099039-ad58-4628-830c-e5cf66b4a3d4)

**Figure 4:** Yields submodule: flows of information. 



**3.3 Grasslands submodule**

The grasslands submodule calculates the absorption of carbon in pastures’ soils. It incorporates the possibility of a gradual change to five types of pasture management: severely degraded, moderately degraded, improved grassland with medium and high input and regenerative grazing ( agroecological management Bai et. al. 2022 and Virgilio et. al. 2019). 
  This enables test some options of nature-based carbon dioxide removal, which, according to IPCC 2022   are only recently being implemented in IAMS.  The flows of information are shown in Figure  5. 



![F5](https://github.com/user-attachments/assets/9ac8638b-e1ea-408b-9e6d-8b19a5abb985)

**Figure 5:** Grasslands submodule: flows of information. 



**3.4	Forests submodule**

The Forests submodule (see Figure 6) is based on a model of forest biomass balance that includes biomass growth, forest area changes, natural disturbances and extraction of forestry products for human use. It is an improved version of  the model by Zhang et al. 2021 , adding the natural disturbance and the maximum biomass potentials calculated by Roebroek et al. 2023 .  This comprehensive approach considers the possibility of forest degradation due the extraction of biomass for energy and other uses, even though the forest area might not be reduced.

Forest submodule includes the distribution of the demand for forestry products among regions (differentiating energy and industrial uses) and a policy of self-sufficiency, that drives regions to depend less on imports to fulfil their wood demand. A policy of limits on forest extraction enables the halting of wood logging when the stock of biomass falls below a desired threshold. This policy restricts the biomass available for energy, consequently reducing the potential energy available to the Energy module.
 
The stock of forest biomass is used to calculate the carbon stock, both above and below ground, as well as  the forests net CO2 flows, using the values from Demand   Penman et al. 2003   and Machado et al.



![F6](https://github.com/user-attachments/assets/a2a95a99-84fd-4109-88b8-1ba1798bf263)

**Figure 6:** Forests submodule: information flows. 



**3.5	Diets and Land Products Demand submodule**

The Diets and Land Products Demand submodule, as shown in Figure 7, computes the demand for a range of land products (crops and forestry products) required for food, energy, and industrial purposes. 
The crops demanded for food are calculated based on diets driven by GDP, and are calculated for 9 regions and 14 food categories using the historical patterns of food consumption versus GDP per capita extrapolating or interpolating them. A policy of diet change is added to this GDP-driven diet. The options for the diet policy include a flexitarian diet, a 50% plant based diet a 100% plant-based diet  and a custum diet designed by the user.

The fish is subtracted to calculate the demand for food that comes directly from croplands (fish intake is considered to be unlimited at present version of the model). Finally, the crops demanded for food are determined by multiplying by an Agro-food transformation matrix, which relates food items to land products.

The crops required for biofuels and the wood required for energy are obtained from the Energy module and transformed from energy to land products using the data of the average products used for bioenergy in past years. The wood demanded for industry is proportional to the economic activity of the industries that are more intensive on the use of wood (Wood Manufacture and Construction). The average intensity of wood for industry is calculated using  historical values of wood consumption divided by the economic output of those two sectors (source WIOD, Timmer et al. 2015 ).  

The land products demand, calculated in this submodule, is confronted with the land products available, as estimated in Crops and Yields and Forest submodules, and distributed to regions and uses in the Land Products Availability submodule.

If the demand for food exceeds production, a shortage signal appears. This signal is used to calculate the diet available, the one that would be considered realistic according to physical and policy limitations. 
The demand for forestry products is also confronted with the. If the demand cannot be met, a signal is sent to Energy module to reduce the consumption of energy from forestry products. 



![F7](https://github.com/user-attachments/assets/64473397-69f0-4bf8-afaf-ce8373693260)

**Figure 7:**  Diets and Land Products Demand submodule: information flows. 



**3.6	Land Products Availability submodule**

In the Land Products Availability submodule (see Figure 8), the supply and demand of land products are compared. The supply (land products available) is distributed first among regions and then among uses and, finally, compared with the demand to estimate their shortage/surplus. The distribution among regions considers the fact that, even when the production is not transported, most of it is subject to international prices, and the market is similar to a pool where all regions offer products and all regions demand. There is, nevertheless, a percentage of the production due to very small land holders that is not subject to these markets and is also considered. 

This pool distribution is modelled using the allocate by priority function in VENSIM and is based on the demand of each region calculated in the Diets and Land Products Demand submodule. Note that this distribution is not a proper model of the international trade but a simplified distribution centered on the relations between production and the final consumption of people. 
The global availability of crops (which is a signal that compares global crops production and demand) is fed back to the Croplands and Yields submodule to regulate the amount of land dedicated to each crop and to the Land Uses submodule to regulate the land allocated to croplands. The availability of land products for food is sent to the Diets and Land Products Demand submodule to estimate the diet available and the land products available for energy go back to the Energy module to limit the amount of bioenergy consumed. 



![F8](https://github.com/user-attachments/assets/34b14c17-685d-4e50-80e7-cd72faff9ac7)

**Figure 8**: Land Products Availability submodule: flows of information. 



**3.7	Emissions submodule**

The Emissions submodule (Figure 9) dynamically calculates the following land-related GHG emissions:

* Agriculture, Forestry and Other Land Use (AFOLU) GHG emissions related to land use, 
* Emissions related to land use changes and forestry activities (LULUCF), 
* Agriculture emissions: fertilizers, rice cultivation and livestock (ruminants)

CO2, CH4, and N2O emissions are endogenously calculated following the IPCC guidelines  (Eggleson et al. 2006).  The equations vary by land use, and consider the specificities of regional climate, vegetation, and soil conditions in each of the regions.
LULUCF emissions are calculated based on the land use changes calculated in Land Uses submodule. In the case of those land use changes that imply carbon uptake (such as carbon stock increase, for example from grassland to forest), the time needed to reach the equilibrium in the   new state, is considered. 

The change in soil carbon due to different types of agricultural management is also calculated based on the information from the Crops and Yields submodule. 



![F9](https://github.com/user-attachments/assets/a6e11ac5-d3cf-4176-a401-3216c25209db)

**Figure 9:**  Emissions submodule: information flows. 




**3.8	Biodiversity submodule**

The  Biodiversity submodule includes the endogenous calculation of the pair of indicators Net Primary Production-Human Appropriation of Net Primary Production (NPP-HANPP) and the Biodiversity Habitat Index (BHI) indicator (see Figure 10). 
To calculate NPP, exogenous productivity data for each type of land over the land area per year of simulation provided by the variable Land Use by Region  has been applied. Changes in management have been taken into account for the calculation of NPP produced by rainfed, irrigated and grassland. In addition, an impact has been applied for the loss of productive land as a result of forest fires and the effect of temperature increase on forest productivity. Both exogenous data have been extracted from the ISIMIP 3b database within the framework of the European NEVERMORE project. HANPP was calculated based on harvest data extracted from land products, wood production, and grazing data. To calculate HANPP due to land use change (LUC), the difference in production was calculated year by year. All these calculations were performed using aggregation: global, 9 regions, and 9 forest regions. Formula extracted from de Souza & Malhi (2018).

![eq1](https://github.com/user-attachments/assets/53067e98-8b96-49fe-93b0-7abae3669b4c)



 The BHI indicator is calculated by estimating the area of suitable forest habitat. To do this, the area provided by Land Use by region for managed forest and primary forest is reduced by the following impacts: area burned by forest fire, forest management, and land use changes. Each impact collects exogenous data and estimates recovery times that are integrated into the calculation of the affected area. Using the formula from Ferrier et al., (2004), the proportion of initial species that remain as a result of area changes is calculated. A final impact is applied to this indicator as a result of regionalised temperature increases.


![eq2](https://github.com/user-attachments/assets/7107b7ae-2961-44a3-bd00-de20b8f7ae0f)


Some of these indicators are used to estimate the current state of certain planetary boundaries, such as the integrity of the biosphere and changes in land systems. In the first case, total HANPP (HANPP luc + HANPP hav) is related to Holocene NPP (exogenous). In the second case, the control variable is forest extent, and to include its status, the area of suitable forest habitat has been used. This variable is compared with the original forest extent (exogenous). The limits of both planetary boundaries have been extracted from literature reviews such as (Richardson et al., 2023).


![F10](https://github.com/user-attachments/assets/041c1a05-0b8c-4fb4-9c28-3385ad4ccf70)


**Figure 10:**  Biodiversity submodule: information flows. 


**4. Methodological approach**

A detailed description of the main equations and variables used in the model is described in Mediavilla et al. (2025) (supplementary material, Annex E). The calibration, validation and analysis of the feedback loops of the model is found in the reference as well (Annex G).

**5. Data sources**

A detailed description of the data sources used in the model are described in  Mediavilla et al. (2025) (supplementary material, Annex B). The most relevant data of Land module have been collected from FAO STAT and OECD databases, and most searched data are from 2005 to 2020.


**6. Implemented policies**

Table 2 describes the policies of the Land module, they are compared to the mitigation and removal measures of  the IPCC 2022.

![T2](https://github.com/user-attachments/assets/ea5b5e45-3da1-42b7-99c2-1a9c5a49f3e1)
![T3](https://github.com/user-attachments/assets/196b0687-c019-4c71-a93b-56686a7806c7)
![T4](https://github.com/user-attachments/assets/d328ce0e-15ec-4235-ae1b-178dd335f354)

**Table 2:** policies of the Land module of WILIAM


**7. Key outputs**

The most relevant outputs of Land module are:

For Diets and land products demand submodule: 

* Food availability 
* Food demand
* Land products demanded for food

For Land uses submodule:

* Land use area by region
* Land use changes demanded
* New land for solar demanded
* Urban land density
* Cropland loss due to sea level rise by region

For Croplands and yields submodule:

* Land products available from croplands
* Area of crops
* Yields of crops

For Forests submodule:

* Forests stock of living biomass
* Forestry sustainability index global
* Forest carbon total stock
* Forest carbon dioxide total flow global
* Roundwood extracted
* Managed forest and plantations stock

For Grasslands submodule:

* Carbon capture due change in grassland management
* Share of grasslands under each management

For Emissions submodule:

* Agriculture emissions: 
* N2O (nitrous oxide) emissions from synthetic fertilizers application
* CH4 (methane) emissions from rice crops
* N2O (nitrous oxide) and CH4 (methane) emissions from livestock
* LULUCF (Land Use, Land-Use Change and Forestry) emissions, i.e., emissions from land use and land use changes, including cropland and grassland management practices.

For Biodiversity submodule:

* Biodiversity Habitat Index (BHI)
* Net Primary Production (NPP)
* Human Appropriated Net Primary Production (HANPP)
* Proportion of NPP appropriated by humans


**References**


•	Bai Y, Cotrufo MF. Grassland soil carbon sequestration: Current understanding, challenges, and solutions. Science 2022.  https://doi.org/10.1126/science.abo2380. 

•	deSouza, P., & Malhi, Y. (2018). Land Use Change in India (1700–2000) as Examined through the Lens of Human Appropriation of Net Primary Productivity. Journal of Industrial Ecology, 22(5), 1202-1212. https://doi.org/10.1111/jiec.12650

•	Eggleston H, Buendia L, Miwa K, Ngara T, Tanabe K. 2006 IPCC guidelines for national greenhouse gas inventories 2006.

•	FAO 2011. The state of the world’s land and water resources for food and agriculture—Systems at breaking point. Synthesis Report 2021.

•	Ferrier, S., Powell, G. V. N., Richardson, K. S., Manion, G., Overton, J. M., Allnutt, T. F., Cameron, S. E., Mantle, K., Burgess, N. D., Faith, D. P., Lamoreux, J. F., Kier, G., Hijmans, R. J., Funk, V. A., Cassis, G. A., Fisher, B. L., Flemons, P., Lees, D., Lovett, J. C., & Van Rompaey, R. S. A. R. (2004). Mapping More of Terrestrial Biodiversity for Global Conservation Assessment. BioScience, 54(12), 1101. https://doi.org/10.1641/0006-3568(2004)054[1101:MMOTBF]2.0.CO;2

•	 IPCC 2022. Climate Change 2022 - Mitigation of Climate Change: Working Group III Contribution to the Sixth Assessment Report of the Intergovernmental Panel on Climate Change. Cambridge: Cambridge University Press; 2022. https://doi.org/10.1017/9781009157926.

•	Machado RR, Conceição SV, Leite HG, Souza AL de, Wolff E. Evaluation of forest growth and carbon stock in forestry projects by system dynamics. Journal of Cleaner Production 2015;96:520–30. https://doi.org/10.1016/j.jclepro.2013.09.049.

•	MapSpam 2024. International Food Policy Research Institute (IFPRI). Global Spatially-Disaggregated Crop Production Statistics Data for 2020 Version 1.0. Harvard Dataverse; 2024.

•	Mediavilla, M., Lifi, M., Ferreras-Alonso, N., Miguel González, L. J., & de Blas, I. (2025). [Analysis of the competition between land, energy, and food using the TERRA module of WILIAM System Dynamics IAM](https://doi.org/10.1016/j.rser.2025.115651). Renewable and Sustainable Energy Reviews, Volume 216, 115651. https://doi.org/10.1016/j.rser.2025.115651

•	Mutopo P, Beyene A, Haaland H, Boamah F, Wideng\a ard M, Skarstein R. Biofuels, land grabbing and food security in Africa. Bloomsbury Publishing; 2011.

•	Penman J, Gytarsky M, Hiraishi T, Krug T, Kruger D, Pipatti R, et al. Good practice guidance for land use, land-use change and forestry. 2003.

•	Richardson, K., Steffen, W., Lucht, W., Bendtsen, J., Cornell, S. E., Donges, J. F., Drüke, M., Fetzer, I., Bala, G., Von Bloh, W., Feulner, G., Fiedler, S., Gerten, D., Gleeson, T., Hofmann, M., Huiskamp, W., Kummu, M., Mohan, C., Nogués-Bravo, D., … Rockström, J. (2023). Earth beyond six of nine planetary boundaries. Science Advances, 9(37), eadh2458. https://doi.org/10.1126/sciadv.adh2458

•	Roebroek CTJ, Duveiller G, Seneviratne SI, Davin EL, Cescatti A. Releasing global forests from human management: How much more carbon could be stored? Science 2023;380:749–53. https://doi.org/10.1126/science.add5878.

•	Timmer MP, Dietzenbacher E, Los B, Stehrer R, Vries GJ de. An Illustrated User Guide to the World Input–Output Database: the Case of Global Automotive Production. Review of International Economics 2015;23:575–605. https://doi.org/10.1111/roie.12178.

•	Virgilio A di, Lambertucci SA, Morales JM. Sustainable grazing management in rangelands: Over a century searching for a silver bullet. Agriculture, Ecosystems & Environment 2019;283:106561. https://doi.org/10.1016/j.agee.2019.05.020.

•	Waldhoff ST, Wing IS, Edmonds J, Leng G, Zhang X. Future climate impacts on global agricultural yields over the 21st century. Environ Res Lett 2020;15:114010. https://doi.org/10.1088/1748-9326/abadcb.

•	Zhang Q, Qi J, Cheng B, Yu C, Liang S, Wiedmann TO, et al. Planetary Boundaries for Forests and Their National Exceedance. Environ Sci Technol 2021;55:15423–34. https://doi.org/10.1021/acs.est.1c02513.






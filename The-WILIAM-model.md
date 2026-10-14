1. [General description of WILIAM model](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-WILIAM-model)
1. [Model structure](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-WILIAM-model#model-structure)
   * 2.1 [Modules](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-WILIAM-model#modules)
   * 2.2 [Transversal features](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-WILIAM-model#transversal-features)
1. [Model development motivation](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-WILIAM-model#model-development-motivation)
1. [Resources](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-WILIAM-model#resources)
1. [References](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-WILIAM-model#references)  

# General description of WILIAM model

WILIAM is a system dynamics policy-simulation model, descendent from the MEDEAS model (Capellán-Pérez et al., 2020), which is been developed to capture the socioeconomic implications of the energy transition(s) accounting for biophysical constraints. Its acronym stands for "Within Limits Integrated Assessment Model".

The goal is to address some key limitations of the IAM field, such as: an often too simplistic representation of the economic processes; the absence of the social, material and financial dimensions; the assumption of very high (renewable and non-renewable) energy potentials; the neglect of metabolic implications of future energy investments (ie, EROI); address challenges of 100% renewables systems (notably variability RES); and capture main interactions between different dimensions.
At the core of development motivation is also the possibility to simulate different sustainability strategies (Green Growth, Postgrowth, etc.) which has motivated the inclusion of conventional and heterogenous policies.

WILIAM comprises 7 modules of Earth and human systems: (1) Demography, (2) Society, (3) Economy, (4) Energy, (5) Materials, (6) Land  and (7) Climate. **Figure 1** shows the structure overview with the main linkages between modules. Different modules reach different levels of detail and complexity. WILIAM starts to run in 2005 and typically runs until 2060, although the simulation horizon may be extended to 2100. WILIAM is a multiregional model which blends top-down and bottom-up (end-use) modelling approaches, and it integrates knowledge and methods from different disciplines aiming to capture the main dynamics between human and natural systems. WILIAM follows a complex system approach, in which the interactions between dimensions are more relevant than the complexity within each module. System Dynamics allows to capture complex feedback loops and nonlinear relationships among social, economic, and environmental variables. 

This comprehensive integration is particularly relevant when modelling disruptive scenarios involving significant shifts in economic structure, social values, norms, and individual behaviour. Indeed, the ultimate goal of WILIAM is to explore the social, economic, and environmental implications at the global and regional levels of long-term socio-ecological transition pathways, considering biophysical planetary limits as well as socio-economic constraints. The validation of the model has been carried out up to 2050 following several of the usual validation procedures of models in system dynamics (Barlas, 1996; Sterman, 2000). The historical data has been used for a first validation, and the results will also be compared with other models. 


![diagrama_wiliam](https://github.com/user-attachments/assets/b4e1c3c3-85a6-4201-aef3-654f7854cb30)

**_Figure 1: WILIAM (v1.4) inter-module diagram_**

![imagen](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/12a95ecc-4e08-4a80-af03-a95730523ebb)
**_Figure 2: WILIAM regions. For some modules, the EU27 is further disaggregated by member state._**

## Model structure

### Modules

The modular structure allows for flexibly testing, improving and expanding each module without impairing the robustness of the models as a whole. The user can choose to run WILIAM with all its modules or without one or several modules:

* **Demography**: allows to develop comprehensive scenarios of regional population evolution (including household’s heterogeneity) feeding economy, given exogenous assumptions. 18 age cohorts and 2 sexes
* **Society**: includes indicators of inequality (Gini), development (HDI) and a stylized education submodule.
* **Economy**: The economy is represented by a dynamic econometric model covering 35 regions, with detailed representation of consumption (including 60 households’ types for 21 EU countries -differentiationg between urban/rural, income quintiles and 6 households typologies- and 19 consumption COICOP categories), production (based on input-output tables of 62 sectors), government (including collection of taxes + public expenditures) 10 COFOG categories, investment, labour, international trade and financial dimensions. The economy module is integrated with the rest of the modules: changes in the physical bottom-up models (e.g. energy transformation, transport, material extraction) affects the economic model (e.g. production structure, production/consumption/investment decisions) and vice versa.
* **Finance**: allows a better understanding of the constraints in the economic and energy system due to financial assets and public and private debt.
* **Energy**: The full energy supply-chain is represented with high detail through the main refinery, transformation and supply processes (~100). The variability of renewables is considered by keeping track of sub-annual time scale effects on annual energy balances depending on the current power system setup of build-up of generation capacities and flexibility capacities (demand-side management, storage, sector coupling, hydrogen and synthetic fuels). The computation of the EROI of the full system considers the EROI and material requirements of green technologies, which feedbacks the energy demand. Techno-sustainable potentials of renewables are included considering biophysical, geographical, natural resources and EROI constraints. Passenger transport are modelled bottom-up and includes a detailed representation of 11 transport modes, 10 power trains and a portfolio of behavioural policies. Bottom-up dwellings for EU countries (24 techs).
* **Materials**: The module includes fossil fuels, uranium and the main base metals which are fully integrated with energy and economy modules. The material requirements for key green technologies are also assessed in a bottom-up way for solar, wind and electric batteries.
* **Land**: The land-use module including human food, energy and climate interactions, thus allowing endogenizing land-based renewable potentials (solar and bioenergy), considering the agriculture and land related emissions, and the effects of climate change on biophysical variables such as crop yields. 14 food categories, 12 land uses and 13 crops and land products (including forestry products, and crops for biofuels). 
* **Climate**: The module converts emissions coming from the other modules in changes in main climate variables, such as mean temperature change and sea level rise. Climate change impacts on capital stock, labour productivity and crop yields

### Transversal features
* Open source (Creative Commons CC-BY-NC-SA license).
* Modular structure. 
* Detailed geographical coverage: multi-regional world model with 9 global regions being the EU27 splited by Member State for some dimensions.
* Climate change impacts on capital stock and labour productivity.
* The improvement in scenario assessment by integrating demand management policies across modules, particularly for passenger transport and diets.
* A rich portfolio of conventional and heterodox policies (CO2 taxes, basic income, behavioural changes, working time reduction, recycling, etc.) aiming at being able to simulate a broad range of narratives, such as Green Growth, Green Deal and Post-growth/Degrowth.

## Model development motivation
Despite countless IAMs have been developed in the decades since the pioneering World3 model was created in the early 1970s (Meadows et al. 1972) and great advances have been made in the field since then, many IAMs share a core set of assumptions whose validity is being disputed in the scientific community, leaving scope for improvement. WILIAM aims to focus on the following:

![imagen](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/2d81b6cc-e15f-4ea3-9dd0-36eed693ffcf)

# Resources
* Geographical coverage: The main 9 WILIAM regions are: EU27, UK, USMCA, Latin America (LATAM), China, India, Russia, East Asia and Oceanía (EASOC) and Rest of the World (LROW). In some modules the EU27 is disaggregated by EU member state.
  - Regions definition: [WILIAM_regions.xlsx](https://github.com/user-attachments/files/25555737/regions.xlsx)
  - GIS shapefiles: [WILIAM_regions_shapefiles.zip](https://github.com/user-attachments/files/25555722/regions_shapefiles.zip)

# References
* Barlas, Y. (1996). Formal aspects of model validity and validation in system dynamics. System Dynamics Review, 12(3), 183–210. https://doi.org/https://doi.org/10.1002/(SICI)1099-1727(199623)12:3<183::AID-SDR103>3.0.CO;2-4
* Capellán-Pérez, I., de Blas, I., Nieto, J., de Castro, C., Miguel, L. J., Carpintero, Ó., Mediavilla, M., Lobejón, L. F., Ferreras-Alonso, N., Rodrigo, P., Frechoso, F., & Álvarez-Antelo, D. (2020). MEDEAS: a new modeling framework integrating global biophysical and socioeconomic constraints. Energy & Environmental Science, 13(3), 986–1017. https://doi.org/10.1039/C9EE02627D
* Meadows, Donella H., Dennis L. Meadows, Jorgen Randers, y William W Behrens III. The Limits to Growth. New York (USA): Universe Books, 1972.
* Sterman, J. D. (2000). Business dynamics: systems thinking and modeling for a complex world

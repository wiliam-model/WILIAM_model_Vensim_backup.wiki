1. [General description](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Demography-module#general-description)
2. [Methodological approach](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Demography-module#methodological-approach)
3. [Data sources](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Demography-module#data-sources)
4. [Implemented policies](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Demography-module#implemented-policies)
5. [Key outputs](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Demography-module#key-outputs)
6. [References](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Demography-module#references)

# General description

The economy is conditioned by humans, including their consumption. Food, energy, extraction of resources and their use are derived from the composition, size location and characteristics of the population. The population also produces the workforce for the economy, therefore an improved understanding and endogenization of age of population enables modelling of labour. This section briefly explains the physical dimension, i.e., mathematical equations representing the sex (female, male) and age of humans (5-year cohorts until 80) by region (35), including annual migration flows, fertility and mortality. A conceptual scheme of the Demography module is shown in the Figure. 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/ac775aae-6e16-48b5-8921-02d3551ea386)

Figure. General scheme of the Demography module in WILIAM.

Endogenous variables in the population dynamics are births, deaths, and migration flows, expanded to the life expectancy at birth and mortality rates. Exogenous data feed the model with historical data, which is also used to implement realistic scenario hypothesis for the future trends. These are:

* According to the literature, women are the drivers of reproduction, being those affected by both fertility rates and gender ratio to estimate new people in the model. 
* An exercise of endogenization has been the calculation of mortality rates (by sex, age cohort and region) as of life expectancy at birth (by sex and region) through exponential equations, i.e., one by age cohort. The analytic equations are reproduced in the model with the same parameters, constant assumptions.
* Migration flows are complex and there is not a comprehensive method in the literature to represent the causes and effects on demographic changes. Consequently, the model applies exogenous assumptions as constant values that can be modified in case the user would like to test specific scenarios. Emigration rates get the number of people that leave from each region, then shares of emigration allocate such quantities across the rest of the regions with net balance equal zero.
* Some relationships have been considered from the literature about climate change impacts in relation to the loss/improvement in health, represented by the life expectancy at birth. The parameters of those relationships are exogenously assumed as constant hypothesis.
* Switches are a common feature the user may activate or not specific parts of the system. Specifically, there are two switches in the Demography module, one to facilitate the omission of migration flows and the other to activate the feedbacks to the life expectancy at birth.
  
Interactions with other modules go in both directions:

* Climate (GHG emissions), economy (annual government expenditure on health), and the average schooling time (education) have influence in the life expectancy at birth.
* Population clearly affects the evolution of household’s composition which, in turn, it has influence on consumption throughout demand functions in the economy.
* Also, in the economy, people available for the labour market come from the demography.

The demand of food is determined by diets, an approach presented in the chapter dedicated to the Land and Water module (Section 4.7). It is highlighted here that the nutritional assessment does not include feedback to demographic variables since there is not agreement in literature to do it at the level of aggregation of WILIAM. 

# Methodological approach
The main stock of demography is mathematically represented by the equation provided in this section. The general dynamics consists of three parts, i.e., the initial stock (0-4 years old), the intermediate stock (0-80 years old), and the last stock with the remaining population (greater than 80 years old). The equations are different for each of them. Auxiliary variables are required to update all the stock each five years, timing variables based on modules and delays.

In the equations, _Pt_ is the population in time _t_. ∆ means the “variation” of flow of people in a time step of the integration process. _Em_ and _Im_ represent the emigration and immigration flows, respectively. _P5yt _is the population that should be removed in the stock each 5 years. _AUXPt_ is simply a delay (time step) of _P5yt_. _EmRates_ are the emigration rates. _ImShares_ are the shares of immigration to allocate emigration from the region of origin to the rest. _FR_ means fertility rate. _GBR_ is the gender birth ratio. _MR_ means mortality rate. _LEAB_ is the acronym for life expectancy at birth. _Cm_ are the coefficients of impacts to the life expectancy at birth. Finally, _∆effect_ is the annual variation of those dimensions considered to affect the life expectancy at birth.

The internal management of different stocks by age cohort needs the combination of continuous and discrete modelling:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/2a3fabbb-5052-459e-87a2-b02f8d244ae1)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/41f7b836-efba-45a0-8e13-9c30c5afc4ab)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/bf14a074-34ee-4018-947b-487180559153)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/01f28cd8-099a-44e2-a9e5-5bf60856ecf4)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/b194eb98-4a61-4664-84df-a541aed4ecde)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/76c69afc-bc8a-4385-95f2-bfef25743b37)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/4877198d-69f2-4488-b52f-22765db60475)

The other two flows are related to the phenomena of migration:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/3a3715d7-0c46-4108-b350-ebd90899c5bb)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/70b22dbb-b63b-4e84-8e91-81c78594ab20)

Births are calculated with two exogenous indicators, birth ratio to decide the sex, and fertility rates to know from which female cohorts’ births came:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/3e37447d-f777-40eb-93d6-f450e3d21af7)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/82a15d03-5cf1-4041-95e9-d2d69639a3d2)

Finally, deaths have an expanded method to life expectancy at birth, variable being affected by other parts of the model:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/f80010d7-e35c-4086-a99a-fd31cf8e4f58)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/fcb4683e-694e-481f-bc75-625007e5e51d)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/e4cccade-3771-4b52-880f-a4525290e833)

# Data sources
All the data used in this module has been gathered from the United Nations database (United Nations, 2023).

# Implemented policies
The Demography module is useful to observe future trends of population distribution and size. A user can customize and apply three predefined policies:

* Fertility rates: this policy target defines the fertility rates for the future in regions by 2050. Values are based on the historical period (2005-2020). SELECTION: low fertility rates (1, left box in sheet "demography_data"), average (2, box in the middle in sheet "demography_data"), or high (3, right box in sheet "demography_data").
* Life expectancy at birth: this policy target defines the life expectancy at birth for the future in regions. Values are based on the historical period (2005-2020). SELECTION: minimum LEAB (1), average (2), or maximum (3). In the model there is a SWITCH (SWITCH DEM LIFE EXPECTANCY AT BIRTH) to choose between (0) exogenous pathway and (1) endogenous feedbacks for life expectancy at birth.
* Migrations: this policy target activates (1) or deactivate (0) the existence of international bilateral migration flows for the future. Default included data from (Abel & Cohen, 2022), but they may be changed.

# Key outputs
The main outputs of the Demography module are:
* Births and deaths.
* Net emigration flows by region.
* Stock of population and derived aggregations

# References
* Abel, G. J., & Cohen, J. E. (2022). Bilateral international migration flow estimates updated and refined by sex. Scientific Data, 9(1), 173. https://doi.org/10.1038/s41597-022-01271-z
* United Nations. (2023). United Nations database. https://data.un.org
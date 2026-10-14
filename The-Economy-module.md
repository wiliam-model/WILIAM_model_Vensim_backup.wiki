The documentation of the Economy Module of version v1.3 is found [here](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-Module-v1.3)   and [here](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Finance-Module-v1.3)

The documentation of the former Finance Module of version v1.3 is found [here](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Finance-Module-v1.3)

1. [General description](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#general-description)
2. [Submodules](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#submodules)
3. [Methodological approach](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#methodological-approach)

   * 3.1 [The household submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#the-household-submodule)

     * 3.1.1 [Household income and wealth](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#household-income-and-wealth)

     * 3.1.2 [Household consumption](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#household-consumption)

     * 3.1.2 [Consumption of durables](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#consumption-of-durables)

     * 3.1.2 [Consumption of non-durables](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#consumption-of-non-durables)

   * 3.2 [The government submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#the-government-submodule)

     * 3.2.1 [Government revenue](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#government-revenue)

     * 3.2.2 [Government expenditure](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#government-expenditure)

     * 3.2.3 [Total government revenue, expenditure and balance](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#total-government-revenue-expenditure-and-balance)

   * 3.3 [The production/firms submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#the-productionfirms-submodule)

     * 3.3.1 [The input-output quantity model](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#the-input-output-quantity-model)

   * 3.4 [International trade submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#international-trade-submodule)

   * 3.5 [Labour submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#labour-submodule)

     * 3.5.1 [Value added, gross domestic product and net domestic product](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#value-added-gross-domestic-product-and-net-domestic-product)

     * 3.5.2 [Gross fixed capital formation and capital stock](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#gross-fixed-capital-formation-and-capital-stock)

     * 3.5.3 [The input-output price model and valuation (nominal/real terms, basic/purchaser prices)](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#the-input-output-price-model-and-valuation-nominalreal-terms-basicpurchaser-prices)

   * 3.6 [Link economy-energy](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#link-economy-energy)

     * 3.6.1 [From economy to energy](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#from-economy-to-energy)

     * 3.6.2 [From energy to economy](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#from-energy-to-economy)

4. [The Finance Submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#the-finance-submodule)

5. [Data sources](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#data-sources)

   * 5.1 [Data for the household/consumption submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#data-for-the-householdconsumption-submodule)

   * 5.2 [Data for the government submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#data-for-the-government-submodule)

   * 5.3 [Data for the firms/production submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#data-for-the-firmsproduction-submodule)

   * 5.4 [Data for the international trade submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#data-for-the-international-trade-submodule)

   * 5.5 [Data for the labour submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#data-for-the-labour-submodule)

6. [Implemented policies](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#implemented-policies)
7. [Key outputs](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#key-outputs)
8. [References](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Economy-module#references)

# General description

The economy module of WILIAM is a multi-regional (27 EU MSs + 8 global regions), system dynamics-based econometric input-output model. This framework endogenously determines final demand -encompassing private and government consumption alongside investment- and incorporates bidirectional feedback between prices and quantities. It can be considered a hybrid model, integrating principles from both post-Keynesian and new-Keynesian economic thought. In contrast to conventional Integrated Assessment Models (IAMs) that rely on optimization, the economic module of WILIAM functions as a simulation model where output growth and its composition are driven by effective demand, subject to constraints like labor and natural resource availability. Consequently, it does not presume market clearing through price mechanisms; thus, neither full capital utilization nor full employment are guaranteed, allowing for idle productive capacity and involuntary unemployment. Economic growth within the module is influenced by a combination of exogenous supply and demand drivers (e.g., productivity trends, household credit constraints, fiscal rules) and endogenous dynamics (such as evolving energy intensity, labor force changes, or resource scarcity). Accounting for households’ finance simulates the accumulation of household wealth over time, which in turn influences consumption demand and imposes financial constraints. The economy is disaggregated into 62 economic sectors and, for data-rich countries, primarily in the EU, the households into 60 household types. For other regions, the simulation uses a more aggregated, single representative household.

The module explicitly models the interactions between firms, households, and the government (see Figure below).

A core design feature of this economic module is its ability to model linkages between economy and nature, including the economic impacts of climate change. The current version includes validated connections to primary energy supply (hydrocarbons), household energy consumption (transport and dwellings) and demography. Further linkages with the energy and land-use modules are planned for the future. These connections are facilitated through the bidirectional exchange of both physical and monetary variables.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/4b768159-a260-4a19-9298-f1ca8ec56eca)

Figure: Main components and relations of the economy module.

# Submodules
The Economy module of WILIAM encompasses eight submodules: households, government, firms/production, energy and materials, investment/capital, labour, international trade and prices.

The Households submodule of WILIAM covers multiple household types that consume and react asymmetrically depending on their economic circumstances and preferences over time. The submodule is inspired on the architecture of the consumption block of the FIDELIO model (Kratena et al., 2017) and create a structure of demand equations in which 13 different bundles of goods are distinguished. Households consume according to their preferences, out of disposable income and out of their real assets and financial situation.

On the other hand, it is well known that IAMs have been widely used to assess technology-based solutions to curb global warming, but moving people’s lifestyles towards climate-friendly behaviour could have an enormous potential as well  (van de Ven et al., 2018). Given the relevance of behavioural change in climate change mitigation, some alternatives for its modelling have been developed in WILIAM. 

The Government submodule comprises the main interactions among households, firms and the General Government, which encompasses Central Government, State Government, Local Government and Social Security Funds. The core of the module is based on the System of National Accounts  (United Nations, 2010) (*1) and covers the different components of the government revenue, expenditure and balance (deficit/surplus). The different components of the government accounts are linked to other parts of the economic model through a number of equations describing the relations between the different agents of the economy. The architecture of this submodule is inspired in the government module of the FIDELIO model (Kratena et al., 2017), but it has been modified in several directions. First, it has been adapted to operate in a System Dynamics framework by introducing lagged variables and modifying the mechanism of adjustment of revenue-expenditure-deficit, in order to eliminate the simultaneity of some equations. Second, the model has been enriched by including a better description of the government final consumption expenditure and gross fixed capital formation following the Classification of the Functions of Government (COFOG). Third, tax rates on income and wealth have been modelled in order to capture the progressivity of fiscal systems. Finally, the model has been linked to and is consistent with the Government Financial Accounts.

The Production submodule is Dynamic Econometric Multi-regional IO model. The IO model employed in WILIAM belongs to the class of Keynesian macroeconomic IO models, where behaviour of the economic agents (e.g., industries, households) is based on econometric estimations which are derived mainly from New-Keynesian economic theories with some elements of traditional neoclassical microeconomics (substitution in trade, consumer demand systems). The multi-regional input-output (MRIO) framework is also used for the price IO model, where each region chooses shares of imports in total expenditure (for intermediate and final users) for given composite good prices. The latter is a function of all regional output prices. Among the new features of the production block are the specification of the gross fixed capital formation and the dynamics of capital stock; the new price submodel; the new submodule of international trade; the new labour submodule; the integration with the bottom-up Land and Water, Energy and Materials modules; or the integration of climate change impacts and adaptation. The number of regions and industries represented in the model has also been expanded, and special attention has been paid to the representation of those industries more relevant for the analysis of decarbonisation pathways such as primary industries, energy sector or transportation. The latter has been specifically conceived to ensure a better connexion with several modules of the WILIAM, especially the land, the materials and the energy modules. The link between the Economy, Energy and Materials modules of WILIAM has been reinforced in WILIAM increasing the consistency of the model and introducing dynamism in the IO structure.

The International trade submodule describes the substitution potential in trade flows, triggered by factors that determine substitution between imported and domestic products on the one hand and between different sources of origin of imported products on the other hand. The MRIO framework in WILIAM comprises trade flows information at the detailed level of users, i. e. of industries and final users (private and public consumption, investment) for each receiving region (by sending region and user). Trade elasticities are introduced into this framework via flexible expenditure shares of each user for each good from any region. Substitution in trade via Armington or gravity equations is introduced at two different nests for every industry and final private consumption: (i) domestic/imported, and (ii) imports by origin. The former interacts with regional IO coefficients of the MRIO system. The general technology in terms of total IO coefficients is given for the International trade submodule. This is determined in other parts of the model, mainly by structural change within industries (electricity sector) and by the productivity of aggregate inputs (labour, energy and intermediates). For any given set of total IO coefficients of a region, the regional coefficients of the MRIO system change with trade substitution. This is the main characteristic of trade substitution in the MRIO framework, namely the feedback on regional output patterns. 

The Labour market submodule of WILIAM is not specified as fully competitive like in CGE models with full employment, where the price of labour balances supply and demand. Unemployment in these models can only be voluntary and is caused by reactions of the labour supply to the wage rate or by the distortion of the price of labour due to payroll taxation. In these models, the price of labour exerts an influence both on the supply and the demand of labour. The latter is usually described by a labour demand function derived from a production or cost function (in most cases CES). The supply of labour reacts with a certain elasticity to the wage rate without - in most cases - differentiating between the intensive (hours) and the extensive (persons) margin. 

In WILIAM, the price mechanism is not trimmed to balance all markets towards a general equilibrium. Though, it incorporates a price feedback from the labour market (wage bargaining) affecting the supply curve via a price mechanism. The price equation also includes an adjustment mechanism that ensures that demand does not exceed maximum production capacity. Beside these feedbacks, sectoral outputs are in principle demand driven. In contrast to CGE models, WILIAM is motivated by a short to medium-run perspective and thus explicitly capture the transition between the past and the future (non-equilibrium states), whereas CGE models compare two different full equilibrium states, i.e., before and after a system intervention takes place (long-run perspective).

The regional output price equation is formulated as a mark-up on variable costs, i.e., unit costs of intermediates and labour unit costs. The mark-up, therefore, covers the capital cost term as well as a mark-up in the narrow sense due to imperfect markets. It is specified as a function of the industry output gap and therefore will take into account the positive impact of capacity utilisation on the rate of return on capital as well as inflation expectations that depend on the output gap for a given monetary policy.   

*1 - The website of [EUROSTAT](https://ec.europa.eu/eurostat/statistics-explained/index.php/National_accounts_-_an_overview) offers an overview of the National Accounts.

# Methodological approach
This section describes the equations of the different submodules of the economic module. The main elements of the equations include endogenous variables, exogenous parameters (denoted by the prefix EXO_) and econometric parameters (denoted by the prefix Constant_, Alpha_, Beta_, Gamma, …). All variables are expressed in nominal terms expect those with the suffix _real, which indicates that the variable is expressed in 2015 constant prices. The suffixes _BP and _PP indicates that the variables are expressed in basic and purchaser prices respectively. Additionally, the following sub-scripts are used: 

* q,r,s: denote regions.
* t: denotes year.
* u: represents all the industries (i) and final demand components (c).
* i,j: represent all the 62 industries in the WILIAM IO framework. We can distinguish four types of industries :
  * k: non-energy industries
  * Energy industries :
    * f: industries selling final energy to industries and households (i.e., mining of coal and lignite, extraction of peat; petroleum refinery; transmission, distribution and trade of electricity; manufacture of gas, distribution of gaseous fuels through mains and steam and hot water supply).
    * q: industries transforming energy inputs into final energy (i.e., petroleum refinery; production of electricity by coal; production of electricity by gas; production of electricity by nuclear; production of electricity by hydro; production of electricity by wind; production of electricity by petroleum and other oil derivatives; production of electricity by solar photovoltaic; production of electricity by solar thermal; production of electricity n.e.c., including production of electricity by biomass and waste, production of electricity by tide, wave, ocean and production of electricity by geothermal; manufacture of gas, distribution of gaseous fuels through mains and steam and hot water supply).
    * e: energy-extracting industries and industries supplying energy for transformation (i.e., mining of coal and lignite; extraction of peat; extraction of crude petroleum and services related to crude oil extraction, excluding surveying; extraction of natural gas and services related to natural gas extraction, excluding surveying; extraction, liquefaction, and regasification of other petroleum and gaseous materials; mining of uranium and thorium ores; petroleum refinery; manufacture of gas, distribution of gaseous fuels through mains and steam and hot water supply).
* c: represents the components of the final (c): household consumption, consumptions of Non-profit institutions serving household, government consumption, gross fixed capital formation, change in inventories and valuables.
* l: represents the 13 household consumption categories.

## The household submodule

In MEDEAS, households’ demand depended exclusively on their main source of income, wages (Capellán-Pérez et al., 2020). Nevertheless, other income sources or even wealth portfolios may affect households’ total final consumption expenditure. This issue can only be analysed in an approach that incorporates household heterogeneity, either by explicitly dealing with different household types or – if the data do not allow it – by a specification that implicitly considers household heterogeneity. 

In the macroeconomic literature of the last decades, the most important aspect of household heterogeneity refers to the consumption reaction to transitory income changes. These differences in consumption propensities with respect to income and net assets explain differences in fiscal multipliers. In disaggregated models with input-output cores – either CGE or Macro-Econometric (ME) models – the heterogeneity of households implies that different income-to-consumption reactions plus socio-demographic characteristics like age can have an impact on the economic structure and the aggregate economic outcomes (Kim et al., 2013). Macroeconomic models have introduced different household types in terms of their reaction in consumption to transitory income shocks. That led to the distinction between “Current Income” (CI) and “Permanent Income Hypothesis” (PIH) households as – for example – in (Campbell & Mankiw, 1991) and (Auerbach & Gorodnichenko, 2012) or to the distinction between “savers” and “borrowers” as in (Eggertsson & Krugman, 2012). One line of research that explains empirical deviations from the PIH is the “buffer stock model” (C. D. Carroll, 1996; José Luengo-Prado, 2006). This strain of the literature emphasises income uncertainty and down payments for durables as specific savings motives that explain deviations in consumption behaviour from the pure PIH model. In addition, previous literature notes that total resources of households – “cash on hand” –  are the major driver of households’ consumption in both micro- and macro-economic applications (Jappelli & Pistaferri, 2014; Kratena et al., 2017). The concept of cash on hand generally measures total household resources as the sum of disposable income, net financial assets and housing stock. For modelling households in WILIAM we follow a similar philosophy.

There are two blocks of equations in the household submodule. On the one hand, resource equations determine households’ disposable resources according to their economic situation. On the other hand, demand equations determine how much households spend on different goods and services depending on their resources and preferences. Households are modelled in all regions of WILIAM i.e., the EU-27 countries plus eight non-EU regions. Nevertheless, our approach distinguishes two different casuistries according to the number of household types (H) considered in each region. While the two approaches differ in the number of households considered, they are modelled using the same equations (both in structure and components), which ensures comparability of results across regions. In the following, we explain the main differences between the two approaches:

**Household heterogeneity in a multiple households approach (H>1).**

In these regions, households are explicitly modelled from a heterogeneous perspective, i.e., the number of household types considered is larger than one. In general, a total of 60 household typologies are modelled, representing the population by groups of interest, i.e., by urban/rural location, household composition and income level. Such a heterogeneity enables the model to capture macroeconomic (Fisher et al., 2020; Krueger et al., 2016), distributional (Böhringer et al., 2019) and environmental (Sommer & Kratena, 2017) asymmetry of effects, stemming from the existence of different propensities to consume across household typologies and countries (C. Carroll & Kimball, 1995; Jappelli & Pistaferri, 2014, 2020)). Moreover, in these regions, we account for changes in the weights of different types of households over time, which makes it possible to analyse, for example, the effects of changes in demographic composition (e.g., urbanisation), socio-economic shocks (e.g., increasing income inequality) or shifts towards climate-friendly behaviour (e.g., more households with environmentally sustainable consumption habits).

**Household heterogeneity in a single household approach (H=1).**

Unlike the previous approach, for these regions the modelling of households is less sophisticated and is based on a homogeneous approach, i.e., households are represented by a single representative household (the average household in society). For these cases, therefore, heterogeneous effects among households are not distinguished directly, but can be taken into account by assuming that only one share of total households reacts like CI households (Campbell & Mankiw, 1991)  by taking that into account in the aggregate consumption function, as laid down in (Sarantis & Stewart, 2003). These demand equations reflect the average reactions of consumers to shifts in their economic situation and preferences.
In what follows, we describe the equations through which households make their consumption decisions, depending not only on disposable income but also on their economic stability reflected in terms of wealth (buffered by indebtedness) or the evolution of products’ prices. 

### Household income and wealth
Households receive primary incomes from different sources that, once redistributed, determine their disposable resources either for consumption or saving. Thus, households’ disposable income (Disposable_income_rht) of a generic household h (with h=1,…,H) from region r (with r=1,…,R) in a given year t (with t=1,…,T) is defined through the following accounting identity:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/d26b951c-b2ba-4b34-8994-b129c782b560)

where,
* Number_HH_rht is the number of housholds by type and region.
* Share_Labour_income_rhit, Share_Capital_income_rhit, Share_Social_benefits_rht are the share of Labour income (〖Labour_compensation〗_rit), operating surplus (Gross_Operating_surplus_rit), and social benefits (Social_benefits_rt) received by each household.
* Exo_rate_Social_security_rit is the rate of social contributions.
* Exo_Tax_rate_Operating_Surplus_rit, Exo_Tax_rate_Income_rht, and Exo_Tax_rate_Wealth_rht. are the taxz rates on the operating surplus, household income and wealth respectively.
* Exo_HH_Assets_yield_rht is the yield of the assets owned by each household (HH_Assets_rht)
* HH_Income_rht is the gross income by household and is calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/60e0211c-69f6-4af4-8c45-1d2da4bd4432)

where, 
* Net_wealth_rht is the net wealth by households computed in the financial module
* Exo_Other_transfers_rht are other transfers received by households.

### Household consumption
On the consumption side, one of WILIAM’s priorities is to model the heterogeneity of the propensity to consume of different types of households in different macroeconomic environments, depending on their preferences and available resources (disposable income and net wealth). Accordingly, the equations presented below aim at capturing – as much as possible – how such a heterogeneity across households affects the demand for goods. We deal with different dimensions of heterogeneity, as consumption is undertaken by several types of households, on the one hand, and split up into distinct categories and goods, on the other hand. This is accomplished by means of multiple interlinked equations that take into account the heterogeneous effects across households in different regions and, at the same time, also allow us to determine both total consumption and its distribution across goods (see Figure below).

At the top level of Figure, we have a distinction between durable and non-durable goods. According to (Sarantis & Stewart, 2003), we can expect a relatively stable proportion of durable to non-durable expenditure in the mid-term. Therefore, total household consumption expenditure (Consumption_total_hrt) can be obtained as the sum of durable (Consumption_durable_hrt) and non-durable (Consumption_non_durable_hrt) consumption expenditure:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/8aeda7b3-db64-4cee-9237-e5fe9cf07e53)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/168f7820-8ba6-4af6-bae7-6b6b7d3b27f0)

Figure: Overview of household consumption in WILIAM.

#### Consumption of durables
There are three types of durable goods: housing services (Consumption_Housing_services_rht), appliances (Consumption_Appliances_rht) and vehicles (Consumption_Vehicles_rht), so that the consumption of durables is determined as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/21e75027-d90c-4f03-b7cb-72ee09c38aab)

The consumption of each of the components of durable consumption is calculated by multiplying their respective propensities to consume times the disposable income: 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/478ce8b3-dbf8-484a-8b67-4d90db319d5b)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/5801a1de-6585-4e79-8e23-749c11388748)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/10dba01b-3f90-4bdc-b66c-5d5f04f4edae)

Housing services include actual and imputed rents, as well as other costs for the maintenance and use of the dwelling. In this regard, it is worth clarifying why imputed rents are included as part of households’ consumption expenditure to avoid misinterpretation. National Accounts treat the rental value of the tenant-occupied housing and the imputed rental value of owner-occupied housing as an expenditure. This implies accounting for a hypothetical rent that owners would have paid if they were renting their housing to themselves. The underlying reason for that is to ensure comparability of macroeconomic measures over time and across countries with no distortions associated with fluctuating rental market activity. Moreover, housing services must be distinguished from investment in housing, considered gross fixed capital formation instead of consumption. Keeping these insights in mind, households’ propensity to consume of housing services is obtained as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/4c81fb1d-0856-44fc-bc4f-7cf1a50aeaaf)

where Constant_Housing_services_rh, Beta_Housing_services_1_rh, Beta_Housing_services_2_rh and Delta_buffer_rh are region- and household type-specific parameters. This specification is similar to that of appliances and vehicles. The first three are derived from econometric estimates and have the following interpretations: Constant_Housing_services_rh is a constant that captures different region and household type effects; Beta_Housing_services_1_rh is the income elasticity and Beta_Housing_services_2_rh stand for the wealth effect on expenditure (i.e., the effect whereby households’ consumption grows as the value of their assets – both dwelling and financial portfolios – increase). Wealth accumulation generates confidence in households about their present and future economic stability encouraging consumption, but this effect is softened by indebtedness. Hence, the parameter Delta_buffer_rht=(Housing_stock_rht+Financial_assets_stock_rht)/(Housing_stock_rht+Financial_assets_stock_rht - Loans_stock_rht) serves as a buffer to the wealth effect as households’ debts increase in relation to their assets. 

#### Consumption of non-durables
The consumption of non-durables (i.e., all those items excluded from the durable equations presented above) is determined as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/aec6fbfd-95ad-48ce-ae1c-358c5da175a9)

As shown in the previous Figure, non-durables are split up between energy and non-energy commodities. On the one hand, energy goods are modelled in a very detailed way by incorporating specific equations for different energy demands and connecting them with the energy module.
For all transport related expenditures, i.e., the sum of fuel expenditure for private transport (Consumption_Private_transport_rht) and expenditure in public transport (Consumption_Public_transport_rht), consumption expenditure is derived in three steps. First, total demand for transportation in million passenger-kilometres (pkm) (Total_PassengerKm_hrt) is obtained from the following equation:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/5d8f54b8-799d-45b4-ae76-dfda8f89f7fb)

where Constant_Total_PassengerKm_rh, Beta_Total_PassengerKm_1_rh,  Beta_Total_PassengerKm_2_rh are region and household type-specific parameters obtained from econometric estimates that have the following interpretations: Constant_Total_PassengerKm_rh is a constant that captures different region and household type effects; Beta_Total_PassengerKm_1_rh,  measures the elasticity of total pkm with respect to total expenditure on non-durables, being Price_Non_Durable_rht a price index for these products; and Beta_Total_PassengerKm_2_rh reports the price elasticity of demand for pkm. Note that Price_Transport_rht is a price derived from the weighted sum of the prices of each m mode of transport, such that:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/c1d05f5d-e0ec-4c37-86bf-6984c4f2215f)

where Share_Transport_mode_rhmt refers to the shares of each mode m of transport in total pkm demand and Price_Transport_mode_rhmt denotes prices per pkm for each of the modes of transport (*2).

The total transportation demand is passed to the bottom-up transportation module which computes, among other variables, the demand of public transportation by mode (PassengerKm_Public_transport_rhmt, in million pkm) and the physical energy use for private transportation by fuel (Phy_Energy_Private_transport_rhft, in TJ). These variables are then used by the economic module to compute the expenditure in fuel for private transportation and the expenditure in public transportation. The fuel input by type for private transportation coming from the transport submodule (Phy_Energy_Private_transport_rhftf), is transformed into expenditure in current prices (Consumption_Private_Transport_rhft, in million $) using a set of implicit prices that convert physical energy use into real expenditure (Price_Implicit_Private_transport_rft, in (mill Dollars)⁄TJ) and the price indexes of the different fuels calculated in the production submodule (Price_Private_transport_rft):

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/47642f92-b4c1-4e37-b7b4-1c3e74129d1d)

Similarly, public transportation by mode (PassengerKm_Public_Transport_rhmt) coming from the transport submodule is converted in expenditure in current prices:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/8603cb57-4ab7-45f6-a453-41fe289f7770)

On the other hand, household energy demand for heating/cooling, lighting, appliances etc., is modelled at the level of the single energy categories f: solid fuels, liquid fuels, gas and electricity. The equations for these categories are analogous to the transport equation, but describe expenditure for energy as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/73c4b5e2-3fe0-44a1-89b2-8e426996da6a)

The price of the energy category (Price_HH_Energy_rft) and the efficiency of the building stock for heating (Efficiency_HH_Energy_rt) are both region-specific (*3). Energy expenditure in monetary units is transformed into physical units using implicit prices and prices from the production module.
From the link between the energy module and the household submodule, we can arrive at the amount of money spent on energy and transportation (Consumption_HH_Energy_rhft, Consumption_Private_transport_rhft and Consumption_Public_transport_hrmt). Thus, it is possible to derive the total energy expenditure (Consumption_Non_Durable_Energy_rht) as the sum of all these parts:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/1b365b2f-6496-4deb-a8d3-e5402610efb6)

Given the assumption of full separability between energy and non-energy goods, the total household consumption of non-durable non-energy goods (Consumption_Non_Durable_Non_Energy_rht) can be drawn as a remnant as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/206e4c4c-52a7-4bcc-88ac-28b108959c1b)

These expenditures are distributed among six different non-durable non-energy bundles of goods. In order to allocate the total consumption of non-durable non-energy goods among the different bundles of goods considered, we construct a system of demand equations. Using this approach, we determine the share of a generic bundle of goods m in Consumption_Non_Durable_Non_Energy_rht. Hence, the total expenditure for a generic category of non-energy non-durable consumption (〖Consumption_Non_Durable_Non_Energy_by_category〗_rhmt) is as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/8161f768-8b45-403e-a639-e9a9f48eefcb)

Consumption_Non_Durable_Non_Energy_rht (budget share) for each type of household and region. These weights explain the share of expenditure on each of the different goods as a function of the prices of all bundles of goods and total non-energy non-durable expenditure. 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/a062a5b4-8775-4daa-b08b-7bd325efc0d8)

where Constant_QUAIDS_rhmt, Beta_QUAIDS_1_mn, Beta_QUAIDS_2_m and Beta_QUAIDS_3_m are terms derived from the estimation of a QUAIDS model (Banks et al., 1997) that have the following interpretations: Constant_QUAIDS_rmnt is a constant that captures region and household type effects on the shares of the different bundles of goods; Beta_QUAIDS_1_mn reflects the effects on the budget share of changes in the own and cross-prices of the different bundles of goods m and n; and, Beta_QUAIDS_2_m and n report the effects on the budget share of the change in households’ expenditure on non-energy non-durable goods. Both Price_QUAIDS_1_rht and Price_QUAIDS_2_rhtare price indices calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/add8811f-c457-4bf0-abb6-e6ca0235515f)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/750f48d0-b19c-491e-9a0e-a771e6516993)

As mentioned above, the equations of the household submodule determine consumption in terms of representative households, either one (H=1) or more than one (H>1) depending on each region. Therefore, the vector of consumption expenditure by type of good obtained from the consumption equations for each household type and region must be multiplied by the number of households it represents out of the total households in society (i.e., by its population representativeness). These weights vary over time and are calculated based on information from the economic and socio-demographic modules. Thus, updates of the representativeness of the household types in each region are based on the following data. On the one hand, if H>1, the number of households represented by each of our 60 household typologies varies as a function of demographic and/or economic changes affecting the variables used in their definition. In particular, the socio-demographic module provides, for each region, information on the number of households for 12 different typologies (*4). This information is combined with data on the distribution of income per household type coming from the economic module. Thus, depending on the economic situation and income redistribution, households will move between low- and high-income levels, affecting the demand for goods and services and welfare measures. On the other hand, if H=1, we have only one representative household in the region and, therefore, the data needed is just the total number of households in these regions over the years simulated in WILIAM. This information comes from the demographic module.

The result of the system of equations described in this section is a set of vectors of consumption of 13 categories, for each type of representative households in each region in purchaser pieces Consumption_by_category_rhlt. In order to link these vectors to the IO model, a series of transformation are required. First, the consumption has to be multiplied by the number of households by category in order to get the aggregated consumption by region:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/5965037c-31b5-44b4-8020-bf335f209c6f)

The resulting vectors of aggregated consumption by 13 categories, household type and regions are transformed into vector of household final consumption expenditure by industry (Final_demand_PP_(ri,HFCE,t), which is part of Final_demand_PP_rict) using a set of bridge matrices linking the 13 consumption categories and the 62 industries of WILIAM:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/046df563-363a-4998-bb1c-c11b37e43333)

This vector will be further transformed into a vector of final demand in real terms and basic prices Final_demand_BP_real_(ri,HFCE,t) (see section I-O price model and valuation) and linked to the IO model .

*2 - For private transportation the price index refers to fuel price.

*3 - Another option to deal with prices is combining the energy price and the efficiency variable into one “service” price term.

*4 - Urban single adult with children; urban single adult without children; urban couple with children; urban couple without children; other urban households with children; other urban households without children; rural single adult with children; rural single adult without children; rural couple with children; rural couple without children; other rural households with children; and, other rural households without children.

## The government submodule
The government submodule includes a set of equations which calculate the main components of the government accounts, including the government revenue, expenditure, and the balances and change in the stock of debt. 

The functioning of the government submodule can be summarised in two stages:
1. For every time step, the government makes a prediction of the evolution of nominal GDP and imposes some specific policy objectives for the total revenue to GDP and deficit/surplus to GDP ratios and (by difference) for total expenditure (all in nominal terms).
1. The actual revenue, expenditure, deficit/surplus and change in gross debt are calculated considering the exogenous parameters and the policy variable, as well as the evolution of different endogenous variables in the model.

Thus, the submodule starts with the assumption that the Government of each of the countries/regions of the model (r) forecasts, at the beginning of each time step (year), three key variables:
* The GDP growth for the incoming year: GDP_growth_obj_rt (by the fault is equal to the GDP growth rate in the previous period)
* The objective value for the Deficit/Surplus to GDP ratio: Gov_DeficitSurplus_to_GDP_obj_rt,
* The objective ratio for the total Revenue to GDP ratio:  Gov_Revenue_to_GDP_obj_rt,

These three variables are given exogenously (by default or changed by the user).

These parameters are used to compute government’s objectives in terms of GDP, revenue and budget balance:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/032a4999-69d0-43d1-b390-db17439ba393)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/7e6bd964-3c54-4e25-bba4-823d41cb91ca)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/ed5b4551-5634-4209-a6c6-41908e50d98c)

Once the target values for government deficit/surplus and revenue have been obtained, the total projected expenditure can be calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/259cd87d-15e3-47f9-8c29-e92cfa4d8420)

This variable will be used to calculate some of the components of the government expenditure.

### Government revenue
Next, we describe the equations for the calculation of the different components of the government revenues.
The first component of the government revenues is the ‘Taxes on products, receivable’. This component is linked to the intermediate and final demand of goods and services calculated in the consumption and production submodules. However, the link is not straightforward. First, the values reported in the IO model are in basic prices and, accordingly, the trade and transportation margins are not distributed. Second, the IO framework reports taxes net subsides. Third, due to statistical differences, the taxes net subsidies reported in the IO model do not always exactly match the taxes minus subsides on products from the Government Accounts.

Taking these issues into consideration, the ‘Taxes on products, receivable’ are modelled as follows. First, the taxes net subsides on final and intermediate products are calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/6a0332ee-fce5-4b38-adbb-2b84718e63ad)

As already mentioned, there are some statistical differences between the data in the IO and the data in the Government Accounts. This statistical difference is included in the model to keep the consistency between the two accounting frameworks. The term Taxes_products_Stat_diff_rt is an exogenous parameter that represents the difference between the total taxes net subsides on products reported in the Government accounts and the ones reported in the IO tables.

Then, it follows that the taxes net subsides on products adjusted to Government accounts can be calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/04c8789d-8f88-4a0e-b048-c221400c9b63)

Finally, taxes net subsides are split up, following exogenous structures:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/1d323daa-2653-4e7c-afe0-3bceaf9b6bd8)

The next component of the government revenue is the ‘Other taxes and subsidies on production, receivable’. This component is calculated multiplying the gross output by country and industry from the IO model with the exogenous tax rate: 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/cedbce4f-0c82-464d-b7aa-3ff738ed34fa)

Similarly, taxes net subsides on production are calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/e4d28508-a09c-49bc-a520-621a27421948)

The government property income is the product of the total stock of assets of the government and an exogenous interest rate:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/60201c75-3fb4-440e-9c00-a02599776e98)

Next, ‘Current taxes on income, wealth etc.’ is calculated as the sum of the taxes on the lagged operating surplus from the production submodule, income received by each household (h) and their stock of assets:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/b041d6e9-2ef0-4196-9cd5-23ad86f0cd58)

Net social contributions are calculated as the sum of employers’ and households’ social contribution. Employers’ social contributions are obtained by multiplying the (gross) ‘Labour compensation’ by industry from the labour submodule times the exogenous rate of social contributions:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/1a1ba357-8bf6-455d-acdc-2ee6f3f50429)

Finally, ‘Other Government revenue’ is calculated as a fixed share of total value added:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/2762e46c-a74c-4bfd-9cfa-3bebebf613a3)

The total government revenue is the sum of the components of the Government Accounts:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/271b8904-4808-4b3a-9c63-88c2805572ce)

Now, we can calculate the ratio of government revenue to GDP, which will be used to calculate the error in the next period as for:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/01f6cbbd-b6dc-4a74-a27a-ce30f4d8d720)

### Government expenditure
The equations for the components of the Government expenditure are depicted below.

Subsidies on products and production are calculated as: 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/fc02fe3b-139e-40e7-9d38-2fb4964c798f)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/5ac75966-d41e-4410-b30f-66137413df4c)

Total interest paid by the government is calculated by multiplying the total stock of debt at the beginning of the time step with the interest rate paid for debt:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/d1196523-7a0b-4395-897b-9bbd461ff813)

The actual value of the total social benefits at the end of the period is calculated by multiplying the total number of retired people (from the socio-demographic module) and the unemployed people (product of active population from the socio-demographic module and unemployment rate) with the average (exogenous) annual benefit per person (exogenous):

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/afe1f563-51a1-4f8a-ba3e-bcbe88f6ac5a)

The other expenditure categories (Final consumption expenditure; Gross fixed capital formation; Other current transfers, payable; and Other expenditure) are calculated following exogenous structures over total expected Expenditure:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/357b9d66-402b-4c2f-aeeb-3d3707f6aa80)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/6cb3d529-a64f-410a-aee4-5765920c1b7d)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/c6220080-af38-400c-9324-ea38d9d17c6c)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/1703316f-6b46-4d7d-afaf-b0038146a5d0)

The government final consumption expenditure and gross fixed capital formation are split up by function according to the exogenous COFOG structures:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/7ed7304e-a815-4765-bbf1-793ffc0165ea)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/3d702592-c422-4bc9-a591-01aa700b9b87)

Where the subscript g denotes the COFOG categories.

These two variables are transformed into final demand by industry (in purchaser prices) using exogenous bridge matrices matrix:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/1639f10d-1059-4a1c-ae49-84ee35f0b6e1)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/c0138781-af16-4f23-9964-2c424614cd24)

Note that government investment is part of the vector of total investment (Final_demand_PP_(ri,GFCF)), which includes both private and public investment. The last two equations will be further transformed into vectors of final demand in real terms and basic prices.

Finally, the actual (i.e., not projected) value of total government expenditure at the end of the period is the sum of the components of the government accounts calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/8f125b20-316a-4790-9aa5-5e2fe85e4bbe)

### Total government revenue, expenditure and balance
The difference between the total government revenue and the total government expenditure gives the actual government deficit/surplus at the end of the period (i.e., ‘Net lending (+)/Net borrowing (-)’)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/a1aa523a-590b-46d6-af2f-818f1bb902c7)

 The ratio government deficit/surplus to GDP, used to calculate the error in the next period, is:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/bfc3269b-5a9b-49f6-9641-314cad207531)

The Government balance is transformed into the change in the stock of gross debt by adding ‘Net acquisition (+) of financial assets’, ‘Total adjustments’, and ‘Statistical difference’. The ‘Net acquisition (+) of financial assets’ variable comes from the financial module, while the ‘Total adjustments’ and ‘Statistical difference’ are set exogenously:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/67fb7e1d-38ec-4fc2-9fc8-32d316216f87)

Finally, the resulting stock of government debt at the end of the period is calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/96ad7c9e-abfe-4afa-b74a-f7d9c87ee98f)

This variable will be used in the next period to calculate interest payments.

## The production/firms submodule

### The input-output quantity model
The starting point of the IO quantity model are the equations describing the IO loop between production and demand in the quantity model:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/0c0ca332-2402-41ad-b97c-42aef7dcbe7e)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/cd540dbf-a9bd-4eb3-818b-522cfebe07fe)

These equations are solved using the Leontief Inverse matrix.

On the one hand, the IO model computes the real output (i.e., output in constant prices of 2015) of non -energy industry k of region r in year t as the sum of the domestic intermediate and final demand of its products plus its exports. On the other hand, it computes the total (i.e., domestic plus imported) intermediate inputs produced by the non-energy industry k required by industry j of region r to satisfy its demand being Exo_A_matrix_rijt the matrix of technical coefficients whose element a_rijt represents the inputs of products from industry i required by industry j of region r to produce one unit of output. The elements of this matrix are exogenous except for the case of the demand of products from energy-related industries, for which these coefficients are endogenously calculated from the link with the bottom-up with the energy module. Note that these equations do not compute the output of energy industries and the intermediate demand of energy inputs. The calculation of these variable is described in section where we show the link with the bottom-up energy module.

## International trade submodule
The variable Final_demand_domestic_BP_real_rict, represents the domestic final demand final demand at basic prices (BP) in real terms by final demand category c, and it is calculated as (*5): 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/08f49442-5bcf-430f-8b82-49a42a5ab12f)

Where Final_demand_BP_real_ict is the total (i.e., domestic and imported) final demand at basic prices (BP) in real terms, which components are:
* Final_demand_BP_real_(ri,HFCE,t) household consumption, is a function of income, wealth and prices.
* Final_deman_BP_real_(ri,NPISH,t) consumptions of Non-profit institutions serving households prices (exogenous)
* Final_demand_BP_real_(ri,GGFC,t) government consumption Final_demand_BP_real_(ri,GFCF,t) gross fixed capital formation (endogenous).
* Final_demand_BP_real_(ri,INVNT,t) Change in inventories and valuables (exogenous).

The variable Import_shares_rict represents the share of the final demand that is satisfied with imported goods which is derived from the Armington elasticities calculated for final demand and intermediate products (see Deliverable 4.5) and is calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/7376e64e-f760-4476-b449-73989ab1b4f4)

The domestic intermediates are calculated analogously to the final demand.

The imported final and intermediate demand is defined as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/37b6cb8d-badb-4d8e-adaf-a16a23c98b0e)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/b6d9dc23-95fe-4104-b935-99f7fe0621e3)

Where Import_origin_shares_srit origin shares of trade the trade structure by origin of the base year. 

Finally, the exports of each region r are calculated as the sum of the imports of all the other regions s from region r:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/0d1a271a-cba6-4bcb-adb6-1ac4a42369a8)

*5 - Annex 1 of Deliverable 4.6 shows the equations for the transformation of the final demand from real to nominal terms and from basic to purchaser’s prices.

## Labour submodule
According to the concepts applied in national accounts, this primary distribution of income covers the components of labour compensation (which in WILIAM includes compensation of employees and mixed income), capital compensation and taxes less subsidies on products.

Labour demand in number of hours is calculated on the basis of the relationship between real output and labour productivity by industry:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/29f8bcc3-b746-460a-b1eb-71dea96d588a)

Where L_damage_CC_rate(T)_rit reflects the reduction in labour productivity due to climate change (see Deliverable 4.7) and Labour_productivity_rit is the labour productivity (exogenous).

The labour compensation in nominal terms is then calculated by multiplying the wage per hour by the number of hours:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/55f73a6d-521e-4c64-aced-0914f4f12ad1)

The wage equation defines for each industry i of each region 𝑟 the wages (per hour) as a function of the change in the aggregate consumer price PCP_rt, the change in the industry-level hour productivity Labour_productivity_rit, and the actual unemployment rate in relation to full employment rate:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/73747911-7536-49e8-9525-c0e02fce4d62)

The average wage per hours is:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/3706c170-fc74-4c37-8f0b-250910a79df6)

Employment by industry is caudated as the quotient between the total hours worked and the average hours worked per worker (exogenous):

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/66e70363-7a7d-4710-b017-57018b056a06)

Total employment is calculated summing the employment over all industries:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/53e6f3f5-a4b6-4943-8a04-b03a1ea9347b)

On the other hand, labour supply is a function of the working age population from the demographic module) and the participation rate: 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/664faea8-1301-4f1c-9bb0-0d34108efdf8)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/c5242aa2-9f83-4855-a596-aab22ae75a39)

Finally, unemployment rate is calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/f3d58106-eca0-4e36-be98-732fcf8577a7)

### Value added, gross domestic product and net domestic product
The value added by industry in nominal terms is calculated as the difference between the output minus the intermediate demand and the net taxes on intermediate products:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/1af0beee-f7d7-4a62-adb3-9090fcbd0834)

The gross operating surplus is calculated by subtracting the taxes on production and labour compensation from value added:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/d0af9c1d-a48d-451c-9248-c5b6b73d9d9b)

Finally, we can compute nominal and real Gross Domestic Product (GDP) as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/4a1724d5-d419-474a-bfd1-4b76cb3ab250)

The GDP in real terms is calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/b12b97fd-390b-454c-9d64-c7590bb4d535)

 Where Net_Taxes_products_real_rict are the net taxes on products in real terms which are calculated using the tax rates of the base year (t=0):

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/a4128f3d-7506-4838-a603-71fae7091ba4)

In addition, by subtracting the consumption of fixed capital from the real GDP, we obtain the Net Domestic Product in real terms:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/2b2d3385-7c3d-4428-843d-0e4a48b18d09)

In the context of damages caused by climate change and the impact of mitigation and adaptation policies, this variable can be seen as an alternative to GDP for measuring the aggregate economic impact of different change scenarios, since it considers the losses in the stock of capital due to climate change and, therefore, comprises some wealth and welfare impacts. 

### Gross fixed capital formation and capital stock
This section introduces the new specification for the gross fixed capital formation (GFCF) or investment (for simplification) and the stock of capital. In particular, the WILIAN model goes a step beyond MEDEAS by 1) improving the calculation of the GFCF by industry (*6), 2) linking this variable to the vector of GFCF by product of the final demand of the IO framework, and 3) introducing explicitly the stock of capital as part of the production process.

The starting point of the calculation of GFCF is the capital stock it needs (long-term optimal stock):

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/ae7ad347-939d-41bf-8ad2-60ad818b62fb)

The equation of (actual) capital accumulation in real terms is explicitly defined as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/f9966325-de62-4f61-819d-f5d6dc263119)

where GFCF_PP_real_rit is the real gross fixed capital formation in purchaser’s prices and Consumption_fixed_capital_real_(rit-1) is the consumption of fixed capital in the previous period calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/7597f1fc-8125-4629-b143-e90c58ad022e)

Damage caused by climate change at first reduces the capital stock and can be offset in the next period through capital formation. Therefore, the investment behaviour in WILIAM is specified as in ‘stock adjustment’ models. These 'stock adjustment' models are dynamically specified for the capital stock, i.e., ∆Capital_stock_real_rit is a function of a 'stock adjustment' term: Exo_Capital_stock_adjustment×[Capital_stock_real_(ri t)^*-logCapital_stock_real_rit ] with Exo_Capital_stock_adjustment>0. This term works similar to an 'error correction' model. Since Capital_stock_rit includes the effect of capital consumption due to damages Capital_Damage_CC_it, the term of 'stock adjustment' also determines to what extent the investment compensates these capital stock losses caused by damages. Therefore, the parameter Exo_Capital_stock_adjustment captures both the effects of low capital utilization and damage from climate change. Thus, we can specify an investment equation that contains the ‘stock adjustment’:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/1d171885-10a0-47ed-9c72-138b3d50a232)

Note that for some energy sectors the GFCF is calculated from the bottom-up physical models. In particular, the investment in the different power producing industries is calculated using data from the capacity expansion (MW) computed in the energy submodule, which is transformed into monetary terms. Also, in the case of government GFCF is calculated in the government submodule.

The real GFCF by industry calculated is transformed into a vector of GFCF by type of product using a set of transformation matrices estimated using data from EUROSTAT and EUKLEMS. These matrices show the structure (i.e., type of investment goods) of the GFCF of each investing industry (excluding Government investment). The real GFCF by type of investment good in purchaser’s prices is:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/9e95ca36-3ca1-4547-98d8-394b592e75ff)

These vectors of investment will be further transformed into a vector of final demand in basic prices Final_demand_BP_real_(ri,GFCF,t) and linked to the IO model.

The price of GFCF of each (investing) industry is calculated as the product of the deflator at purchaser’s prices and the matrix of investment structure:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/b6bd3146-bf64-4953-b355-4f3ec7609fd4)

Finally, the capital stock is calculated as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/aa4cc837-6140-490a-9341-6a2cb93735aa)

*6 - In principle, the link between GFCF by industry and the vector of GFCF was intended to be solved by estimating the sectoral GFCF independently from the IO framework, undertaking an analysis based on the microdata provided by the database ORBIS. This proposal has not been taken into account in the end, because a better option was found in the course of the development of the model. This option not only permits to know the GFCF by sector, but also the composition of this variable in terms of types of investment goods.

### The input-output price model and valuation (nominal/real terms, basic/purchaser prices)
The price model includes a mark-up and the costs of capital, labour, intermediate consumption (domestic and imported), and taxes. The capital cost contains the consumption of fixed capital per unit of output. This is defined by the two capital consumption rates (depreciation and damages) and the industry capital formation price index (Price_GFCF_ri) defined through the investment matrix. For the case of labour, the price equation also reflects the effect of CC on productivity (L_damage_CC_rate(T)_rit). The general expression of the price equation (*7) is:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/79ecf5af-0a19-449d-b28e-8d940eef4dbd)

This equation is used to calculate the output prices of all the sectors in WILIAM except the sectors related to material extraction, for which prices are calculated in the materials module.

Prices are also used in the model to deflate variables (i.e., to transform variables expressed in nominal terms to real terms and vice versa). In addition, in the model two different valuation methods for final goods coexist:

* The basic price is the amount receivable by the producer from the purchaser for a unit of a good or service produced as output minus any tax payable, and plus any subsidy receivable, by the producer as a consequence of its production or sale. It excludes any transport charges invoiced separately by the producer.
* The purchaser price is the amount paid by the purchaser, excluding any value added tax or similar tax deductible by the purchaser, in order to take delivery of a unit of a good or service at the time and place required by the purchaser. The purchaser price of goods includes any transport charges paid separately by the purchaser to take delivery at the required time and place.

*7 - This is a simultaneous equation since the price is included in both the left- and right-hand sides. Thus, it has been adapted to be implemented in Vensim®.



### Link economy-energy
This section describes the linkages between the economy and energy modules. Similar linkages are currently under development for the materials and land modules.

As already pointed in previous sections, while non-energy input coefficients are exogenous, the energy-related intermediate consumption are endogenous and depend on the evolution of different variables calculated in the energy module. As a result, the matrix of technical coefficients is an hybrid between static coefficients for the demand of non-energy inputs and dynamic coefficients of the demand of energy inputs. This approach is particularly relevant for the overall consistency of the whole model, since it guarantees that changes in the energy sphere are reflected in the economic sphere and vice versa.

In order to implement this approach, the 62 industries of the WILIAM sector have been separated into two different groups: 43 non-energy-related sectors (k) and 19 energy-related industries (see D4.2). The latter are classified into three categories: energy-extracting industries and industries supplying energy for transformation (e), industries transforming energy inputs into final energy (q) and by households (f). 
The link between the economic and energy modules can be summarised in two steps (the chart in Annex 5, provides a simple graphical presentation of these linkages):

1. The economic module computes the demand of final energy using energy intensities coming from the energy module. This demand of final energy is sent to the energy module.
1. The energy module decides how the final energy is produced. In particular, the energy module calculates the transformation output of each energy-related industry, the inputs for transformation the primary energy production, and the own energy consumption of the energy industries. This information is passed to the economic module and linked to the different parts of the Economy module.

#### From economy to energy
Starting by the first stage, we differentiate two components in the demand of final energy: the intermediate demand by industries and the final demand by components of the final demand. This section only covers the demand of final energy for intermediate uses. The demand of final energy by the final demand (i.e., households) is described in the consumption submodule.

The physical intermediate demand of final energy (in EJ) delivered by energy industry f to non-energy industry k is calculated as the product of the (monetary) output in real terms times the energy intensity:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/b3f24b01-68a3-4dd9-9c57-b087cbae9a28)

The Final_energy_intensity_rfkt is the energy demand of final energy delivered by industry f (e.g., mining of coal and lignite; extraction of peat) per unit of output of non-energy industry k. The products of the industries selling final energy are linked to the final energy categories reported in the energy balances.

The final energy intensities of the different sectors and energy products (〖Final_energy_intensity〗_rfkt) are modelled in the energy module and can be computed from a bottom-up approach ( for those sectors with modelled end-use technological disaggregation) or from a top-down estimation (for the remaining sectors).

The physical intermediate demand of final energy only includes the demand of non-energy sectors (it does not include the energy consumption of energy sectors: e.g., diesel in mining, electricity in power stations, self-consumption of oil distillates in refineries, etc.) and transformation inputs (*8) (e.g., coal in power plants, crude oil in refineries, etc.)).

On the other hand, the monetary intermediate demand of final energy delivered by energy industry f to non-energy industry k is calculated as the product of the physical intermediate demand and the implicit price:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/24c99736-f8be-435a-b81a-3c102ed5657a)

Price_implicit_2015_rfk are the implicit prices and is the ratio between the monetary and physical final energy demand in the base year (2015) and remain constant in the simulations. The implicit prices work as a conversion factor in the model and are used to convert monetary units, in real terms, to physical units and vice versa. Contrarily to implicit prices, market prices change during the simulations and respond to different factors such as scarcity, changes in production costs, taxes, etc.

Finally, the monetary output of the industries selling final energy is calculated as the sum of the monetary intermediate demand of final energy, the domestic final demand from the household submodule and the exports:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/d587931a-ddd0-4f74-abff-f4df4a74181f)

The monetary output of the industries selling final energy is linked to the total output (Output_real_rjt) and calculates the non-energy inputs required by the industries delivering final energy, given the final energy intensities calculated in the energy module.

Note this procedure method allows endogenizing the final energy-related technical coefficients given that they are defined as Intermediate_demand_Mon_rfkt/Output_Mon_k.

*8 - Following the terminology from the Eurostat Energy Balances: https://ec.europa.eu/eurostat/documents/38154/4956218/ENERGY-BALANCE-GUIDE-DRAFT-31JANUARY2019.pdf/cf121393-919f-4b84-9059-cdf0f69ec045.

#### From energy to economy
In the second step, the energy module calculates the transformation inputs (Input_Transf_rnpt) by type of energy (n: transformation input, p: transformation process) required to satisfy the final energy demand coming from the economic module. This information is passed to the economic module as follows.

First, the physical inputs by energy type and transformation process coming from the energy module has to be converted into the industry classification of the economic module. This conversion results in the physical intermediate demand of energy by the industries transforming energy inputs into final energy:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/a616850b-ed37-4b36-9c0a-267f134bf3fa)

Where Correspondence_Input_rnpeqt are correspondence matrices (i.e., matrices with ones and zeroes) of appropriate dimension used to convert the energy flows from the classification of the energy module to the classification of the economic module.

Similarly, the physical own consumption of final energy by type and transformation process coming from the energy module has to be converted into the industry classification of the economic module. This conversion results in the physical intermediate demand of final energy by the industries transforming energy inputs into final energy:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/42169ed0-61d8-46d3-816f-2c3c6c901c8a)

The physical intermediate demand of the industries transforming energy inputs into final energy is converted into monetary units using implicit prices:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/8352b4c5-8545-47c3-a770-41f44cbbfe47)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/270c3f60-3675-407b-9079-effa4f7c068e)

In the above equation, q is the industry which demands (in this case transformation), e is the industry which supplies the energy to be transformed and f is the industry supply final energy for the own consumption of the energy transformation sector. 

Again, this method allows endogenizing the energy-related technical coefficients given that they are defined as Intermediates_real_reqt/Output_real_rqt and Intermediates_real_rfqt/Output_real_rqt

Finally, the output to the energy-extracting industries is the sum of the domestic intermediate demand of the industries transforming energy inputs into final energy, plus the direct sales of final energy products of the energy-extracting industries plus exports:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/e8394591-48fa-423f-8ef2-0b2b667175b3)

The monetary output of the energy-extracting industries is linked to the total output (Output_real_rjt).

The physical own consumption of final energy-extracting industries is calculated as

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/9518ddf8-1e07-4322-82be-6df53502b769)

The physical intermediate demand of the energy-extracting industries is converted into monetary units using implicit prices:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/b8872377-0b52-425c-8811-f617818ee768)





# The Finance submodule

## General description
The Finance submodule of the WILIAM model aims to simulate the evolution of household wealth over time. In doing so, it affects their demand decisions and imposes financial constraints on the purchase of vehicles and housing. This submodule can simulate scenarios in all 35 WILIAM regions. For most European regions the submodule is disaggregated into 60 household types (as explained in the section on the Economy module). For those where no data were available, a single representative household has been used. 

Depending on the accumulated assets and liabilities, the property income that households receive or pay is calculated. This property income in turn serves to calculate households' disposable income, which is used to calculate gross savings that will change households' assets and liabilities, thus closing the feedback loop between the Finance and Economy modules.

On the other hand, there is a specific connection with transport so that the Finance submodule serves as a constraint to vehicle purchase. There are two key scenario parameters in this regard: the ratio of maximum annual loan payment over disposable income and the maximum years to repay a loan. These parameters, together with the interest rate on household liabilities, make it possible to calculate a maximum obtainable financing that restricts the purchase of cars if they cannot be financed with own resources and the indebtedness is above the maximum obtainable financing. The demand for cars also enters into the calculation of gross savings, closing a feedback loop between finance and transport. The representation of the relationships of the Finance submodule with other modules is shown in the following Figure.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/c5f495c9-90d4-4b3d-ba7b-465739f7adb4)

Figure: Financial submodule relationships with other modules and submodules.

## Methodological approach
The main equations of the model are represented below. The units of the model variables are $ for flows and $/year for stocks. First, the net wealth (_NW_) of a period is that of the previous period plus gross savings (_S_), plus the revaluation (_rev_) of real assets, less the depreciation (_dep_) of those assets. Given a certain ratio of liabilities to assets. (_c_), the net wealth and the amount of household assets and liabilities are as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/db20978d-23f3-48f4-83c8-089e20692116)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/eb067254-cd29-4863-b3ba-b141fb0e0c1e)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/7fbe0dc1-8e83-4215-8353-ed74a3b4fd96)

On the other hand, the stock of all assets and liabilities accumulated over time generates income and payments derived from ownership according to their interest rate.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/17cf096f-4177-456b-bc3d-8eccc900a119)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/780ff284-e2cf-485c-aa27-fcf4fc0c0c85)


The interest rate is calculated by adding the government interest rate (which is taken as the base) a mark-up calculated using historical data.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/82f56b8d-5ede-4855-b5c8-93db20f56e7d)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/5edf1bc1-87bc-4123-84b5-c7aa40a67d32)

It is a maximum level of indebtedness that serves to restrict the demand for vehicles in the Transport submodule. First, the maximum payment that households can make annually for interest payments (_mlp_) and debt repayments is calculated (this maximum payment is taken to be a certain percentage, _p_, of disposable income). Then, using this maximum payment, the interest rate on the debt and the maximum number of years to repay the debt (_y_), the households’ maximum financing obtainable (_mfo_) is calculated. Once this maximum amount is reached, they can only buy vehicles with their disposable income and not by borrowing.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/16b74ef1-d2ab-48ed-873f-52bbba1c6858)
![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/3f9fb552-f1ca-494e-9e74-16b77dcce672)


# Data sources
In this subsection specific data sources for calibration and validation processes of the module will be presented. 

## Data for the household/consumption submodule
For EU countries:
* Micro-data surveys:
  * European Union Statistics on Income and Living Conditions (SILC)  from Eurostat (https://ec.europa.eu/eurostat/web/microdata/european-union-statistics-on-income-and-living-conditions); 
  * Household Budget Survey (HBS)  from Eurostat (https://ec.europa.eu/eurostat/web/household-budget-surveys);  
  * Household Finance and Consumption Survey (HFCS)  from European Central Bank (https://www.ecb.europa.eu/pub/economic-research/research-networks/html/researcher_hfcn.en.html).
* National Accounts:
  * Non-financial transactions from Eurostat ([nasa_10_nf_tr](https://appsso.eurostat.ec.europa.eu/nui/show.do?dataset=nasa_10_nf_tr&lang=en)).
  * Final consumption expenditure of households by consumption purpose (COICOP 3 digit) from Eurostat ([nama_10_co3_p3](https://appsso.eurostat.ec.europa.eu/nui/show.do?dataset=nama_10_co3_p3&lang=en)).
* Other secondary sources:
  * Financial balance sheets from Eurostat ([nasa_10_f_bs](https://appsso.eurostat.ec.europa.eu/nui/show.do?dataset=nasa_10_f_bs&lang=en)).
  * Balance sheets for non-financial assets from Eurostat ([nama_10_nfa_bs](http://appsso.eurostat.ec.europa.eu/nui/show.do?dataset=nama_10_nfa_bs&lang=en)).
  * Population change - Demographic balance and crude rates at national level from Eurostat ([demo_gind](http://appsso.eurostat.ec.europa.eu/nui/show.do?dataset=demo_gind&lang=en)).
  * HICP (2015 = 100) - annual data (average index and rate of change) from Eurostat  ([prc_hicp_aind](https://appsso.eurostat.ec.europa.eu/nui/show.do?dataset=prc_hicp_aind&lang=en)).
  * Gross efficiency heat and gross efficiency transport index from Odyssee database (https://www.indicators.odyssee-mure.eu/energy-efficiency-database.html) 
  * Prices of natural gas and electricity (2015) from Eurostat ([nrg_pc_h](https://ec.europa.eu/eurostat/web/energy/data/database)).
  * Prices of fuels (2015) from Weekly Oil Bulletin (https://ec.europa.eu/energy/data-analysis/weekly-oil-bulletin_enhttps://ec.europa.eu/eurostat/web/energy/data/database).
  * Passenger kilometres per mode and country: Global Transportation Demand Development with Impacts on the Energy Demand and Greenhouse Gas Emissions in a Climate-Constrained World, School of Energy Systems, LUT University, Finland, https://doi.org/10.3390/en12203870 (Khalili et al., 2019)
* For non-EU countries: 
  * National Accounts:
  * Final consumption expenditure of households from OECD (https://stats.oecd.org/Index.aspx?DataSetCode=SNA_TABLE5).
  * 14A. Non-financial accounts by sectors from OECD (https://stats.oecd.org/Index.aspx?DataSetCode=SNA_TABLE14A). 
* Other secondary sources:
  * Households' financial assets and liabilities from OECD (https://stats.oecd.org/Index.aspx?DataSetCode=QASA_7HH). 
  * Households and NPISHs final consumption expenditure from World Bank (https://data.worldbank.org/indicator/NE.CON.PRVT.ZS). 
  * Global Consumption Database from World Bank (https://datatopics.worldbank.org/consumption/home).

## Data for the government submodule
Regarding the Government submodule, the main data sources for the parametrisation in the government submodule are Eurostat, OECD and IMF: 
* Annual government finance statistics (code gov_10a) from EUROSTAT (https://ec.europa.eu/eurostat/data/database): 
  * Government revenue, expenditure and main aggregates (gov_10a_main)
  * General government expenditure by function (COFOG) (gov_10a_exp) 
  * Main national accounts tax aggregates (gov_10a_taxag) 
  * Annual financial accounts for general government (gov_10a_ggfa) 
  * Government deficit/surplus, debt and associated data (gov_10dd_edpt1) 
  * Transition from the deficit/surplus to the change in debt (gov_10dd_edpt3) GOVERNMENT SUBMODULE 12 / 16
* General government accounts from the Annual National Accounts of the OECD (https://stats.oecd.org/): 
  * Taxes and social contributions receipts 
  * Government expenditure by function (COFOG) 
  * Government deficit/surplus, revenue, expenditure and main aggregates 
* Financial Accounts of the OECD (https://stats.oecd.org/ ): 
  * 610 - Financial accounts - consolidated - SNA 2008
  * 710 - Financial balance sheets - consolidated - SNA 2006 
* Supply-and Use Tables from the Annual National Accounts of the OECD (https://stats.oecd.org/): 
  * 30 - Supply at basic prices and its transformation into purchasers' prices 
  * 40 - Use at purchasers' prices 
  * 43 - Use at basic prices 
  * 44 - Valuation matrices 
  * OECD Inter-Country Input-Output (ICIO) Tables (https://www.oecd.org/sti/ind/inter-country-inputoutput-tables.htm) 
  * Global Debt Database form the International Monetary Fund https://www.imf.org/external/datamapper/datasets/GDD)

## Data for the firms/production submodule
The core data of the firms/production submodules is the WILIAM MRIO database. This database includes a set of MRIO tables, socioeconomic and environmental accounts which have been built combining information from the ICIO, EXIOBASE and Eora databases. In particular, the EXIOBASE and Eora datasets have been used to disaggregate some of the industries of the ICIO. Accordingly, we have proceeded to disaggregate in the ICIO those industries more relevant for the analysis of decarbonisation pathways such as primary industries, energy sector or transportation. This facilitates the connection with the land, the materials and the energy modules. The outcome of the whole process is a classification that eventually includes 62 sectors (see Table).

The information of the WILIAM-MRIO database has been complemented with data from the EU KLEMS and WORLD KLEMS databases. This information has been used to estimate/calculate some parameters of the firms/production submodule.

Table. WILIAM and NACE Rev. 2 sectors.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/ffdefffc-97e9-4e73-a219-030f70cfa9d1)

## Data for the international trade submodule
For the case of parametrization of the international trade submodule the data for estimating Armington elasticities have been collected from the World Input Output Database (WIOD). The WIOD comprises as set of time series (2000-2014) of supply, use and MRIO tables for 56 industries (and 56 products in the case of the supply and use tables) and 43 countries plus the rest of the world as an individual region. The WIOD also contains a set of socioeconomic accounts including, among other information, data on deflators. In the next lines we will detail the data treatment for imports and domestic consumption as well as for deflators.

We use the following information from the cited database:

1. International use tables from the WIOD: these tables provide, for each of the users in the Input-Output (IO) framework (industries and final demand components), information on the intermediate and final use of domestic and imported products expressed in millions of current US dollars. In the case of imported products, the use tables report the country of origin and in “free on board prices” (fob) prices. These prices have been transformed to “cost insurance and freight” (cif) prices by distributing the row of “International trade and transportation margins” proportionally across imported goods and countries. 
1. Deflators Socio-Economic Accounts from the WIOD: we have also used the deflators of the Gross Domestic Output (GO_PI) and the Value Added (VA_PI) for the creation of the price variables. The deflators of the Gross Domestic Output have also been used for deflating the intermediate and final use of domestic and imported products from the WIOD and ICIO datasets. These deflators are reported by industry and have been transformed to product deflators, using de markets shares of the supply table, in order to deflate the use tables of WIOD which are product by industry. Note that these deflators are only available for the 43 WIOD countries, therefore the analysis with the ICIO database will be limited to the 43 countries that are included in both databases.

Information on sectoral production Socio-Economic Accounts from the WIOD: Data on intermediate inputs and gross output production by sector, country and year has been obtained from Socio Economic Accounts. As this data is expressed in local currency in local terms, it has been converted to constant U.S dollars for the year 2000.

For bilateral trade data (gravity equation) we have used data from WIOD as well as from ICIO(OECD) and deflation procedure as for the estimation of Armington elasticities, although now the prices of imports are country specific (for the first node we used a single price per product). For prices, we will employ the information already created in the first node for the sectoral domestic price as well as for the aggregated import price.
Regarding the data sources and data collection for the additional covariates for the gravity equation data regarding GDP, GDP per capita, Free trade agreements, common official language, tariffs and distance have been obtained from a squared gravity dataset available at the Centre d´Études Prospectives et d´Information Internationales (CEPII) (Head & Mayer, 2013). 

## Data for the labour submodule
Regarding the labour market submodule, the three main data sources for the econometric analysis are: (i) EUKLEMS database (2019 release), (ii) EUROSTAT and (iii) OECD. EUKLEMS database (Stehrer et al., 2019) provide industry level data for hourly productivity of employees, hourly compensation to employees and socio demographic variables. offering data for the EU27 countries, Japan and USA. National accounts compile data on industry level real gross output (GO_Q in EUKLEMS code), number of hours worked by employees (H_EMPE) as well as compensation of employees (COMP) at current prices among other variables of interest from the year 1995 up to 2017. Labour accounts of EUKLEMS offer data on employment share over the active population by socio demographic groups, namely, young, medium age, old, low-skilled, medium-skilled, high-skilled, female and male workers. In this case, data goes from 2008 up to 2017 although Belgium and Japan provide data since 1999 and 1995 respectively. Data for the United States is provided at the aggregate level, with data available at the industry level. Regarding data coming from national accounts, industry disaggregation in higher than it is for labour accounts. On the other hand, there is no data availability on real gross output for UK, Bulgaria, Cyprus, Spain, Ireland, Malta and Lithuania. Furthermore, variables coming from Labour accounts only present data for aggregated industries while national accounts provide a wider industry disaggregation for manufacturing and service-related activities. National accounts provide data on 43 industries while labour accounts compiles to 18 industry categories in an upper level of aggregation.

For the unemployment term, data for effective unemployment rate and natural rate of unemployment (NAIRU) are obtained from the AMECO database at EUROSTAT, that covers relevant databases for macroeconomic modelling of the EU countries. In this case, annual data for EU27 countries and non-EU countries as Montenegro, North-Macedonia, Serbia, Turkey, Iceland, Norway, Switzerland, Australia, New Zealand, Australia and United States is provided for the years 1995 to 2019. Besides that, other general aggregate variables are used. That comprises the inflation rate or consumer price index (for P_(k,t)^CP) which is obtained from OECD database (Consumer price indices (CPIs) - Complete database, (https://stats.oecd.org/) and goes from the year 1995 to 2018. This last variable is specified as an index with base or reference year being set up at 2015.






## Data sources for the Finance Submodule
Data for EU countries are from Eurostat: https://ec.europa.eu/eurostat/en/web/main/data/database. For regions outside the European Union, an extrapolation has been made based on population and financial values of households in low-income countries in Europe.

# Implemented policies
In this section we list some of the policies parameters of the economic module.
* Interest rate paid for debt (units: rate).
* Exogenous Government deficit/surplus to the GDP.
* Average hours worked per worker (units: millions).
* Tax rate on operating surplus (benefits) (units: rate).
* Net tax rate on output (units: rate).
* Tax rate on products of the base year (t=0) (units: rate).
* Tax rate for domestic products (units: rate).
* Tax rate for imported products (units: rate).
* Tax rate on income by region, household type and year (units: rate).
* Tax rates on wealth respectively (units: rate).
* Base interest rate (interest rate of government debt).
* Ratio of maximum annual loan payment over disposable income.
* Maximum years to repay a loan.




# Key outputs
* Change in the stock of gross debt.
* Effect of capital consumption due to damages.
* Actual capital stock in real terms.
* Consumption of appliances.
* Consumption of durable goods by region.
* Household energy demand by fuel.
* Consumption of housing services.
* Expenditure on energy and transportation.
* Total household consumption of non-durable non-energy goods.
* Consumption of non-durable goods.
* Expenditure in current prices for private transport.
* Total expenditure for private transport.
* Expenditure in current prices for public transport.
* Total expenditure in public transport.
* Total consumption.
* Total consumption of vehicles in real terms.
* Consumption of vehicles.
* Consumption by category.
* Disposable income.
* Total employment (units: thousands).
* Employment (units: thousands).
* Exports in real terms.
* Final demand in real terms at basic prices.
* Final demand in real terms at purchaser prices.
* Gross Domestic Product in real terms.
* Real gross fixed capital formation at purchaser prices.
* Ratio of government deficit/surplus to GDP (units: rate).
* Government actual deficit/surplus at the end of the period.
* Actual value of government expenditure at the end of the period.
* Government revenue.
* Gross operating surplus in real terms.
* Gross value added in real terms.
* Imports in real terms.
* Labour compensation in real terms.
* Net Domestic Product.
* Output in real terms.
* Consumer price index (units: index).
* Production price (units: index).
* Unemployment rate (units: rate). 
* Households' capital stock
* Households' financial assets
* Households' financial liabilities
* Households' property income paid
* Households' property income received
* Households' net wealth

# References
* Auerbach, A. J., & Gorodnichenko, Y. (2012). Measuring the Output Responses to Fiscal Policy. American Economic Journal: Economic Policy, 4(2), 1–27. https://doi.org/10.1257/pol.4.2.1
* Böhringer, C., García-Muros, X., & González-Eguino, M. (2019). A Progressive Environmental Tax Reform for Spain. Economics of Energy & Environmental Policy, 8(2), 141–160. https://www.jstor.org/stable/26780610
* Campbell, J. Y., & Mankiw, N. G. (1991). The response of consumption to income: A cross-country investigation. European Economic Review, 35(4), 723–756. https://doi.org/https://doi.org/10.1016/0014-2921(91)90033-F
* Capellán-Pérez, I., de Blas, I., Nieto, J., de Castro, C., Miguel, L. J., Carpintero, Ó., Mediavilla, M., Lobejón, L. F., Ferreras-Alonso, N., Rodrigo, P., Frechoso, F., & Álvarez-Antelo, D. (2020). MEDEAS: a new modeling framework integrating global biophysical and socioeconomic constraints. Energy & Environmental Science, 13(3), 986–1017. https://doi.org/10.1039/C9EE02627D
* Carroll, C. D. (1996). Buffer-Stock Saving and the Life Cycle/Permanent Income Hypothesis. National Bureau of Economic Research Working Paper Series, No. 5788. https://doi.org/10.3386/w5788
* Carroll, C., & Kimball, M. (1995). On the Concavity of the Consumption Function. https://EconPapers.repec.org/RePEc:wpa:wuwpma:9503003
* Eggertsson, G. B., & Krugman, P. (2012). Debt, Deleveraging, and the Liquidity Trap: A Fisher-Minsky-Koo Approach*. The Quarterly Journal of Economics, 127(3), 1469–1513. https://doi.org/10.1093/qje/qjs023
* Fisher, J. D., D. S. Johnson, T. M. Smeeding and J. P. Thompson (2020), “Estimating the Marginal Propensity to Consume Using the Distributions of Income, Consumption, and Wealth”, Journal of Macroeconomics, Vol. 65.
* Jappelli, T., & Pistaferri, L. (2020). Reported MPC and Unobserved Heterogeneity. American Economic Journal: Economic Policy, 12(4), 275–297. https://doi.org/10.1257/pol.20180420
* Kratena, K., Streicher, G., Salotti, S., Sommer, M., & Valderas Jaramillo, J. (2017). FIDELIO 2: Overview and theoretical foundations of the second version of the Fully Interregional Dynamic Econometric Long-term Input- Output model for the EU-27. https://doi.org/10.2760/313390
* D. Krueger, K. Mitman, F. Perri, (2016). Macroeconomics and Household Heterogeneity. Editor(s): John B. Taylor, Harald Uhlig, Handbook of Macroeconomics, Elsevier, Volume 2, Pages 843-921. https://doi.org/10.1016/bs.hesmac.2016.04.003. 
* Luengo-Prado, J. M. (2006). Durables, nondurables, down payments and consumption excesses. Journal of Monetary Economics, 53(7), 1509–1539. https://doi.org/https://doi.org/10.1016/j.jmoneco.2005.05.010
* Sarantis, N., & Stewart, C. (2003). Liquidity constraints, precautionary saving and aggregate consumption: an international comparison. Economic Modelling, 20(6), 1151–1173. https://doi.org/https://doi.org/10.1016/S0264-9993(02)00080-9
* United Nations. (2010). System of National Accounts 2008. United Nations. https://doi.org/10.18356/4fa11624-en
* van de Ven, D.-J., González-Eguino, M., & Arto, I. (2018). The potential of behavioural change for climate change mitigation: a case study for the European Union. Mitigation and Adaptation Strategies for Global Change, 23(6), 853–886. https://doi.org/10.1007/s11027-017-9763-y










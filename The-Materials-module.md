1. [General description](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#general-description)

2. [Submodules](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#submodules)
   
   * 2.1 [Fossil fuel submodules](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#fossil-fuel-submodules)
      
     * 2.1.1 [Crude oil submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#crude-oil-submodule)
      
     * 2.1.2 [Natural gas submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#natural-gas-submodule)
      
     * 2.1.3 [Coal submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#coal-submodule)
   
   * 2.2 [Metal submodules linked to economy](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#metal-submodules-linked-to-economy)
      
     * 2.2.1 [Copper submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#copper-submodule)
      
     * 2.2.2 [Aluminium submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#aluminium-submodule)
      
     * 2.2.3 [Iron submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#iron-submodule)
      
     * 2.2.4 [Nickel submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#nickel-submodule)
      
   * 2.3 [Uranium submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#uranium-submodule)
   
   * 2.4 [Material requirements of green energy technologies](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#material-requirements-of-green-energy-technologies)

3. [Methodological approach](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#methodological-approach)
  
   * 3.1 [Equations for the metal module](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#equations-for-the-metal-module)
      
     * 3.1.1 [Iron, Copper, Aluminium and Nickel module](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#iron-copper-aluminium-and-nickel-module)
  
   * 3.2 [Most relevant equations for the fossil fuel module](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#most-relevant-equations-for-the-fossil-fuel-module)

4. [Data sources](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#data-sources)
   
   * 4.1 [Data sources for the fossil fuel module](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#data-sources-for-the-fossil-fuel-module)
   
   * 4.2 [Data sources for the metal modules](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#data-sources-for-the-metal-modules)
   
   * 4.3 [Data sources for the Uranium and material requirements of green energy technologies modules](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#data-sources-for-the-uranium-and-material-requirements-of-green-energy-technologies-modules)

5. [Implemented policies](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#implemented-policies)

6. [Key outputs](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#key-outputs)

7. [References](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Materials-module#references)

# General description
The Materials module is structured into (1) the Metal submodules (Fe, Cu, Ni and Al), (2) the Fossil fuels submodules (natural gas, crude oil, and coal) the (3) Uranium submodule, and (4) the submodules of Material requirements of green energy technologies (for solar PV, wind onshore, wind offshore and electric batteries). The Figures included in the desciption present the relationship to other modules of WILIAM.
 
The Metals and Fossil fuel submodules (1-2) work in one global region and mainly interact with the Economy and Energy modules of WILIAM. The main purpose of the Materials module is to model the extraction, and availability of resources and their prices. The price signal is than delivered to the Economy module. In the case of the Fossil fuels submodules, the price signal is part in the calculation of a final energy demand, which is delivered to the Energy module. The Energy module calculates how the final energy demand will be met (different energy technologies) and calculates the primary energy demand by commodity, which is delivered back to the Fossil fuel submodule. In the case of the metals the prices calculated in the Metal submodules, they are linked to the Economy module, where a certain price triggers a certain level of economic activity (calculating final demand), the final demand in monetary units is translated back into material demand (physical units) for different metals. 

For uranium (3), an approach based on depletion curves identified in the literature was applied. Depletion curves represent extraction levels compatible with geological constraints as a function of time, which are adapted since uranium demand in WILIAM is endogenous. Hence, there is no feedback with economy for uranium, but just material-energy feedback which constrains nuclear capacity expansion and use when uranium reaches maximum physical extraction. For each of the key “green” technologies, most representative technologies in the market were selected, considering their present and foreseen performance.

The submodules of Material requirements of energy technologies (4) cover two main objectives: first, they are the basis for the computation of the endogenous and dynamic EROI of the green technologies (cf. section, 4.9.5; second, they allow to compare the cumulative primary demand of minerals for green technologies with current estimated mineral endowments (reserves and resources).

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/7812f2f6-9718-4e90-95cd-faddb7bc86a0)

Figure: Overview of the Materials Submodules with linkages to other modules of WILIAM.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/6a637471-57b5-4e5a-97b4-e4f6dbcf7f61)

Figure: Relation of fossil fuel module with the rest of the WILIAM model.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/10955a22-024a-40a4-bc50-43a743bde6f0)

Figure: Relation of the Metals Submodules with the rest of WILIAM.

# Submodules

## Fossil fuel submodules
The Fossil fuel submodule in WILIAM consist of three submodules crude oil, natural gas and coal. Their objective is to encapsulate the numerous factors impacting fossil fuel supply: resources, reserves, exploration investments, extraction capacity, actual production, and prices. This module interacts with the Energy and Economy modules, (see previous Figures), through a feedback loop based on price and quantity. This cycle initiates in the Economy module, where the demand for 62 goods/services and 35 regions—corresponding to a specific fossil fuel price level—is calculated. This data is relayed to the Energy module, which successively computes final energy demand, operations of diverse energy transformation technologies, which then are resulting in primary energy demand of crude oil, coal, and natural gas. The latter integrates with the Fossil fuel submodule, interacting with supply to determine a new price, production capacity investments, and alterations in resources and reserves. Prices are dictated by the tension between supply and demand: as the disparity between demand and supply grows/shrinks, prices fall/rise. The new price loops back into the Economy module at the next time step, impacting goods and services prices via the supply chains of the multi-regional input-output model. Different households across the 35 regions respond to these price alterations based on a predefined set of income and price elasticities. Trade structures also shift due to the changing price ratio between domestic and imported goods. Ultimately, fossil fuel price fluctuations influence the level and composition of demand for the 62 goods/service types, affecting various aspects of the Economy module—production, investment, wages, employment, income, profits (including from oil extraction), government revenue, and expenditure. These economic alterations subsequently feedback into the Energy and Materials modules. In essence, the link between the energy, materials and economy submodule operates on a demand-price mechanism, where an elevated price 1) decreases fossil fuel demand (due to the economy-energy linkage) and 2) provokes investment in extraction capacity expansion, constrained by available resources and increasing depletion rates. A general overview of the structure of the fossil fuel submodule is displayed in the Figure below.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/47cd8a5d-22d1-47c6-a057-e78cc2cd3ca8)

Figure: General structure of the fossil fuel submodule.

### Crude oil submodule
The oil submodule is developed to compute the oil extraction and oil price the general structure is similar to the structure illustrated in the previous Figure. The oil extraction and oil price are modelled on a global level. Oil demand is coming as an input to the oil submodule from the Energy module of WILIAM as a demand for primary Energy in EJ per year. The values of the Energy module get converted into barrels and are used to compute the current oil price depending on the tension between supply and demand. The oil price is sent to the Economy module to compute the final energy demand for the following timestep, this information is passed to the Energy module where in the energy transformation chain a calculation of the final energy demand to the primary energy demand is taking place. The newly calculated primary energy demand is than passed to the again to the oil submodule. The Figure of the General module structure describes in detail the fossil fuel submodules. It is divided into three different sections; extraction of fossil fuels (here oil), which covers the oil resources, oil reserves, cumulatively extracted oil and the ultimately recoverable resources. The second section covers the supply, demand, fossil fuel price (here oil). The third section covers the investment in fossil fuel (here oil) extraction infrastructure, in the case of oil the investment in extraction infrastructure takes place in form of investment in oil wells, which is compared to the historical well count for the time frame of 2005 to 2020, and also accounts for wells that are getting depleted.

### Natural gas submodule
The gas submodule has been designed to calculate gas extraction and determine the gas price on a global scale (as depicted in the general overview of the fossil fuel module, see Figure of the General module structure). Demand for natural gas is introduced to the natural gas module from WILIAM's Energy module, inform of primary Energy in Exajoules (EJ) per year. The natural gas price is calculated in $ per million Btu, based on the tension between supply and demand. The calculated gas price is relayed to the economic module, which computes the final energy demand for the subsequent timestep. This data is then routed back to the Energy module where, within the energy transformation processes, the final energy demand is retranslated into the primary energy demand. This recalculated primary energy demand is subsequently reintroduced to the gas submodule. The comprehensive structure of the gas submodule is illustrated in the Figure of the General module structure, which illustrates the general structure of the fossil fuel module. It is divided into three distinct sections. The first section deals with the extraction of gas, covering aspects such as gas resources, gas reserves, cumulative gas extraction, and the ultimately recoverable resources. The second section delves into the supply and demand dynamics of gas, the gas price, and investment geared towards gas extraction infrastructure. Finally, the third section pertains to the gas extraction infrastructure, including the operation of active extraction capacity and the process of extraction capacity depletion. Here the extraction capacity got matched with the historical extraction, since there was not the same quality of data available regarding active producing wells like in the oil module. 

### Coal submodule
The Coal submodule has been designed to calculate coal extraction processes and establish the coal price at a global level (see general structure of fossil fuel module). The demand for primary Energy, expressed in Exajoules (EJ) per year, is supplied to the coal model by WILIAM's Energy module. These energy values are recalculated into tonnes and serve in computing the current coal price per ton, governed by the interplay between supply and demand forces. This calculated coal price is then transferred to the Economy module to calculate the subsequent timestep's final energy demand. This information is rerouted to the energy module, wherein the energy transformation chain translates the final energy demand back into primary energy demand. The re-evaluated primary energy demand is then fed back into the coal submodule. The structure of the coal submodule is outlined in the Figure of the general structure of the fossil fuel module. The coal module is sectioned into three parts; the first part entails coal extraction, covering coal resources, coal reserves, and cumulatively extracted coal. Coal resources, reserves and active mines are separated into hard and brown coal following the classification of Rogner et al., 2012, these coal resource and reserve stocks are separated into the categories, hard and brown coal. This section also incorporates the ultimately recoverable resources. The second part revolves around the supply and demand dynamics of coal, the pricing of coal, and investments made towards coal extraction infrastructure (mines). The mines and investment towards the mines are also divided into the two categories hard and brown coal. The final part in yellow focuses on the physical infrastructure for coal extraction, comprising active mines (separated into hard and brown coal mines) and those nearing depletion.

## Metal submodules linked to economy
The Metal module consist of the submodules of (Fe, Al, Cu and Ni) and is a System Dynamics module based on mass balance expressed through differential equations. Metal mining's basic driving mechanism originates from profitability and the availability of a mineable reserve, as used in the model. This factor is influenced by mining costs, capital costs, and ore grade.

The mining process of Cu, Al, Fe and Ni differs, some of the metals are just mined from primary sources like iron and aluminium while others such as nickel and copper are also mined from secondary metals as a co-product, adding another dimension to the extraction process.

In the module, some metals are divided into up to six ore qualities: rich quality, high-quality, low quality, ultralow quality, trace quality and ocean ore grade quality, while other metal like Al are only divided into two ore grade qualities.
 
The higher the quality the higher the metal content in the host material. A higher quality is also associated with lower cost for extraction and production of metal. A lower ore grade implies that more rock must be moved to mine the metal, meaning that a higher metal price is needed to maintain production levels. The price must exceed production costs and is determined by supply and demand tension. Supply encompasses the amount of metal moving to the market plus the amount of metal in the market stock, with demand coming from the Economy module. The quantity in the trade market depends on the balance between metal production deliveries and the amounts recycled from metal scrap. This profit is driven by the metal price and the amount extracted, offset by extraction costs. The price in the module is based on econometric estimations and is calibrated to follow the trend of the historical price. For metal extraction to continue, profit must exceed production costs.

There are two possible setting for the recycling rate, in one setting, the price also drives the urge for metal recycling (price affecting the recycling rate), in the second setting the user has the option to set an exogenous recycling rate. The price of metal is linked to the Economy module, corresponding to the sectors 'IRON/ ALUMINIUM/ COPPER or NICKEL MINING. Demand comes from historical data for the timeframe from 2005 until 2015 and from the Economy module from 2015 onwards (sum of ''IRON/ ALUMINIUM/ COPPER or NICKEL MINING recalculated from monetary to physical units).

Based on the demand, the Metal module calculates the available metal and its price. The new price then feeds back into the Economy module at the next time step, impacting goods and services prices via the supply chains of the multi-regional input-output model. Different households across the 35 regions respond to these price changes based on a predefined set of income and price elasticities. Trade structures also shift due to the changing price ratio between domestic and imported goods. Ultimately, metal price fluctuations influence the level and composition of demand for the 62 goods/service types, affecting various aspects of the Economy module—production, investment, wages, employment, income, profits (including from metal mining), government revenue, and expenditure. These economic changes subsequently lead to the calculation of new metal demand, which feeds back into the corresponding Metal submodules.

### Copper submodule
The Figure included in this submodule, presents a simplified flow chart for copper. The Copper submodule is a System Dynamics model based on mass balance expressed through differential equations. The most relevant stocks and flows of the Copper submodule are as follows:

1. Extractable amounts 
* Rich, high, low, ultra-low, trace grade and oceans grade quality ore 
  * Resources
  * Reserves
2. In society 
* Copper market stock
* Stock-in-use copper in society
* Scrapped copper not yet lost or recycled.

The basic driving mechanism of copper mining comes from profits and availability of a mineable reserve used in the module, but affected by the mining cost and how that is modified with capital costs, and ore grade. In the copper submodule, copper ore is divided into six ore qualities: rich quality, a high-quality grade. Low quality, ultralow quality, trace quality and ocean ore grade. The higher the quality the higher the Cu content in the host material. A higher quality is also associated with lower cost for extraction and production of copper. Another speciality of the copper submodule is that copper is also mined from secondary metals as a co-product, adding another dimension to the extraction process. In the copper submodule has two options for the recycling function, .in one module setting, the price also drives the urge for metal recycling (price affecting the recycling rate), in the second option the user also has the option to set an exogenous recycling rate. The copper model has only one stock for copper in use in society, unlike Iron where the use is divided into different categories like short, medium, and long-term uses. Despite these differences the general description from the metals submodules applies for the copper module. 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/67a50847-2920-4718-8863-991c2fd04026)

Figure: Copper submodule.

### Aluminium submodule
The Figure included in this submodule shows a simplified flow chart for aluminium. The Aluminium submodule is a System Dynamics model based on mass balance expressed differential equations. The most relevant stocks and of the aluminium submodule:

1. Extractable amounts aluminium
* High quality ore expressed as aluminium (low silica content)
  * Resources
  * Reserves
* Low quality ore expressed as aluminium (higher silica content, some contaminants)
  * Resources
  * Reserves
2. In society 
* Aluminium market stock
* Stock-in-use aluminium in society
* Scrapped aluminium not yet lost or recycled.

The basic driving mechanism of aluminium mining comes from profits and availability of a mineable reserve used in the module, but affected by the mining cost and how that is modified with capital costs, and ore grade. In the model, the aluminium ore is divided into two qualities: one high quality bauxite grade with low content of silica as an impurity in the alumina; and the other one low quality with higher silica content, making it more expensive to reduce to aluminium. It consists of low-grade bauxite and other types of low-grade alumina and nepheline. 
The price can in one setting of the model also drives the urge for recycling of aluminium (price effecting the recycling rate), but the user also the possibility to set an exogenous recycling rate. The price of aluminium is linked to the Economy module, matching the sector aluminium MINING AND MANUFACTURING ALUMINIUM. The calculation of the demand and the feedback follows the same principal as descripted in the general section for the Metal submodules. 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/3ed7d308-ef95-4204-bdb7-fb0ad97390c7)

Figure: Aluminium submodule.

### Iron submodule
The Figure included in this submodule shows a simplified flow chart for iron. The Iron submodule is a System Dynamics module based on mass balance expressed differential equations. The most relevant stock and of the Iron submodule:

1. Iron
* Mineable stocks. 
  * Known; rich-, high-, low- and ultralow grade ore.
  * Hidden; rich-, high-, low- and ultralow grade ore.
* In society, we distinguish. 
  * Fe Trade market
  * Stock-in-use
    * Long term
    * Intermediate term
    * Short term
    * In Stainless steel
  * Scrapped 

The Iron module possesses distinct characteristics. Notably, its resource and reserve stocks are categorized into four ore grade classifications: rich, high, low, and ultralow grade ore. Additionally, unlike other metal modules, the iron stock in use is delineated into short, medium, and long-term utilization. Beyond these distinctions, the module's functionalities and feedback mechanisms align closely with those of the Al, Cu, and Ni modules. A comprehensive description is available in the general desciption.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/3500d937-8586-44cd-b81c-286d8c4b5a9c)

Figure: Structure of the Iron submodule.

### Nickel submodule
The Figure included in this submodule illustrates a streamlined flow diagram concerning nickel. Within this context, the Nickel submodule operates as a System Dynamics model, applying mass balance principles expressed via differential equations. This submodule encompasses various key stocks and flows, detailed as follows:

1. Nickel
* Mineable stocks. 
  * Ni resources separated into rich-, high-, low- and ultralow and trace grade ore.
  * Ni reserves separated into rich-, high-, low- and ultralow and trace grade ore.
* In society, we distinguish. 
  * Trade market
  * Stock-in-use 
    * As plating
    * Other
    * In stainless steel
* Scrapped  

The foundational mechanism driving nickel mining is rooted in both profitability and the presence of reserves that can be mined. This driving force is modulated by factors including mining expenditures, capital outlays, and the grade of the ore. Unlike metals like iron and aluminum, nickel's extraction is often coupled with the mining of secondary metals, forming a co-product, and introducing an additional facet to the mining process. In the given submodule, nickel ore is classified into six distinct qualities: rich quality, high-quality grade, low quality, ultralow quality, trace quality, and ocean ore grade. The concentration of nickel (Ni) in the host material increases with the quality of the ore, and higher quality ore typically leads to reduced extraction and production costs.
Distinct from the Metals modules of Fe, Al, and Cu, the stock of Ni in use is categorized into three segments: Ni in other use, Ni plating, and Ni for stainless steel. Each segment has varying proportions of the sold Ni channeled into it. Notably, Ni plating and Ni in other use have different scrapping rates. Another unique feature of this module, in contrast to other metal submodules, is that its recycling rate is either exogenously fixed or determined by the user. Despite these variations, the module's operations and feedback loops are consistent with the Al, Cu, and Fe modules. See more details in the general section.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/2afa6a8e-ad18-4c31-9747-09dc235799a5)

Figure: Nickel submodule.

## Uranium submodule
Uranium submodule communicates with the energy module directly without direct interaction with the economy module. In this case, a stylized approach based on depletion curves identified in the literature is applied. These depletion curves represent extraction levels compatible with geological constraints (both stock and flow) as a function of time, which are adapted since uranium demand in WILIAM is endogenous. Depletion curves, rather than predictions, represent maximum extraction profiles for a fraction of the resource base estimated to be economically extractable in the future considering geological constraints: the actual rate of resource consumption might be affected by such variables as geopolitics, economic conditions and technology development. Given that demand is endogenously modelled for each resource, these depletion curves are transformed so as to be incorporated in the dynamic model, being converted into maximum production curves as a function of remaining resources. We assume that, while the maximum extraction rate (as given by the depletion curve) is not reached, the extraction of each resource matches the demand. Actual extraction will therefore be the minimum between the demand and the maximum extraction rate. To do this, the depletion curves have been converted into maximum production curves as a function of remaining resources. In these curves, as long as the remaining resources are large, extraction is only constrained by the maximum extraction level. However, with cumulated extraction, there is a level of remaining resources when physical limits start to appear, and maximum extraction rates are gradually reduced. In this way, the model uses a stock of resources (the RURR) and it studies how this stock is exhausted depending on production, which is in turn determined by demand and maximum extraction. The model user is free to select any depletion curve already loaded in the model, introduce a new one, or even assume that no relevant constraints will affect the supply of uranium in the simulation period (Figure below).

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/1af5f848-3e0e-469b-bfca-04b4e9a678a4)

Figure: Example of the transformation of a depletion curve (left) in maximum extraction curve (right) suppressing time dependence as a function of remaining ultimately recoverable resources (URR). Source: (Capellán-Pérez et al., 2020).

## Material requirements of green energy technologies
Given the large amount of energy technologies, focus is on the main green energy technologies for electricity generation (solar and wind) and electric batteries as having been identified in the literature as dependent on potentially critical minerals in the future. For solar CSP, wind onshore and wind offshore, a representative technology was selected, considering the present and foreseen performance while avoiding those more likely to be affected by scarce minerals in the future. For solar PV and electric batteries, a more in-depth analysis was conducted directed to identify the most relevant sub technologies given their very different material requirements: mono-Si, poly-Si, CIGS and CdTe for solar PV (including differentiating between rooftop and on ground installations), and LMO, NMC622, NMC811, NCA and LFP for electric batteries, respectively. For electric mobility, the chargers, additional grids and materials for railways catenaries were also covered. For stationary batteries, we assume the LFP technology.

Subsequently, a literature review was performed to identify the material intensity (kg/MW) of each technology, including those related to additional grid requirements, for a total of 24 minerals: aluminum, cadmium, chromium, cobalt, copper, gallium, graphite, indium, iron, lithium, magnesium, manganese, molybdenum, neodymium, nickel, lead, selenium, silver, tin, iron/steel, tellurium, titanium, vanadium, and zinc. Selection criteria were based on considering all relevant materials so as to accurately estimate the embodied energy for the EROI estimation, with potential critical minerals having already been identified in the literature, as well as specific assessments. A comprehensive literature review, complemented by our own estimations, was performed to collate the most robust and accurate data concerning material requirements for each technology. In the case of uncertainty about potential double accounting, material requirements were not included. Hence, these estimations can be considered conservative/optimistic.

For these 22 metals the primary demand of minerals (after accounting for recycling rates) is compared with the current estimated level of their geological availability (reserves and resources). Hence, potential mineral scarcity in the current model version is not feed-backed and does not affect the rest of the model, as is the case with the metal submodules linked to economy (cf. section of copper, aluminum, iron and nickel). Note that there is some overlapping for these 4 base metals, in the model these submodules work independently, and the bottom-up material requirement of energy technologies is used for a qualitative detection of risks to the future mineral supply. In theory, the approach used for the 4 based metals could be extended to other minerals, but this is hindered by the lack of specific sectoral disaggregation in the economy module (cf. section of the Production/Firms submodule). For the minerals not covered by the metal submodules linked to economy, a stylized approach is included in order to compute the demand of minerals for the rest of the economy, assuming a linear dependence with GDP. Historical data for the global GDP and the extraction of minerals for the period 1994-2015 were applied to estimate the parameters of the regressions, obtaining acceptable correlations in most cases.

WILIAM by-default incorporates a "**materials calculator**" which can be activated with a specific SWITCH. This calculator is programmed in order to compute the material requirements of an exogenously levels of capacity expansion timeseries. When using this calculator, it must be taken into account that the full WILIAM is not anymore functional. The functional outputs are those related to the bottom-up computation of material capacities. There are currently 6 technologies included in this calculator: onshore wind, offshore wind, solar photovoltaics (open-space), solar CSP and battery stationary grid storage.


# Methodological approach
For each of the resources, systems analysis was employed to conceptually model the production, market, stocks in use and consumption system. The flow pathways, causal chains, and the entire feedback structure of the system were mapped using causal loop diagrams and flow charts. The resulting coupled differential equations were converted into computer codes for numerical solutions.

Initially, for all the resources, a stand-alone module was crafted and tested. Once that model operated satisfactorily, it was integrated as a submodule in the WILIAM model structure. The model was first utilized to reconstruct the past (2005-2020) to assess its performance and robustness. When the results were satisfactory, the model was then used to simulate the potential future until 2050 or 2100, grounded in its capability to reconstruct the observed past pattern for 15 years.

The model was developed iteratively, continually testing it against data sourced from academic literature and corporate databases. This methodology was consistently applied throughout the study and during the model's development. The iterations were crucial in setting parameter values that could reproduce the mining or extraction history, observed ore grades, and price structures. This approach enabled us to identify the system's intervention points and suggest policy interventions.

All the material modules, Fossil fuel and Metals are modelled on a global scale. In the following sections we will list the most relevant equations of the Metal and fossil fuel module. 

## Equations for the metal module
The metal modules are based on coupled differential mass balance equations. In addition to the mass balances comes equations for ore grades, recycling, profit, and price use. The ore is mined from the grade with the lowest extraction cost. Dependent stocks are the resource, the reserve, the metal market, the metal in use in society and the metal in scrap stock. The mining activity is profit driven, the profit is affected by the mining cost and the market price. A lower ore grade implies that more rock must be moved to mine the metal. All models operate on a global scale and the mining and recycling activity captures the global amounts mined and recycled:

### Iron, Copper, Aluminium and Nickel module

The Iron, Copper, Aluminium and Nickel modules share similar equations for mining and prospecting. 

**Mining Equation:**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/986ca213-b9f5-462d-96ee-38b5aec6b0ca)

where rMining is the rate of mining, k is the rate coefficient depending on the current price ramping up extraction of lower ore grade with rising price and m is the mass of the ore body (reserve size of that ore grade), where f(Technology) is a technology improvement function dependent on time, g(profit) is a coefficient influenced by feed-back from profits and is affecting the mining rate. The p(Yield) is a rate adjustment factor to account for differences in extraction yield when the ore grade decreases; this factor is not present in the aluminium model. These functions are given exogenously to the model. The rate coefficient is modified with ore extraction cost and ore grade. The size of the extractable ore body (reserves), mreserves, is determined by the extractions (rMining) and prospecting (rDiscovery).

**Reserve stock equation:**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/24fbe685-2389-4ea6-a4b3-86bf853c1417)

The amount of reserves depends on discovery and the amount mined. The amount of resources (mresources) decrease with the rate of mining (rmining) and the rate of discovery which depends on the amount of metal resources (mresources) and the prospecting coefficient kProspecting. The prospecting coefficient depend on the amount of effort spent and the technical method used for prospecting. 

**Prospecting equation:**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/13a0c697-6187-439b-867f-a827f4b608ca)

The amount of resource (mresources) decreases with the rate of discovery (rDiscovery). The rate of discovery is dependent on the amount of metal resources available (mresources) and the prospecting coefficient kProspecting. The prospecting coefficient depends on the amount of effort spent and the technical method used for prospecting. Additionally, the prospecting is improving over time based on the parameter, f(Technology) which is based on a technology improvement function dependent on time.

Prospecting is done to find unknown but existing resources, to convert them to known and extractable reserves. When the prospecting efficiency decrease because there is less resources left to find, the prospecting will be broken off. The prospecting rate is set as an external parameter to match historical data. 

**Corrosion and Losses in the Iron and Nickel Module:**

The rate of corrosion of the stock-in-use ad from scrapped metal are defined as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/8281c432-81bf-4b6f-a764-84254274c95a)

Scrap is both lost physically by dropping it where it cannot be found and by corrosion: 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/7b4df06b-74a9-446a-9629-63e3b0222e21)

****Iron and Nickel from mining to market: ****

The iron ore beneficiation and subsequent smelting yield is defined as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/b6240765-1d14-4728-acf3-0af36742b837)

For nickel the equation is somewhat different:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/2bfee0af-73f0-4c53-be51-7bed386d57f6)

For nickel, the equation includes secondary sources from copper mining and platinum group metal mining.

**Recycling and Metal going out of use in the Aluminium and Copper module:**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/48a51953-1d4e-4ca2-aaab-95e463f85fe0)

The amount of metal leaving the metal in use stock is a function based on the amount of metal in use times the specific scrapping rate, rscrapping rate, which differs for aluminium and copper and is given exogenously. 

**Metal in scrapping for aluminium and copper:**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/9e56d2d3-c032-4f91-9079-5ab14688542d)

The metal flow that gets recycled is determined by the amount of metal available in the mscrap stock times the recycling rate, rrecycling rate. The recycling rate is either determined by a function that is dependent on the price of the metal, with a higher price we observe increased recycling rate. In another setting the recycling rate can also be given exogenously by the user. In the nickel module the recycling rate is either a fixed exogenously set parameter or a parameter defined by the model user.

**Metal losses during separation and processing for aluminium and copper:**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/cd253525-79e4-4428-b076-2234158d60e2)

The flow of losses during processing is defined by the rate of loss during the separation process, rseperation loss rate, multiplied with the metal available in the scrap stock, m scrap stock . The separation loss rate is given exogenously and is based on literature reviews, studying metals flow and recycling efficiency.

**Metal lost or not correctly disposed for aluminium and copper:**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/41fa3eca-3d07-46e4-9fb1-9371725651b2)

The flow of metal lost and not recycled is defined by the amount of metal available for recycling in the mscrap stock multiplied with 1 subtracting the current recycling and separation loss rate. This Equation captures metal that never enter proper recycling.

**Metal profit (Al, Cu, Ni and Fe):**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/3c6f5f6f-b433-4c00-8912-7ab7f179f159)

The profit for all four modules is defined as the income from sales, which is the mined amount multiplied by the current price subtracting the mining costs, which is essentially the cost of mining and refining a certain ore grade multiplied with the amount mined from that ore grade. 

**Metal price (Al, Cu, Ni and Fe):**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/56b906d2-6e75-43b7-8613-5f1bf042e0b2)

The calculation listed above is used to calculate the price for the respective resource. The parameters a and b are econometrically estimated, the parameters are chosen to best fit historical price data between (2005 until 2020) of the respective resource. The parameter Q is the current consumption or demand, the parameter Q* is the current extraction capacity.

## Most relevant equations for the fossil fuel module
The following equations are the most relevant equations for the three fossil fuels modules and are similar across the crude oil, natural gas and coal model. 

**Fossil Fuel estimated price calculation:**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/7462023d-dbb9-47e0-8e60-1c7ec66dad5f)

The calculation listed above is used to calculate the price for the respective resource. The parameters a and b are econometrically estimated, the parameters are chosen to best fit historical price data between (2005 until 2020) of the respective resource. The parameter Q is the current consumption or demand, the parameter Q* is the current extraction capacity.

**Desired number of wells, mines or extraction capacity equation:**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/69a64741-cdcf-4f8e-949a-9eebf4be83d1)

The desired number of new wells/mines/ extraction capacity is calculated as a linear function of the estimated price in the Supply/Demand price block of the model. The assumption of the authors is that each mine or well has the same productivity, which in reality is not true. This is a simplification of the real world. To econometrically estimate the parameters a and b of the linear function, the historical price and the historical development of the number of active wells and mines were used. This practice was applied for coal and crude oil where mine and well data were available. In the case of natural gas extraction, extraction capacity was used, and the best fit with the historical production and price determined the choice of parameters a and b.

**Current extraction of crude oil or coal:**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/c3d1a3ab-fdaa-4046-afc7-d279de7754df)

The calculation of the current extraction of coal or crude oil is based on the number of active mines or wells times the average production per mine or well, times 1 – the actual spare capacity. The actual spare capacity is determined by the following function: 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/c02e477a-e888-4374-8510-34efc55af528)

The fossil fuel demand is coming from the energy transformation module and the fossil fuel max extraction capacity is determined by the number of active wells or mines and their average productivity per mine. 

**Current extraction of natural gas:**

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/e7ff3f3f-29cd-4a4c-bf77-81051771ae77)

In the case of gas, the current extraction calculation is a bit simpler, since there was no reliable well data available. The current gas extraction is determined by the Gas maximum extraction capacity times one minus the actual spare capacity. 

# Data sources
## Data sources for the fossil fuel module
In the subsequent sections for the crude oil, natural gas, and coal models, we list the key data used for model calibration and validation. Additionally, we detail the reserve and resource assumptions for various scenarios, along with their sources.

**The crude Oil Module**

The following table includes the data sources used for calibration and validation for the timeframe 2005-2020.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/b4bbbe32-aa73-4108-892d-6dad4c075ab0)

Scenario parameters for the remaining resources and reserves of materials (RURR) of crude oil are included in Table below:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/e67e76c6-7bae-4146-b3c5-c5a6ae26edcd)

**The Coal Module**

The following able present the data sources used for calibration and validation for the timeframe 2005-2020.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/9ced240c-6c06-425e-93f1-d11e61372c83)

Scenario parameters for the remaining resources and reserves of materials of coal are included in the table below:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/ea1b2fcb-ea03-4ae1-a095-c9074544dcf1)

**The Natural Gas Module**

The following table describes the data sources used for calibration and validation for the timeframe 2005-2020.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/aad27693-a541-4e05-ba11-8a34a0359783)

Scenario parameters for the remaining resources and reserves of materials of natural gas are included in the table below.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/ad8ccc8f-2bb9-4618-9334-70e2bed7a18f)

## Data sources for the metal modules
The Metal submodules of Iron, Aluminium, Nickel, and Copper are adapted modules, originating from already published modules as part of the WOLRD 7 model. All the modules got adapted, simplified modified to be compatible for the WILIAM model. The counterparts of the modules in the WOLRD 7 model run over a different timeframe than the WILIAM model, the INITIAL reserve, and resources estimations in the year 2005 that are used for the Metal Submodules stem from the simulations carried out in the WORLD 7 modules. A more detailed description of the methodology and data of each of these modules can be found in the following publications. 

Aluminium

* Data from (Sverdrup, 2014a)  and (Sverdrup H. U., 2015).

Copper

* Data from (Sverdrup H. &., 2014a).

Nickel

* Data from (Olafsdottir, 2021) and (Sverdrup H. U., 2019). 

Iron

* Data from (Sverdrup H. U., 2017) and (Sverdrup H. U., 2019).

## Data sources for the Uranium and material requirements of green energy technologies modules
* Material requirements of main green energy technologies for electricity generation: (de Castro & Capellán-Pérez, 2020; Pulido-Sánchez, 2022) for solar PV sub-technologies.
* Material requirements of electric batteries for transport, including auxiliary elements such as chargers and grids, also railroads catenaries: (Pulido-Sánchez et al., 2022).
* Uranium: depletion curves from (Energy Watch Group, 2006, 2013; Zittel, 2012).

# Implemented policies
The Materials module contains several policies that affect the main outputs of the module, and they are listed as follows: 
* Change the oil resources estimations to low, medium, high and user defined.
* Change the coal resources estimations to low, medium, high and user defined. 
* Change the gas resource estimations to low, medium, high and user defined.
* Set a OPEC target price low, medium, high and user defined.
* Set OPEC target quantities that are released or taken from the oil market. 
* Tax rate on extraction of resources.
* Reduction rate material intensity PV panels.
* Set EOL recycling rate for the modelled metals.
* Select Uranium maximum supply curve.

# Key outputs
The most relevant outputs of Materials module are as follows:

For the Fossil Fuel submodule: 
* Relative RURR oil/ coal/ natural gas
* Oil /coal/ natural gas reserves to production ratio
* Oil/ coal/ natural gas consumption per capita 
* Estimated oil/ coal/ natural gas price
* Total oil/ coal/ natural gas extracted
* Oil/ coal/ natural gas resources
* Cumulative total oil/ coal/ natural gas extracted 

For the Metal submodule (Fe, Ni, Cu; Al):
* Relative RURR Fe/ Ni/ Cu/ Al 
* Fe/ Ni/ Cu/ Al reserves to production ratio 
* Fe/ Ni/ Cu/ Al consumption per capita 
* Fe/ Ni/ Cu/ Al price economy 
* Fe/ Ni/ Cu/ Al extraction
* Fe/ Ni/ Cu/ Al market sales 
* Fe/ Ni/ Cu/ Al resources 
* Fe/ Ni/ Cu/ Al cumulative mining 

Material requirements of energy technologies:
* Materials required for new process transformation capacities: solar PV (on ground and rooftop, 5 sub-technologies), wind onshore and wind offshore, as well as the materials required for the grid expansion.
* Materials required for new railway catenaries.
* Materials required for new storage facilities (for electric transport and stationary systems for back-up of electricity system), including auxiliary elements (chargers, additional grids)
* Embodied intensity in materials

Cumulated materials extracted by energy technology compared with current assessed level of reserves and resources.

# References
* Capellán-Pérez, I., de Blas, I., Nieto, J., de Castro, C., Miguel, L. J., Carpintero, Ó., Mediavilla, M., Lobejón, L. F., Ferreras-Alonso, N., Rodrigo, P., Frechoso, F., & Álvarez-Antelo, D. (2020). MEDEAS: a new modeling framework integrating global biophysical and socioeconomic constraints. Energy & Environmental Science, 13(3), 986–1017. https://doi.org/10.1039/C9EE02627D
* de Castro, C., & Capellán-Pérez, I. (2020). Standard, Point of Use, and Extended Energy Return on Energy Invested (EROI) from Comprehensive Material Requirements of Present Global Wind, Solar, and Hydro Power Technologies. Energies 2020, Vol. 13, Page 3036, 13(12), 3036. https://doi.org/10.3390/EN13123036
* Energy Watch Group. (2006). URANIUM RESOURCES AND NUCLEAR ENERGY.
* Energy Watch Group. (2013). Fossil and Nuclear Fuels – the Supply Outlook-Boelkow-Foundation /Reiner- Lemoine-Foundation. EWG-Series, March. www.energywatchgroup.org
* Laherrère, J., Hall, C.A.S., Bentley, R., 2022. How much oil remains for the world to produce? Comparing assessment methods, and separating fact from fiction. Curr. Res. Environ. Sustain. 4, 100174. https://doi.org/https://doi.org/10.1016/j.crsust.2022.100174.
* Olafsdottir, A. H., & Sverdrup, H. U. (2021). Modelling Global Nickel Mining, Supply, Recycling, Stocks-in-Use and Price Under Different Resources and Demand Assumptions for 1850–2200. Mining, Metallurgy and Exploration, 38(2), 819–840. https://doi.org/10.1007/S42461-020-00370-Y
* Pulido-Sánchez, D., Capellán-Pérez, I., de Castro, C., & Frechoso, F. (2022). Material and energy requirements of transport electrification. Energy & Environmental Science, 15(12), 4872–4910. https://doi.org/10.1039/D2EE00802E
* Rogner, H.-H., Aguilera, R. F., Archer, C., Bertani, R., Bhattacharya, S. C., Dusseault, M. B., Gagnon, L., Haberl, H., Hoogwijk, M., Johnson, A., Rogner, M. L., Wagner, H., & Yakushev, V. (2012). Energy and Economy. In Global Energy Assessment - Toward a Sustainable Future. In Global Energy Assessment - toward a Sustainable Future (Cambridge, pp. 385–421).
* Sverdrup, H., & Ragnarsdóttir, K. V. (2014a). Natural Resources in a Planetary Perspective. Geochemical Perspectives, 3(2), 129–341. https://doi.org/10.7185/geochempersp.3.2
* Sverdrup, Harald U., Ragnarsdottir, K. V., & Koca, D. (2015). Aluminium for the future: Modelling the global production, market supply, demand, price and long term development of the global reserves. Resources, Conservation and Recycling, 103, 139–154. https://doi.org/10.1016/j.resconrec.2015.06.008
* Sverdrup, Harald U., Ragnarsdottir, K. V., & Koca, D. (2017). An assessment of metal supply sustainability as an input to policy: security of supply extraction rates, stocks-in-use, recycling, and risk of scarcity. Journal of Cleaner Production, 140, 359–372. https://doi.org/10.1016/j.jclepro.2015.06.085
* Sverdrup, Harald Ulrik, & Olafsdottir, A. H. (2019). Assessing the Long-Term Global Sustainability of the Production and Supply for Stainless Steel. BioPhysical Economics and Resource Quality, 4(2). https://doi.org/10.1007/s41247-019-0056-9
* Wang, J., & Bentley, Y. (2020). Modelling world natural gas production. Energy Reports, 6, 1363–1372. https://doi.org/10.1016/j.egyr.2020.05.018
* Zittel, W. (2012). Feasible Futures for the Common Good. Energy Transition Paths in a Period of Increasing Resource Scarcities Progress Report 1: Assessment of Fossil Fuels Availability (Task 2a) and of Key Metals Availability (Task 2 b).

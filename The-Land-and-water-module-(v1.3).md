1. [General description](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#general-description)

2. [Submodules](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#submodules)

  * 2.1 [Diets and land product demand submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#diets-and-land-product-demand-submodule)

  * 2.2 [Land uses submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#land-uses-submodule)

  * 2.3 [Cropland and yields submodules](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#cropland-and-yields-submodules)

  * 2.4 [Grassland submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#grassland-submodule)

  * 2.5 [Forest submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#forest-submodule)

  * 2.6 [Land products availability submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#land-products-availability-submodule)

  * 2.7 [Emissions submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#emissions-submodule)

 
3. [Methodological approach](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#methodological-approach)

  * 3.1 [Diets and land products demand submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#diets-and-land-products-demand-submodule)

  * 3.2 [Land submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#land-submodule)

  * 3.3 [Emissions submodule](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#emissions-submodule-1)


4. [Data sources](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#data-sources)

5. [Implemented policies](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#implemented-policies)

6. [Key outputs](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Land-and-Water-module#key-outputs)

# General description
The Land and Water module is one of the eight modules belonging to the WILIAM model. It is structured according to several submodules as shown in the Figure, which reflects the relationships of Land and Water submodules with the rest of the model and the allocates related to this module. The Land and Water module is working in 9 global regions (EU27, UK, CHINA, EASOC, INDIA, LATAM, RUSSIA, USMCA, and LROW). 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/b1d80c85-4349-4d70-a466-158e511e9056)

Figure: Relation of Land and Water module with the rest of the WILIAM model.

The figure shows the following interactions between the Land and Water with the rest of WILIAM model:

* With the Economy module: receive the Gross Domestic Product per capita (GDPpc) to calculate the demand for land products for food, they also receive the production of the sectors (output real) to calculate the demand for wood for industry and water and send the demand for fertilizer and the indicators of water stress.
* With the Society and Demography modules: takes population and demand of land for urbanization and provides shortage of land products and diets.
* With the Energy module: takes primary energy by commodity and the emissions from energy and material use and the land demand for solar energy and gives Energy module the shortage of land products availability and the shortage of solar land.
* The Land and Water module communicates with other modules through Land products availability submodule to which sends the availability of land products and receives the shortage of energy, fertilizers, and land products. 

# Submodules
The Land and Water module has been split into several submodules which are structured as shown in the Figure below, and the main tasks of each submodule are as follows: 

* The Diets and land products demand submodule calculates diets according to GDP and policies (Flexitarian, Willet, Baseline, 100% plant based, and 50% plant-based diets), the land products demanded for food by using an Agro-food transformation matrix, and the land products demanded for energy and industry that will be sent to the Land products availability submodule to calculate the shortage of availability of land products.
* The five submodules related to Land (Land uses, Croplands, Yields, Forests, and Grasslands) calculate the availability of land products from forests and agricultural lands.
* In the Land products availability submodule, the supply and demand of land products are compared along with others for all uses (food, energy, industry) and the availability of resources, the possible shortage, is sent back to Land submodules.
* Finally, agriculture and LULUCF emissions are calculated  in the Emissions submodule linking the Land and Climate modules. In particular, carbon dioxide, methane, and nitrous oxide emissions, which are sent to the climate module to calculate the total GHG anthropogenic emissions.
* Biophysical climate impacts  are calculated based on outputs from the climate module, and are sent to the Land submodules.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/efe0e9b9-3f75-4edf-ae6f-78861c86f22a)

Figure: Submodules of the Land and Water module.

## Diets and land product demand submodule
The demand for food depends on the diets and is defined in terms of products directly consumed by consumers that are converted to land products demanded by the whole food industry and farm transforming system (see Figure below). The demand for food is calculated based on data of GDPpc, population and diet. Diets are calculated based on dietary patterns observed from historical data and a target diet policy. The resulting estimation of the diet would be the combination of the one given by GDPpc and the policy one. The relation between the diet products and the land products depends on the Agro-food transformation matrix that states the transformation of the whole farming and food industry system. The amount of Land products demands for food that depends on land uses is calculated by subtracting those sources of food that do not compete directly with cropland use (such as fish, dairy, and meat directly from grasslands). In this submodule, the land products demanded for energy and industry are calculated by using primary energy by commodity from Energy module and output real for forestry sector from Economy module. 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/5fd21b53-1d1c-4d9c-9bf3-469d75246bd8)

Figure: Diets and Land Products Demand submodule structure.

## Land uses submodule
This submodule oversees allocating the land among several uses (rainfed and irrigated croplands, managed forests, primary forests, and tree plantations, grasslands, urban lands, solar lands for energy, and other uses) by taking the demands for land use changes coming from the population demand for food, for urban lands, for solar energy or for biomass. It uses signals such as the shortage of land products and energies that allow it to calculate the land stress for several uses and calculates the loss of agricultural land due to sea level rise. Figure below shows the main elements of the Land uses submodule.  

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/8e7e8ff3-1472-421c-a2ab-db739e59a113)

Figure: Land uses submodule structure.

## Cropland and yields submodules
The Croplands and Yields submodules (Figures below) are in charge of the agricultural production. Croplands manages the cropland irrigated and rainfed separately and crop yields are calculated in the Yields submodule for 10 types of crops (corn, rise, cereals, tubers, soybeans, pulses and nuts, oil crops, sugar crops, fruits and vegetables, and other crops). These crop areas are taken from historical data and may vary with the demand and the shortage that may occur at any given moment.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/f1537cef-9956-46c1-b79f-3d7e385f80b0)

Figure: Croplands submodule structure.

Agricultural yields are conditioned by several things: the effects of climate change (that are calculated in by Climate module), the expected improvement of yields, the possible shortage of fertilizers and liquid fuels and the change of agricultural methods towards regenerative methods to respond to fertilizer shortage or to policies of biodiversity protection.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/62406451-6301-406a-872c-1970fbb5df52)

Figure: Yields submodule structure.

## Grassland submodule
The Grasslands submodule (see Figure below) calculates the absorption of carbon captured in grasslands due to change in management. It incorporates the possibility of improved capture and increased yields by regenerative management.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/d11bbdab-d370-434e-8817-71a60f4abecf)

Figure: Grasslands submodule structure.

## Forest submodule
The Forests submodule (Figure below) accounts for carbon flows in forests in order to know the carbon stock that is contained in the forests and relate it to the wood extracted and the land lost by deforestation. This will allow us to obtain a potential for sustainable timber extraction from forests.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/151d70ae-571e-48ab-abb5-29197c645b63)

Figure: Forests submodule structure.

## Land products availability submodule
The Land products availability submodule (see Figures below) is composed of two parts, the first one is related to the land products availability where Land products available to  global market and protected from global market are estimated, and the second one is related to the confrontation of land products where the supply and demand of land products are compared along with others for all uses, food, energy, and industry, and the availability of resources, then the possible shortages are sent back to Land submodules and Society and Energy modules.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/694ebc19-f897-4c30-896a-be116c6a5bb6)

Figure: Land products availability submodule structure.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/1015e937-6587-4619-bed2-2f1b71934461)

Figure: Confrontation of land products submodule structure.

## Emissions submodule
The Emissions submodule calculates endogenously agriculture (fertilizers, rice crops and livestock) and LULUCF (Land Use, Land-Use Change and Forestry) emissions, i.e., emissions from land use changes and uptake by forests and other land with vegetation (see Figure below). In particular, CO2 (carbon dioxide), CH4 (methane), and N2O (nitrous oxide) emissions. In the diagram, it is possible also to detect the links with the other modules and other parts of the Land module.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/c962d68d-2e91-40a3-adc1-0915d5ad98ab)

Figure: Emissions submodule structure.

## Water submodule
The Water submodule consists of computing the water demand (first Figure below) and water availability (second Figure below) in the 9 regions. Water demand values were computing for green, blue, and blue water for households. Precipitation/Evapotranspiration (P/E) values were computed using different equations for each 9 regions, depending on the radiative forcing, to calculate the water availability. The Water demand for agriculture is also dependent on the P/E due to, for example, higher need of water with increasing evapotranspiration. The Water submodule has links with the Economy, Demography, Energy modules, and the Land uses submodule, with special emphasis on the hydropower potential, water demand for households and irrigated land.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/bb4f83aa-38c0-425a-a5cb-d96a8ef2bb17)

Figure: Water demand submodule structure.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/05f81b5a-992f-4884-b23a-b5f4ea3154ca)

Figure: Water availability submodule structure.

# Methodological approach
The WILIAM model is aggregated into regions based on economic criteria related to the Input/Output (I/O) framework. This disaggregation is useful to manage everything related to the economy and to the demands of some physical goods such as energy, food, and water. However, when dealing with the resources extracted from the land, these economic regions are not the most suitable. Most of the biophysical parameters that are of interest for the land model, such as crop yields, forest growth, water availability or irradiance (for solar energy), depend on climatic factors rather than on the political boundaries of countries. The Land and Water module has developed a mixed methodology that would solve these difficulties without turning the Land use submodule into a grid-based model (which is something out of the reach of the project). This is based on a double disaggregation: for some aspects it will be based on WILIAM's current economic regions and, for others, based on the newly defined climate zones.  
 
* WILIAM's regions Ri with i = 1...M (M=9 LOCOMOTION regions).
* Food Fj with j = 1…N (N = 14 Food categories).
* Land uses Un with n = 1...L (L = 12 Land use categories).
* Land products Lpk with k = 1...D (D = 13 Land products categories).

The main equations used in the Land and Water module are listed as follows: 

## Diets and land products demand submodule
The Diet demanded [DD(R_i,F_j ), kg/(year*person)], is calculated based on historical data from 14 diets patterns (Cereals; Tubers; Pulses, Legumes, and Nuts; Fruits and Vegetables; Fats Vegetal; Fats Animal; Dairy; Eggs; Meat Ruminants; Meat Monogastric; Fish; Sugars; Beverages; Stimulants) by GDPpc for 9 regions [DG(R_i,F_j ), kg/(year*person] and diets by policies [DP(R_i,F_j ), kg/(year*person] related to the desired sustainable diet to be obtained when policies of diet change are applied (options are: flexitarian, willet, baseline, 100% plant based, and 50% plant based). The dynamic change between present and desired diet is driven by the variable change to policy diets [SPC(R_i), dmnl] that starts with a value 0 and reaches 1 when the full diet change is achieved: 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/4185dab9-37de-4403-adc3-8133f185e998)

Land products demanded for food [LPDF(R_i,〖Lp〗_k ), ton/year] is calculated multiplying  the food demanded by households  [FH(R_i,F_j), ton/year] = DD(R_i,F_j )*pop(R_i)]  by an Agro-food transformation matrix [AM(F_j,〖Lp〗_k), dmnl] that related food products and land products:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/f40aa82b-7687-4ceb-a10b-7063c71c4e83)

The Land products demanded for energy [LPDE(R_i,〖Lp〗_k ), ton/year] are calculated based on data of agriculture products demanded [APDE(R_i ), ton/year] that comes from the Energy module via primary energy by commodity variable and the percentage of each land product used for energy use [LPP( 〖Lp〗_k), dmnl] (we assume it constant):

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/b060a5cb-11e5-4f19-b3b9-b9ec75c86bf7)

Land products demanded for industry variable [LPDI(R_i,〖Lp〗_k ), ton/year] is calculated based on data of output real of forestry sector [OR(R_i ), Mdollars 2015/year] by region and sectors (that come from economy model and historical data of intensities of roundwood [IRW(R_i ), ton/Mdollars 2015] and wood residues [IWR(R_i ), ton/Mdollars 2015] for industry:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/ed13fc72-8acb-4536-ab95-a6937896d67c)

## Land submodule
The matrix of LUC (Land Use Change) demands equation is expressed as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/49698c5d-f74a-41d6-a027-a02d4ac40bdb)

Where the variable LUC Demands (R_i,L_n ) is depending on two variables, the first one is trends of LUC (R_i,L_n), that is calculated based on historical data from 12 types of Lands (Cropland Rainfed; Cropland Irrigated; Forest Managed; Forest Primary; Forest Plantations; Shrubland; Grassland; Wetland; Urban Land; Solar Land; Snow Ice Waterbodies; Other Land) and for 9 regions, the second one is LUC driven by demands (R_i,L_n) that includes the increment of population (Demography module), the increment of land for solar use (Energy module), the shortage of rainfed and irrigated crops (Land products availability submodule), the shortage of wood (Land products availability submodule), and the reforestation policies (Land use submodule). The variable Share of LUC from Others (R_i,L_n,L_m) is calculated by using some historical data from 12 types of Lands (L_j) and for 9 regions (R_i).

Then the land use changes of matrix of LUC demands might not be fulfilled if policies of land use protection of limits to land use conversion are activated. The  Matrix of LUC Demands (R_i,L_n,L_m )  is the one that stores the achievable changes and it is collapsed into a vector LUC (R_i,L_n ) by adding the changes that give to each use and subtracting the ones that demand from it:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/148d23c7-db67-4f90-bea7-3a8c640dc1a8)

## Emissions submodule
General equation estimating the total change transfer of carbon:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/6a8cd44c-dd0f-4970-9ed5-c0ac69ba4bfa)

Where  〖C density〗_(t2,l2(region)) is the carbon density (tC/Mha) in the year “t” and the land use “X” in zone “region”, being “1” the prior land use, and “2” the new land use, A  is the area of land that is being changed (Mha). 

After applying the previous equation, afterwards is necessary to allocate the change of carbon across time. For these two approaches has been applied:

1. Instantaneous emissions (emitted in the same year)
1. Applying an exponential delay function of first order (asymptotic function) considering the equilibrium period (time of carbon to reach the equilibrium to a new state). In this case the form of the equation is the following:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/374b5598-63f1-4033-a6f5-7b3954c55ebc)

being τ the time equilibrium period.

Equation to represent emissions from a particular activity, being in these case agricultural emissions:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/845ea87a-184e-4ed9-900e-784baa5fba87)

Where EF is the emission factor, and A is the activity parameter, which depends on the type of activity:

* “Number and type of animals” for livestock N2O and CH4 emissions (from manure management and enteric fermentation).
* “rice paddy annual harvested area" (ha^2)  for estimation of CH4 emissions rice cultivation emissions.
* "N application" (kgN/year) for estimation of N2O emissions from the application of synthetic fertilizers by farmers. 

## Water submodule
The water stress [WS(R_i ), m3] (Equation 131) is calculated by dividing the total demand of blue water from households and by region [BWD(R_i), m3] = BWDP(R_i )*pop(R_i)]  by the availability of water by region [WA(R_i), m3]:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/0e2c43b4-55c3-4f24-befd-fad5933b6e4c)

where

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/f8aea767-861a-45d9-81c7-816359133adc)

With, ITRW(R_i ) is the Initial Total Renewable Water by region; MEWC is the Maximum Exploitation Water Coefficient; PEP(R_i) is the Precipitation Evapotranspiration Projections by region; and IPEP(R_i) is the initial precipitation evapotranspiration by region.

# Data sources
The most relevant data of Land and water module have been collected from FAO STAT and OECD databases, and most searched data are from 2005 to 2020. 

# Implemented policies
The Land and Water module contains several policies that affect the main outputs of the module, and they are listed as follows: 

* Change to diets according to policies (Diets and land products demand submodule).
* Afforestation policy (Land uses submodule).
* Land protection policy (Land uses submodule).
* Priorities of land use change policy (Land uses submodule).
* Urban land density policy (Land uses submodule).
* Solar land from others policy (Land uses submodule).
* From traditional to industrial agriculture policy (Croplands & yields submodules).
* Change to regenerative agriculture policy (Croplands and yields submodules).
* Effect oil and gas on agriculture policy (Croplands and yields submodules).
* Land products global pool policy (Land products availability submodule).
* Crops for energy policy (Land products availability submodule).
* Wood for energy policy (Land products availability submodule).
* Forest overexploitation policy (Forests submodule).
* Soil management in grasslands policy (Grasslands submodule).
* Prioritize human consumption policy (Water submodule).
* Water efficiency policy (Water submodule).
* Solar land management policy (Emissions submodule).

# Key outputs
The most relevant outputs of Land and Water module are as follows:

**For Diets and land products demand submodule: **
* Food availability
* Food demand
* Land products demanded for food

**For Land uses submodule:**
* Land use area by region
* Land use changes demanded
* New land for solar demanded
* Urban land density
* Cropland loss due to sea level rise by region

**For Croplands and yields submodule:**
* Land products available from croplands
* Area of rainfed crops estimated
* Area of irrigated crops estimated
* Yields of irrigated crops
* Yields of rainfed crops

**For Forests submodule:**
* All forests stock
* Forestry sustainability index global
* Forest carbon total stock
* Forest carbon dioxide total flow global
* Roundwood extracted
* Managed forest and plantations stock

**For Grasslands submodule:**
* Carbon capture due to change to regenerative grasslands
* Share of grasslands under regenerative grasslands

**For Water submodules:**
* Water available for agriculture
* Total demand water by region
* Water stress by region

**For Emissions submodule:**
* Agriculture emissions:
  * N2O (nitrous oxide) emissions from synthetic fertilizers application
  * CH4 (methane) emissions from rice crops 
  * N2O (nitrous oxide) and CH4 (methane) emissions from livestock
* LULUCF (Land Use, Land-Use Change and Forestry) emissions, i.e., emissions from land use and land use changes, including cropland and grassland management practices.


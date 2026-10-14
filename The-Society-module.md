1. [General description](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Society-module#general-description)
2. [Methodological approach](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Society-module#methodological-approach)
3. [Data sources](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Society-module#data-sources)
4. [Implemented policies](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Society-module#implemented-policies)
5. [Key outputs](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Society-module#key-outputs)
6. [References](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Society-module#references)

# General description
This module, together with the Economy module, is responsible of the social dimension. So far, few but relevant outputs are introduced to reflect the social impacts derived from policies. The figure below shows the general flow of information in this module. There are no feedbacks to other modules; society, so far, takes information from other modules to build social indicators.

The composition of households is an input for estimating the consumption patterns. Annual variations are gathered from exogenous data and then linked to population (endogenous).

The level of educational attainment is taken as a reference in many demographic studies because it has a significant influence on different social issues, although education is considered a mere social construct (Lentzner, 2010; Lutz & KC, 2010, 2011). Most countries use the percentage of the population having completed a certain level of education to define their educational profile, according to the statistical reference categorization developed by UNESCO, i.e., the International Standard Classification of Education (Commission et al., 2015). This categorization is useful for comparing different educational profiles across countries or regions. It also provides information on the existing labour force according to its level of education. New workforce is endogenously determined by the inertia of government expenditure on this social service, including the net migration in the region, and exogenous assumptions on the gender parity index and years of education by level. All the variables in this module fulfill requirements to achieve two key indicators, i.e., the human development index (HDI) and the GINI coefficient. 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/093ffb13-3466-473e-8b9a-717946631ed3)

Figure: Overview of the Society submodule.

# Methodological approach
The Human Development Index (HDI) insists on the idea that people and their capabilities should be seen as the guiding criterion when assessing the degree of development of a given country, thus avoiding focusing solely on the rate of economic growth. Therefore, is a summary measure of average achievement in key dimensions of human development: a long and healthy life (Long&HeaIdx), access to knowledge (KnowledgeIdx) and having a decent standard of living (StdLivIdx). 

The HDI is the geometric mean of normalized indices for each of the three dimensions (United Nations Development Programme., 2020):

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/7ee128f6-d32b-4201-8544-2ae9c0de64f1)

The way in which the function of educational attainment is posited allows us to see a fluid and progressive evolution, since we understand that economic expenditure on education is not the only variable that would affect the level of educational attainment. However, the cumulative average of public expenditure on education over the last 15 years allows to calculate, together with the parameters defined to find the level of educational attainment, the percentage of new labour force for each level of educational attainment. The cumulative average in per capita public expenditure on education is proposed here as a way of breaking down the unrealistic contrasts that would occur in the event of a sudden increase or decrease in public expenditure on education by governments. On the other hand, it is proposed that this average should include data from the previous 15 years, since this is the age that is usually used as a reference when calculating the general level of adult attainment in other models.

With regard to the BETA 0 and BETA 1 parameters, we should point out that they have been calculated for both high and medium levels of education (which later allows us to know the values for low levels of education) and, specifically, for the range of people between 25 and 34 years of age, as we consider that, in addition to finishing their studies, this is the age range where most people enter the labour market.

To this can be added a preceding flow of the gender parity index, which is a socio-economic index usually designed to calculate the relative access of men and women to education. In its simplest form, it is calculated as the ratio of the number of females to the number of males in a given stage of education. It should be noted here that this is a scenario parameter that is set exogenously by the model user, who needs to know that a value below one indicates differences in favour of boys, while a value close to one indicates that parity has been more or less achieved.

All this allows us to know what the percentages of the new labour force are for each level of educational attainment in that particular age group and according to sex. These percentages change, as the level of educational attainment increases or decreases, until they reach certain maximums or minimums. These limits are set by giving a certain margin to the maximum and minimum percentages observed through historical data:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/3b5110b3-8b02-4ec0-bf45-63bb0b69eaac)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/42629ae4-e0b5-492a-9365-03d9a266e5f0)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/4c356b34-794d-499b-ab7a-512f9d87f2a3)

The next step is to know the increase in the labour force. Once we have the percentages previously calculated through the aforementioned parameters, i.e., the new labour force by each level of educational attainment, we have to apply them to the new labour force flows by region and gender. At this point, people leaving the 20-24 age range are counted, as this is the age at which people might be sufficiently educated to enter the labour market for the first time in their lives.
PPublicExpOnEducationPC means public expenditure on education per capita, dynamized within the Economy module. Public expenditure is taken instead of total expenditure (public and private) because of the limitation of historical data, which have been necessary to calculate the parameters of the function of percentages of new workers by educational level.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/ed1022c5-6b32-4043-bf26-58e30f87a0f9)

The workforce in the region is structured by educational level (EL) and follows the next main equations. ParityIdx is the parity index, a socio-economic index to help calculate the access of men and women to education. It is set exogenously by the user of the model. It is calculated as quotient of the number of females by the number of males enrolled in a given stage of education.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/34acc1b5-d821-4510-87d0-f9a932b7b20f)

# Data sources
Eurostat’s micro-data have been used to construct the household approach. For education and indicators, the following databases have been used as reference: UIS Stats, OECD Statistics, Barro-Lee Dataset and World Bank Database. All of them have provided the necessary historical data to complete the model.

# Implemented policies
The Society module contains a set of policies that directly affects to the variables set out above. A user can customize and apply three predefined policies:
* Household composition in Europe-27 (EU27). Value for the switch scenario for household’s composition for EU27 countries. 4 options for the evolution of the ratio of households per 100 people over time available from the statistical analysis of past data.
* Number of people per household in non-EU27. Variation over time of average number of people per household for non-EU regions.
* Gender parity in education. Socio-economic index designed to calculate the relative access of men and women to education. This index is released by UNESCO. In its simplest form, it is calculated as the quotient of the number of females by the number of males enrolled in a given stage of education (primary, secondary, etc.). A GPI equal to one signifies equality between males and females. A GPI less than one is an indication that gender parity favors males while a GPI greater than one indicates gender parity that favors females. The closer a GPI is to one, the closer a country is to achieving equality of access between males and females. This is a policy target in WILIAM to be set for a final year per region.

# Key outputs
The main outputs of this module are final indicators:
* Human Development Index and its independent terms (knowledge index, long and healthy life index, and the standard of living index).
* GINI coefficient based on the GDPpc.
* Gender parity index.
* Workforce per educational level.
* Accumulated public expenditure on education per capita. This output indicates the effort of the government regarding learning and training abilities in population.

# References
* Commission, E., Eurostat, for Economic Co-operation, O., & Development. (2015). ISCED 2011 operational manual : guidelines for classifying national education programmes and related qualifications. Unesco. https://doi.org/doi/10.1787/978-92-64-228368-en
* Lentzner, H. (2010). The effect of education on adult mortality and disability: a global perspective. 2010, 201–236. http://austriaca.at/?arp=0x0024fc45
* Lutz, W., & KC, S. (2010). Dimensions of global population projections: what do we know about future population trends and structures? Philosophical Transactions of the Royal Society B: Biological Sciences, 365(1554), 2779–2791. https://doi.org/10.1098/rstb.2010.0133
* Lutz, W., & KC, S. (2011). Global Human Capital: Integrating Education and Population. Science, 333(6042), 587–592. https://doi.org/10.1126/science.1206964
* United Nations Development Programme. (2020). Human development report 2020: the next frontier: human development and the anthropocene. (2020th ed.).

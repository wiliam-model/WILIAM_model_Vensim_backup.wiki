1. [General description](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Finance-module#general-description)
2. [Methodological approach](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Finance-module#methodological-approach)
3. [Data sources](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Finance-module#data-sources)
4. [Implemented policies](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Finance-module#implemented-policies)
5. [Key outputs](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/The-Finance-module#key-outputs)

# General description
The Finance module of the WILIAM model aims to simulate the evolution of household wealth over time. In doing so, it affects their demand decisions and imposes financial constraints on the purchase of vehicles and housing. This module can simulate scenarios in all 35 WILIAM regions. For most European regions the module is disaggregated into 60 household types (as explained in the section on the Economy module). For those where no data were available, a single representative household has been used. 

The three main inputs to the Finance module come from the Economy module. These three inputs are the gross savings of households, the interest rate on government debt by region (which is taken as the base interest rate) and the price of gross fixed capital formation of the real state sector. Starting from initial data on households' capital stock, households' financial assets and households' financial liabilities, households' net savings are accumulated, and these three variables are modified. Depending on the accumulated assets and liabilities, the property income that households receive or pay is calculated. This property income in turn serves to calculate households' disposable income, which is used to calculate gross savings that will change households' assets and liabilities, thus closing the feedback loop between the Finance and Economy modules.

On the other hand, there is a specific connection with transport so that the Finance module serves as a constraint to vehicle purchase. There are two key scenario parameters in this regard: the ratio of maximum annual loan payment over disposable income and the maximum years to repay a loan. These parameters, together with the interest rate on household liabilities, make it possible to calculate a maximum obtainable financing that restricts the purchase of cars if they cannot be financed with own resources and the indebtedness is above the maximum obtainable financing. The demand for cars also enters into the calculation of gross savings, closing a feedback loop between finance and transport. The representation of the relationships of the Finance module with other modules is shown in the following Figure.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/c5f495c9-90d4-4b3d-ba7b-465739f7adb4)

Figure: Financial module relationships with other modules and submodules.

# Methodological approach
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
Data for EU countries are from Eurostat: https://ec.europa.eu/eurostat/en/web/main/data/database. For regions outside the European Union, an extrapolation has been made based on population and financial values of households in low-income countries in Europe.

# Implemented policies
* Base interest rate (interest rate of government debt).
* Ratio of maximum annual loan payment over disposable income.
* Maximum years to repay a loan.

# Key outputs
* Households' capital stock
* Households' financial assets
* Households' financial liabilities
* Households' property income paid
* Households' property income received
* Households' net wealth


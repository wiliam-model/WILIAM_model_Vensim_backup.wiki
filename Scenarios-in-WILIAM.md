1. [Scenario building](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/Scenarios-in-WILIAM#scenario-building)
2. [Visualization of results](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/Scenarios-in-WILIAM#visualization-of-results)
3. [References](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki/Scenarios-in-WILIAM#references)

# Scenario building
Large-scale IAMs as WILIAM are so complex that a clear methodology is needed to successfully apply them. Many methods exist depending on the pursued objectives, such as scenario methodology, uncertainty and sensitivity analyses, scenario discovery, back-casting techniques, (simulation-based) multi-objective optimization, etc. Anyway, in all cases there will be a need to parametrize (quantify) certain parameters which are exogenous inputs for the model and have been defined by model developers as parameters defining a scenario (by contrast to model parameters which represent the structure of the model). This is obviously a subjective assessment based on expert-judgement of the model developers, as ultimately every model is made of assumptions to simplify the reality

The main objective of IAMs is to assist in the search and analysis of sustainability strategies. In order to do this,they usually compare different scenarios, which basically can be understood as normative, descriptive, or exploratory alternatives, expanding cognitive limitations from bounded realities and formulating relatable and plausible future narratives. In this sense, Scenario Methodology is a a popular and practical method to apply IAMs, which allows to design simulations and show results in a coordinated, internally consistent and structured way. To implement a scenario in WILIAM, we need to define a series of elements that will allow us to run simulations. These elements are: 

* **storylines/narratives** for broad socioeconomic trends that could be followed by societies in the future and allow to give internal consistency to all the exogenous scenario inputs which need to be parametrized,  
* **overall goals** acting as “benchmarks” to gauge whether a simulated scenario leads to a desirable solution to the identified problems, 
* **policies**, which refer to an action to modify the current situation which has been agreed by a group of people.  
* **hypotheses** are not controllable by humans and they should be the same for all sets of baseline and policy-action scenarios.   

The policies and hypotheses are introduced to the model as exogenous inputs, being possible to work both with deterministic and probabilistic information. In WILIAM, policies are often modelled as policy targets, that is, the intended effect of a given policy measure or a combination of them. But also with policy instruments and even sometimes more general policy goals, depending on the level of detail of the represented dimensions in the model. And finally, overall goals need to be set to check whether the policy portfolio tested in the simulation has fulfilled the pre-defined general goals. Since WILIAM is a multi-regional model, all these elements must take into account eventual regional heterogeinities. Hence, building a consistent scenario with WILIAM requires a deep knowledge on how the model is built. 

WILIAM has dozens of modelled policies and hypotheses and they are distributed across all the modules. Given that the possibility to simulate different sustainability strategies (Green Growth, Postgrowth, etc.) is at the core of development motivation, conventional (CO2 taxes, materials recycling, RES targets, efficiency improvements, etc.) and heterogenous (behavioral changes for diets & transport, basic income, working time reduction, alternative agricultural management practices, etc.) policies are modelled.

All these policies are gathered in a common file (_/scenario_parameters/scenario_parameters.xlsx_) which is structured by (1) a control panel collating all the policies and hypotheses structured by modules, and including a synthetic description of each one of them, and (2) one tab per module where the parametrization of each policy is performed. This structure is intended to ease model usability for non-experts, and it is available for both the Vensim (DSS and freeware Model Reader) and python versions. 

![imagen](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/54ec6aaf-d4c9-47b3-a71e-e7453e240f19)
_View of the list_policies_hypotheses sheet in the scenario_parameters-xlsx file. Here the user can find a general description of the policies modelled in WILIAM and how to modify the inputs in order to design new scenarios._


WILIAM 1.4 is still BETA as it has not been fully validated, although the level of confidence with relation to previous version has much increased.   
The by-default parametrization of the model does not consist of a fully consistently set of scenario inputs, although in general the default parametrization corresponds to current trends (dynamic), current levels (static) or sometimes convergence to "expert-judgement"-based" averages in the long-term. Any user wishing to use the model must configure their own baseline, ensuring consistency across all scenario inputs. The reference scenario available by-default when downloading the model should not be interpreted as a Business-as-Usual (BAU) or baseline scenario.
    
Although the model begins to simulate in 2005, some modules (such as the economy module) are initialized in 2015 (data constraints), so the reference year of the model is 2015 and since that year is projection period.

Despite all the scenario inputs modelled by default in the model, any user is welcome to model their own policies and hypotheses, and if any part of the structure of the model does not suits its narrative/purpose (which may be especially the case for exploring radical transformation futures), he/she is also welcome to modify the structure of the model.

_/scenario_parameters/switches.xlsx_ includes options to (de)activate links inside the model. These switches have different technical purposes such as modularizing the model and help doing testing and validation. Hence, these switches are mainly used during model development and should not be considered scenario inputs when designing and running a scenario with the full model.  

To explore further the process of designing and implementating scenarios in WILIAM, as well as to have a deeper knowledge of the concepts related to scenario methodology, the user is welcome to consult the _Guidelines for the design and implementation of scenarios in WILIAM_ (Gallego-Medina et al., 2024).

For a practical guide on how to run WILIAM, check the User Guide (WILIAM_User_Guide.pdf) distributed with the model.

We will be happy to hear about any result using WILIAM at info.wiliam [@] uva.es.

# Visualization of results
To ease results interpretation, a specific view collating the most relevant indicators by module has been developed: 'indicators_full_model'. For more detail, each module includes a specific view of 'list_outputs_and_indicators'.

For more in-depth analyses, the [Vensim Exporting Datasets tool](https://www.vensim.com/documentation/data_export.html) is recomended.

# References
* Böck, E., Eggler, L., Rohrer, M., Papagianni, S., Christodoulaki, R., & Taxeri, E. (2020). LOCOMOTION Deliverabe 8.1: Review of policy options to drive societies towards sustainability. https://www.LOCOMOTION-h2020.eu/.
* Gallego-Medina, R., Wergles, N., Capellán-Pérez, Í., López-Muñoz, P., & Miguel González, L. J. (2024). Guidelines for the design and implementation of scenarios in WILIAM. Zenodo. https://doi.org/10.5281/zenodo.13897539
* Luzzati T., Distefano T., Böck E., & Wergles N. (2021). LOCOMOTION Deliverable 8.2: Policy measures and objectives selection and formulation.
* Markovska, N., Capellán-Perez, I., Gusheva, E., Duic, N., Wergles, N., Distefano, T., Denantes, O., (2021). LOCOMOTION Deliverable 8.3: Review of storylines applied in global environmental assessments.
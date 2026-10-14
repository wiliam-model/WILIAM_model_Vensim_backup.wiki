_(Draft. New page created for v1.4)_

Environmental and social indicators can be found acoss the model in different modules. Here we focus particularly on the modelling of indicators and/or proxies of **planetary boundaries** and **SDGs**.

# Planetary boundaries
See below the status of the PBs in the model:
<img width="1499" alt="imagen" src="https://github.com/user-attachments/assets/b2124041-b902-49de-b21f-c3e1a4ef6265" />

## **Biogeochemical cycles**

The representation of nitrogen (N) and phosphorus (P) dynamics in WILIAM builds on the structure of the ANEMI model, adapting it to the model’s spatial resolution and internal consistency requirements. The implementation is organised into two main components: (i) nutrient emissions to surface water systems, and (ii) the representation of planetary boundary (PB) control variables for N and P.

_1) Nutrient emissions_

Nutrient emissions are modelled separately for nitrogen and phosphorus using equivalent system structures. Three primary sources are considered: agricultural leaching, domestic wastewater, and industrial wastewater.

* **Agricultural emissions** are computed as a function of cropland area and nutrient-specific leaching factors. To distinguish between industrial and non-industrial agriculture, a reduced leaching intensity is assumed for non-industrial areas (20% of industrial levels). Initial leaching coefficients are derived from ANEMI (based on FAO, 1996), and rescaled to ensure consistency with WILIAM cropland definitions.

* **Domestic wastewater emissions** are calculated using pollutant concentrations and treatment efficiencies following ANEMI parameterisation (Henze and Comeau, 2003). Emissions depend on the volume of untreated and treated wastewater.

* **Industrial wastewater emissions** follow an analogous structure, with distinct parameter values. In this case, water withdrawal is endogenised as a function of total population, while consumption depends on a population-weighted global GDP per capita. Additionally, **water stress** is included to support the wastewater treatment module.

The aggregated outputs of this component are total nitrogen and phosphorus emissions to surface waters, which serve as inputs to the biogeochemical representation.

_2) Biogeochemical Cycles and PB Indicators_

Due to structural constraints related to WILIAM’s temporal resolution, the full stock–flow representation of N and P cycles (as implemented in ANEMI) is not directly reproduced. Instead, the model focuses on capturing the relevant flows required to compute planetary boundary indicators.

* For **nitrogen**, the PB control variable is defined as **total anthropogenic fixation**, combining atmospheric fixation and wastewater-related inputs.
* For **phosphorus**, the PB control variable corresponds to the **flux from coastal waters to the open ocean** (Steffen et al., 2015).

> **References**: 
* FAO (1996). Control of water pollution from agriculture. FAO Irrigation and Drainage Paper No. 55. Food and Agriculture Organization of the United Nations. Available at: http://www.fao.org/docrep/w2598e/w2598e00.htm
* Henze, M., & Comeau, Y. (2008). Wastewater characterization. In: Henze, M., van Loosdrecht, M.C.M., Ekama, G.A., & Brdjanovic, D. (eds.), Biological Wastewater Treatment: Principles, Modelling and Design. IWA Publishing. https://doi.org/10.2166/9781780401867
* Turner, G. M., Larsen, K. A., & Lucas, A. (2016). The ANEMI Model: Description and Policy Applications. (Model documentation/report).
* Steffen, W., Richardson, K., Rockström, J., et al. (2015). Planetary boundaries: Guiding human development on a changing planet. Science, 347(6223), 1259855. https://doi.org/10.1126/science.1259855

## **Stratospheric Ozone Depletion**

The representation of stratospheric ozone depletion in WILIAM uses Equivalent Effective Stratospheric Chlorine (EESC) as the core indicator, which quantifies the combined ozone-depleting potential of chlorine- and bromine-containing substances in the stratosphere. The control threshold is defined as: EESC < 3 ppb.

EESC is computed as a weighted aggregation of the atmospheric concentrations of individual ODSs, accounting for their chemical composition and ozone depletion efficiency. The formulation follows established approaches (Daniel & Velders, 2010; Engel et al., 2018):
 
EESC=i∑​Ci​⋅ri​⋅(nCl,i​+α⋅nBr,i​),

where C𝑖 is the concentration (mixing ratio) of substance 𝑖, r is the fractional release, 𝑛Cl and 𝑛Br are the number of chlorine and bromine atoms, and α represents the the relative ozone depletion efficiency of bromine compared to chlorine (typically ≈60).

The set of substances includes major chlorofluorocarbons (CFCs), hydrochlorofluorocarbons (HCFCs), halons, and other halogenated compounds. Parameter values are sourced from WMO assessments and related literature. All parameters are defined assuming a mean stratospheric age of air of approximately three years, consistent with standard atmospheric chemistry modelling practices.

> **References**:
* Daniel, J. S., & Velders, G. J. M. (2010). A focus on information and options for policymakers. In: Scientific Assessment of Ozone Depletion. World Meteorological Organization.
* Engel, A., Rigby, M., Burkholder, J. B., et al. (2018). Update on Ozone-Depleting Substances (ODSs) and other gases of interest to the Montreal Protocol. Scientific Assessment of Ozone Depletion: 2018. DOI: https://doi.org/10.1594/PANGAEA.895223
* World Meteorological Organization (WMO) (2022). Scientific Assessment of Ozone Depletion: 2022. DOI: https://doi.org/10.18356/9789210011849
* Velders, G. J. M., Andersen, S. O., Daniel, J. S., Fahey, D. W., & McFarland, M. (2007). The importance of the Montreal Protocol in protecting climate. Proceedings of the National Academy of Sciences, 104(12), 4814–4819. DOI: https://doi.org/10.1073/pnas.0610328104

# SDGs
For details cf. D5.8 IAM-COMPACT.

**References**

* Capellán-Pérez, Iñigo, Ignacio de Blas, Jaime Nieto, et al. «MEDEAS: A New Modeling Framework Integrating Global Biophysical and Socioeconomic Constraints». Energy & Environmental Science 13 (febrero de 2020): 986-1017. https://doi.org/10.1039/C9EE02627D.
Mediavilla, Margarita, Mohamed Lifi, Noelia Ferreras-Alonso, Luis Javier Miguel, y Ignacio de Blas. «Analysis of the competition between land, energy and food using the TERRA module of WILIAM System Dynamics IAM». Renewable and Sustainable Energy Reviews 216 (julio de 2025): 115651. https://doi.org/10.1016/j.rser.2025.115651.

* Zenodo. WILIAM_v1.4. Versión WILIAM_v1.4. Released 30 de septiembre de 2025. https://doi.org/10.5281/zenodo.10813034.
*LOCOMOTION. WILIAM 1.4 model wiki. 2025. https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/wiki.

* NEVERMORE D4.3. D4.3 Report on the Design and Modelling of Damage Functions and Adaptation and Mitigation Policies. D4.3 NEVERMORE. Https://cordis.europa.eu/project/id/101056858/results, 2025. https://www.nevermore-horizon.eu/.

* NEVERMORE D4.5. D4.5 – Upgraded WILIAM IAM after climate damages integration. D4.5 NEVERMORE. Https://cordis.europa.eu/project/id/101056858/results, 2025. https://www.nevermore-horizon.eu/.

* IAM-COMPACT. D5.8 - Climate action in the sustainability spectrum. D5.8 IAM-COMPACT. Https://cordis.europa.eu/project/id/101056306, 2024. https://www.iam-compact.eu/.

* Engel, Andreas, Harald Bönisch, Jennifer Ostermöller, Martyn P. Chipperfield, Sandip Dhomse, y Patrick Jöckel. «A Refined Method for Calculating Equivalent Effective Stratospheric Chlorine». Atmospheric Chemistry and Physics 18, n.º 2 (2018): 601-19. https://doi.org/10.5194/acp-18-601-2018.

* Breach, Patrick A., y Slobodan P. Simonovic. «ANEMI3: An Updated Tool for Global Change Analysis». PLOS ONE 16, n.º 5 (2021): e0251489. https://doi.org/10.1371/journal.pone.0251489.

* WMO. Scientific Assessment of Ozone Depletion: 2022. GAW Report No. 278. https://www.csl.noaa.gov/assessments/ozone/2022/. World Meteorological Organization, 2022. https://www.csl.noaa.gov/assessments/ozone/2022/.



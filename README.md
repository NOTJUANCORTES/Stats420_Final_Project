# STATS 420 Final Project — The Obesity Paradox

Causal analysis of the obesity paradox in hospital mortality, using MIMIC-IV. 

Authors: Amaeya Deshpande, Kyle Torres, Samuel Guimte, and Juan Cortes.

Description: In class, we studied the obesity paradox as an average effect. Here, we investigate whether the effect varies across subgroups (e.g., by age, sex, admission type, underlying health). The objective of this analysis is to investigate the obesity paradox through causal effects within subgroups determined by significant confounders: age, sex, admission type, and underlying health. Through different causal effect estimation methods, this analysis will reveal if the obesity paradox remains consistent through all groups of the patient population or if it is concentrated within one or few.

The notebooks query MIMIC-IV through BigQuery or the `ricu` demo package. The credentialed database is not in this repository. Do not commit extracts, exports, or PhysioNet downloads. Access requires a PhysioNet credential. To reproduce our analysis, replace the project id with your own Google Cloud Project ID, which must be linked to PhysioNet/MIMIC-IV.

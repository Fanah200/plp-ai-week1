# Week 1 Assignment: AI Use-Case Brief

## Drought and Livestock Feed Shortage Early Warning System

* **The problem:** Recurrent droughts in Kenya's Arid and Semi-Arid Lands (ASALs), such as Garissa County, lead to severe pasture depletion and water scarcity. This directly threatens the livelihoods, food security, and income of pastoralist families who depend on livestock (cattle, goats, and camels).
* **The prediction:** The AI model will predict the **probability of severe pasture depletion** (High, Medium, or Low risk) in specific sub-counties 4 to 6 weeks in advance, helping local authorities and herders plan early destocking, feed distribution, or migration.
* **The data:** 
  * Historical rainfall and temperature records (from the Kenya Meteorological Department).
  * Satellite vegetation health imagery / NDVI scores (from public satellite sources like NASA or Sentinel).
  * Historical livestock market prices and borehole water levels (from the National Drought Management Authority - NDMA).
* **The paradigm:** **Supervised Learning (Classification)**. The model will be trained on historical environmental and satellite data paired with labeled past outcomes ("Severe Drought," "Moderate," or "Normal") to classify upcoming risk levels for each region.
* **The risks:** If satellite data or weather stations have poor coverage in remote rural areas, the model might underpredict drought risk for marginalized communities, causing aid and livestock feed to be unfairly delayed or misallocated to better-monitored towns.

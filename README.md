<p align="right">
  🇬🇧 <b>English</b> · 🇪🇸 <a href="README.es.md">Español</a>
</p>

# Analysis Project: Climate Impact and Wildfire Hotspots in Corrientes

## Introduction and Motivation

During the first quarter of 2022, the province of Corrientes, Argentina, went through one of the most severe environmental, economic and operational crises in its recent history. Amid a prolonged extreme drought and the historic low water level of the Paraná River, forest and rural fires had burned more than 1,000,000 hectares by the end of February that year. The scale of the disaster showed in a fire spread rate that reached 30,000 hectares per day, overwhelming traditional logistics and requiring an unprecedented deployment of firefighters, aircraft, and national and local resources.

<p align="center">
  <img src="assets/incendios-corrientes.png" alt="Composite of images from the 2022 Corrientes wildfires: affected wildlife and firefighters at work" width="75%">
  <br>
  <em>Press archive | Devastation during the Corrientes megafires (2022)</em>
</p>

This event exposed how vulnerable our territory is to the combination of adverse climate factors and the lack of monitoring of those factors. The impact threatened the province's productive base and its biodiversity, severely affecting the Iberá Reserve, the second-largest wetland in the world, and endangered native species.

<p align="center">
  <img src="assets/fire.PNG" alt="Map of wildfires in the province of Corrientes, 2021–2022" width="45%">
  <br>
  <em><a href="https://www.lapatriadaweb.com.ar/corrientes-el-mapa-de-los-incendios/" target="_blank">La Patriada Web | Map of wildfires in the province of Corrientes, 2021–2022</a> (in Spanish)</em>
</p>

This project started as an initiative to structure, clean and cross-reference large volumes of historical data from NASA satellites and ground sensors from INTA (Argentina's National Institute of Agricultural Technology). The main goal of the analysis is to show empirically the correlations between climate factors and fire ignition across the territory, and to make the case to the Government of Corrientes that a validated, complete dataset that reveals historical patterns can help prevent disasters.

---

## Project Phases

### 1. Ask

* **Defining the task:** The main goal was to analyze and quantify the historical relationship between weather variables (lack of rainfall, maximum temperatures) and the spread of wildfires in the northern region of the province of Corrientes over the last decade (2016–2026), with special focus on the anomalies of 2020–2022.
* **Identifying stakeholders:** The analysis is designed to add value for government agencies, emergency response organizations, the agricultural sector and environmental conservation organizations that need to improve their early warning systems.
* **Choosing the dataset:** I selected satellite thermal anomaly data from NASA (VIIRS and MODIS satellites) and historical weather records from INTA.
* **Setting key metrics:** The metrics chosen to track the goal were monthly rainfall (mm), average monthly maximum temperature (°C), number of fire hotspots, and Fire Radiative Power (FRP).

### 2. Prepare

* **Download and storage:** The raw data (large CSV files from NASA and INTA) was downloaded from their official portals and stored securely in Databricks' cloud environment.
* **Geospatial classification and filtering:** I applied a bounding box to isolate incidents that occurred only in northern Corrientes, ensuring the study area was spatially isolated.

<p align="center">
  <img src="assets/bb.PNG" alt="Bounding box: geographic limits" width="75%">
  <br>
  <em>Bounding box screenshot: this is where the geographic limits of the study area came from</em>
</p>

* **Assessing data credibility:** Data quality was ensured with the ROCCC framework. I identified and documented physical biases in data collection, such as satellite blindness caused by cloud cover (cumulonimbus) and ground rain gauge failures in specific months. Data sources:
    * <em><a href="https://firms.modaps.eosdis.nasa.gov/download/" target="_blank">NASA FIRMS: Archive Download</a></em>
    * <em><a href="https://siga.inta.gob.ar/#/data" target="_blank">INTA: current and historical data</a> (in Spanish)</em>

### 3. Process

* **Choosing the tools:** I chose Databricks with PySpark because of the need to process big data, and Streamlit to build the charts.
* **Auditing and error detection:** I found inconsistent data types (text in numeric columns), null values caused by weather sensor failures, and false "zeros" in time series caused by missing rows in months with no detections.
* **Transformation and cleaning:**
  * **Confidence filter:** I kept only hotspots over vegetation, discarding solar reflections and industrial anomalies with satellite confidence filters.
  * **Imputing missing values:** I developed an imputation algorithm that detected days with broken sensors at one station and automatically filled the gaps with data from a backup station.
  * **Code documentation:** The cleaning process (ETL) was documented and split into sections in a Databricks notebook, ensuring data traceability.

<p align="center">
  <img src="assets/databricks.PNG" alt="Databricks" width="75%">
  <br>
  <em>Screenshot of the Databricks cloud platform, showing the compute job running</em>
</p>

### 4. Analyze

* **Aggregating and consolidating data:** I applied spatial and temporal aggregations, reducing hundreds of thousands of raw records to a dense, lightweight "Final Analytical Table" (one row per month).
* **Organizing and formatting:** The resulting table was structured with standard typing conventions (integers for counts, decimals for rainfall and temperature), ready to be loaded into Business Intelligence software.
* **Calculations and filling gaps:** I summed rainfall and FRP and averaged temperatures, setting null fields to 0 to keep the time series charts consistent.
* **Early trends and findings:** While reviewing the table I ran a small exploratory data analysis (EDA) and found some complex relationships:
  * **Soil latency:** Months of severe drought do not cause immediate fires if they come right after months of high water saturation.
  * **Biomass depletion:** Hotspots dropped significantly after the 2022 crisis despite weather conditions favorable to fires, confirming the impact of the lack of biological fuel.

## 5. Share: Results and Conclusions

The results revealed the true nature of the environmental crises in the province of Corrientes. Visualizing these metrics reinforces the importance of data and the urgent need to bring in-depth data analysis tools into public decision-making.

#### Rainfall, number of hotspots and intensity (2020 vs. 2022)

At first glance, a simple count of hotspots makes 2020 (specifically August, with 1,518 hotspots) look like the peak of the decade.

<p align="center">
  <img src="assets/lluviafocostotal.PNG" alt="Total rainfall vs. fire hotspots (2016–2026)" width="80%">
  <br>
  <em>Total rainfall vs. fire hotspots (2016–2026): the chart shows a sharp drop in rainfall from 2020 to 2023 and a peak in hotspots in August 2020.</em>
</p>

Alongside the number of hotspots, the chart also shows an extreme drought that lasted uninterrupted from mid-2020 to early 2023. This is explained by an exceptional "triple-dip" La Niña episode, which blocked the regular rainfall pattern for three consecutive seasons.

Despite the higher number of hotspots in 2020, a deeper analysis that accounts for this accumulated drought and for Fire Radiative Power (FRP) shows that the real catastrophe happened in the first quarter of 2022.

<p align="center">
  <img src="assets/frp.PNG" alt="Total Fire Radiative Power (FRP) over time" width="80%">
  <br>
  <em>Total Fire Radiative Power (FRP): this energy metric shows that the February 2022 crisis released unprecedented energy (14,807 MW), surpassing the severity of the 2020 events.</em>
</p>

* **2020: the start of the drought and the human factor:** In the winter of 2020, La Niña was only beginning to dry out the topsoil. The large number of hotspots (1,518) was mainly due to the traditional intentional burning of grasslands for cattle and crops (statistics show that 95% of fires are intentional), a practice that got out of control. Although the energy released in 2020 was lower than in 2022, the local ecological damage was also massive: for example, San Cayetano Provincial Park lost 90% of its area and almost 100% of its wildlife to these burns [1].
* **2022: the megafires and the water collapse:** The February 2022 crisis (1,185 hotspots) was far more devastating. Wetlands have a large retention capacity and take a long time to deplete or recharge their water reserves. In 2020, the deep water table still held earlier moisture that cushioned the impact of the fire. However, after two years of La Niña drought with no recharge, by 2022 the wetlands were structurally dry. This lack of deep moisture, combined with extreme summer temperatures and human negligence, made the fire uncontrollably intense. During this period, the affected vegetation covered 11% of the total area of Corrientes. The fire reached the heart of the Iberá Wetlands, causing massive biodiversity loss and seriously threatening vulnerable species such as the maned wolf and the marsh deer [2].

#### The Seasonal Shift: When the Ecosystem Collapses

The historical heatmap and the comparison with maximum temperatures reveal a fundamental anomaly that explains the 2022 tragedy and why PREVENTION matters.

Historically (2016–2019), the peak wildfire season in Corrientes is August and September, mainly because of human activity. Temperatures in that season are not scorching (averages are around 24 °C to 26 °C). On the other hand, the extreme summer heat of January and February rarely caused serious fires, because summer rains turned the wetlands into a natural firebreak (the "sponge effect").

However, the chart shows that in 2022 this pattern broke completely: the concentration of fire shifted to the height of summer (January–February). The lack of predictive analysis tools kept the authorities from noticing in time the earlier impact of 2020 and the months of drought (the wetlands had lost their water retention capacity), letting the ecosystem burn easily at more than 40 °C.

<p align="center">
  <img src="assets/mapacalor.PNG" alt="Monthly heatmap of fire hotspots (2016–2026)" width="80%">
  <br>
  <em>Monthly heatmap (2016–2026): clearly shows the 2022 anomaly, which broke the historical August/September burning pattern and moved the critical danger to the height of summer (January and February).</em>
</p>

<p align="center">
  <img src="assets/tempfocostotal.PNG" alt="Maximum temperature vs. fire hotspots" width="80%">
  <br>
  <em>Maximum temperature vs. fire hotspots: shows how in 2022 the collapse of the wetland's "sponge effect" let fire combine fatally with extreme 40 °C temperatures, which had not caused fires in earlier wet years.</em>
</p>

#### The March 2025 Case: Fires Without Mega-Devastation

The dataset records a new peak in hotspots toward the end of the period analyzed, in March 2025 (681 hotspots). Although very concerning, its FRP shows that the intensity was much lower than in the 2022 crisis.

Two key factors explain this:

* **Residual sponge effect:** Unlike the scenario before 2022, 2025 was preceded by the rainy El Niño cycle of 2024, which partly recharged the water table and the deep wetlands. These water reserves kept the fire from penetrating the ground and causing severe structural damage to the ecosystem.
* **Biomass depletion:** The 2022 megafires consumed much of the heavy fuel. As a result, the 2025 fires, again triggered by human carelessness during a dry window, were mostly fast-burning surface pasture fires, unable to sustain the destructive radiative energy seen years earlier.

<p align="center">
  <img src="assets/en2023-mar2026.PNG" alt="Recovery and recent peaks (2023–2026)" width="80%">
  <br>
  <em>Detail of 2023–2026: reflects the earlier rainy cycle that recharged the ecosystems (the "residual sponge effect"), which softened the severity of the new rise in surface hotspots in March 2025.</em>
</p>

## Conclusion and Call to Action

The wildfire crisis in Corrientes is not an unpredictable natural event, but the result of a climate and social formula clearly shown in this analysis: Accumulated Drought + High Temperatures + Human Carelessness.

The main finding of this project is that megafires, and the conditions for their spread, can be forecast months in advance. The lack of data science tools and of teams doing continuous analysis has historically meant reacting to fire only once it is already out of control.

To prevent future ecocides and protect the province's productive and natural base, it is essential to adopt Business Intelligence systems and predictive models. Constantly monitoring the data and the accumulation of drought through dashboards would allow early decisions: banning burns at the right time, penalizing negligence in a targeted way, and deploying preventive resources weeks before a spark turns into a national tragedy.

### Possible Improvements and Scaling the Analysis

It is worth noting that this study was carried out individually and based on a limited volume of open-source information: two INTA datasets and one NASA satellite dataset. Despite these structural limitations, the analysis proved able to identify historical patterns, seasonal anomalies and risk windows months in advance.

Looking ahead, the main opportunity for improvement is expanding and diversifying the data. Adding more variables, such as vegetation water stress indexes, detailed land-use maps, population density and local inventories of firefighting resources, would allow much more robust and specific analytical models, closely fitted to the geographic and productive reality of the province of Corrientes.

Another major step forward would be integrating real-time data streams. Moving to continuous monitoring fed by automated ground weather sensors and constantly updated satellite alerts would turn this analysis into an active, real-time predictive platform.

---

### Additional References (in Spanish)

* [1] Radio Gráfica. (2020). *Incendios en Corrientes: El Parque San Cayetano perdió casi el 100% de su fauna.* (Wildfires in Corrientes: San Cayetano Park lost almost 100% of its wildlife.)
* [2] National Geographic. (2022). *Incendios en Argentina: las pérdidas, sus causas y la destrucción masiva de biodiversidad.* (Wildfires in Argentina: the losses, their causes and the massive destruction of biodiversity.)

# Midterm Assignment – Answer Sheet

**Student name:** _Mashal Riaz_
**Date:** _16 December 2026_

## Preparation: existing Digital Twins

### Example 1: _Social Digital Twin – Twekkelerveld, Municipality of Enschede_

**Link for access:** _URL_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _1. Case Study and Area of Interest

Given the history of Twekkelerveld as a post-war residential neighborhood with social housing and mixed stock of buildings, in addition to other aspects such as energy affordability, heat stress and the gaps between high demand for energy with limited green infrastructure provides an opportunity to explore the possibility of connecting the social aspects to the physical infrastructure-based challenges (Athid et.al. 2026). The proposed project explores the possibility of combining data vegetation data and associated indicators from municipal tree inventory/green spaces, energy use intensity and social cohesion indicators from CBS to explore the interaction of these aspects rather than treating them as independent. 

The key reasons for this approach are as follows;
1.	It provides an opportunity for sector analysis by integrating building (LOD1), energy and ecology information simultaneously. 
2.	The purpose of adding a social dimension is to explore the correlation between physical interventions and the experience of residents. 
3.	Keeping in view the data preparation and testing requirements, development of correlation between the physical and social dimensions, a neighbourhood-scale model with LOD1 for buildings is more feasible to build within the given timeframe in comparison to a larger/municipality scale area. 
._ |
| What questions can it answer? | _Your answer here._ |
| What is positive? | _Your answer here._ |
| What would you have done differently? | _Your answer here._ |
| Who are the target audience and stakeholders? | _The digital twin proposed to be developed in the project is envisioned to be used by the Municipality of Enschede to address the conditions in Twekkelerveld. The idea behind this project is to adopt a socio-technical approach to the challenges in the neighborhood. Twekkelerveld is the choice of study area as the neighborhood is faced with various challenges and a digital twin can address these problems by integrating energy, ecology and adding am aspect of citizen participation in term of social cohesion to establish  correlation. There is already existing neighborhood-scale digital-twin research that explores the integration of energy, urban heat, building geometry and perform scenario planning for suitable interventions that can be adopted by the municipality to mitigate the challenges. The proposed project aims at adding a citizen-centred social layer for Twekkelerveld to establish a correlation. The twin envisions providing support for planning and/or decision making at municipality level by exploring spatial correlations rather than causation. Depending upon the indicators considered, an area with more trees, low energy use and high social cohesion does not imply a high degree of social cohesion, as other associated factors may play a role in explaining the pattern. ._ |
| How are outcomes measured? | _Your answer here._ |

### Example 2: _name of the Digital Twin_

**Link for access:** _URL_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _Your answer here._ |
| What questions can it answer? | _Your answer here._ |
| What is positive? | _Your answer here._ |
| What would you have done differently? | _Your answer here._ |
| Who are the target audience and stakeholders? | _Your answer here._ |
| How are outcomes measured? | _Your answer here._ |

## 1. Decision Making

### 1.1 Your study case

**Study case:** _Your answer here._

**What is your Digital Twin goal?**

_Your answer here._

**What questions can your Digital Twin answer?**

- _Your answer here._

**Who are your target audience and stakeholders?**

Add one row for each stakeholder.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| _Name_ | _Your answer here._ | _Your answer here._ | _Your answer here._ | _Level and short reason_ | _Level and short reason_ |

**Summary of the user requirements: what are the expected outcomes and measurements?**

_Note_: this is not related to the performance of the Digital Twin nor to the quality of your work. Think of what are the users expectations and what are the things they want to see in the Digital Twin.

_3.	Requirements and Functionalities

In line with the backward-chaining approach, the user planning and/or decision-making is translated into basic indicators and then into functions (Cárdenas-León et.al. 2026).
User Question	Indicator	Required Functionality
What are the key areas with lower social cohesion?	Social Cohesion Score from CBS	Mapping and comparison of scores based upon the available values
Which locations have high concentration of green spaces?	Tree counts/location with higher green areas 	Visualization and summarization of green spaces  
Which locations have high energy intensity?	Energy Use Intensity (EUI) (units and reference period included)	Spatial comparison and display of EUI distribution 
Which areas have the overlap between three aspects?	All three dimensions (energy, green spaces and social cohesion together)	Overlay analysis/Multicriteria analysis for identification of spatial distribution (Athid et.al. 2026)
Which areas should be prioritized for increasing green spaces?	Combing the patterns of all three indicators	Comparison with baseline scenario between all three indicators

3.1.	Core Functionalities
The twin will primarily focus on displaying Twekkelerveld as a 3D neighbourhood model with buildings by building type (LOD1), along with displaying EUI, trees inventory and social cohesion layer separately. For visualization, the user can select a specific area, and its indicator values will be displayed for inspection. The twin will also focus on comparison of spatial distribution of the three input datasets, with visualization of an intervention showing impact of added green space/ vegetation in a priority area. The scenario view can be exported by the user. One key detail is significant, since the data from CBS about social cohesion is originally statistical with limited geographical availability, mainly municipality or neighborhood scale, the street level scores will not be included. 

._

**How will you measure these outcomes?**

Define a few SMART indicators. Each indicator must be Specific, Measurable, Achievable, Realistic and Timely.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| _Example: Shaded sidewalks_ | _Sidewalk in shade at 15:00, measured with a 3D GIS shadow analysis._ | _% of sidewalk length_ | _Monthly_ |
| _Indicator 1_ | _Your answer here._ | _Your answer here._ | _Your answer here._ |
| _Indicator 2_ | _Your answer here._ | _Your answer here._ | _Your answer here._ |

Add as many indicators as you need.

## 2. Collection and Interactions

### 2.1 Data needs

Explain which data you need, whether it is available, and whether it is open source or proprietary.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| _Dataset_ | _Architecture Design
The recommended architecture has two distinct phases. The first focuses on data preparation and analysis followed by the second phase of visualization and presentation of results in 3D (Figure 1). 



 
Figure 1

4.1. Data Services 
4.1.1.	CBS StatLine API: For retrieving social cohesion data at the desired geographical extent, the StatLine portal of (Statistics Netherlands) CBS will be used (https://www.cbs.nl/en-gb/participants-survey/people/overview/social-cohesion). License – (CBS General Open Data (StatLine) - CC BY 4.0, available for research-based use with appropriate attribution. 
4.1.2.	Green-space and Trees Service: For green spaces/trees data acquisition PDOK Basisregistratie Grootschalige Topografie (BGT OGC API) will be used (https://api.pdok.nl/lv/bgt/ogc/v1). License - CC0 1.0 (Public Domain), available for research-based use with attribution recommended. 
4.1.3.	Energy Use Intensity (EUI) dataset: For EUI, the EP-Online webservice (geregistreerde energielabels) will be used. (https://data.overheid.nl/en/dataset/ep-online-webservice--geregistreerde-energielabels-). 

4.1.4.	Data Storage and Processing: All three datasets and their different versions (baseline and different stages of analysis) will be stored as geodatabase in ArcGIS Pro, for harmonization of coordinate systems, aggregation and developing alignment among the calculated correlations. 
4.1.5.	Services Provided: The processed datasets will be published through OGC API Features as it supports the use and query by end-users. In comparison to Twinmotion, that requires already prepared 3D exports, OGC API features allow ease of use without need for in-depth geospatial knowledge.
4.1.6.	Choice of Architecture: In comparison to Blender and Twinmotion, the geospatial database approach is well suited for preserving data attributes, allowing multiple iterations of data analysis and still providing room for reuse of the data. Blender and Twinmotion are better suited for modelling and visual representation, however, with the proposed approach, aimed at exploring the correlation between the three datasets, this approach is better suited.  

5.	Data Inventory
Data	Source	Format	Licence
Social Cohesion Score	CBS StatLine 	CSV or StatLine API	(CBS General Open Data (StatLine) - CC BY 4.0
Tree Inventory/ Green-space polygons	Municipality of Enschede/PDOK	GeoPackage, GeoJSON, Shapefile 	License - CC0 1.0 (Public Domain)
Energy Use Intensity (EUI)	EP-Online webservice (geregistreerde energielabels)	GeoPackage 	
Building Footprints	Basisregistratie Adressen en Gebouwen (OGC API)	GeoPackage 	Public Domain Mark 1.0 (CC0 / Publiek Domein)

The three core themes of analysis are social cohesion, energy and greenspaces. The building footprints will support the EUI and provide a 3D context, not for the purpose of performing analysis on the dataset itself. The choice of LOD1 is motivated to show the distribution type of buildings and the correlation between green spaces and buildings. Blender will be used for preparation of geometry and classification, while Twinmotion will support the visualization. 
._ | _Your answer here._ | _Your answer here._ | _Your answer here._ | _Your answer here._ |

Add as many datasets as you need.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

_Your answer here._

### 3.2 How can you process the data?

_Your answer here._

### 3.3 Flowchart

Show the relationships and processes that need to occur in your Digital Twin. Save an image in `figures/` or write the flowchart in [Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).

<!-- Uncomment and update this line to show your image:
![Flowchart of the Digital Twin](figures/flowchart.png)
-->

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| _Processing or visualization step_ | _6.	Methodology
The main steps of methodology include data acquisition for the neighbourhood of Twekkelerveld, the administrative boundary, social cohesion, greenspace, EUI and building data, harmonizing the data formats and coordinate systems, preparing the main database composed of original datasets; developing and maintaining subsequent versions of database for every important step of the analysis. This will be followed by performing spatial analysis to derive a spatial analysis between the input datasets with alignment between spatial units and time-period. The analysis will be documented and critically reflected upon identifying limitations of the methodology and propose recommendations for integration of real-time data and its potential impact on the results (Figure 2). 
 

7.	User Interface Mock-up
The User will see a Twinmotion 3D view with an indicator panel, where the prepared data (analysis results) will be compiled in QGIS/ArcGIS Pro and linked to the model for visualization. 
i)	Baseline: current distribution of the input layers
ii)	Scenario: Illustrating addition of trees/green spaces and its impact on the neighborhood 
The User will be able to switch between the input indicator layers, inspect the spatial patterns between the layers and compare the baseline and simulated scenario. The social cohesion indicator will remain only an observed value in both scenarios and remain unchanged with the increase in trees/green spaces (Figure 3).  




 
Figure 3
._ | _8.	Risks and Fallback
Risk	Fallback
CBS social cohesion data availability at the desired level 	The data will be represented at the available scale, and the correlation with street level/ neighborhood scale will not be claimed 
Harmonizing spatial units and time period 	Aggregating all the indicators to a common/comparable spatial unit and using the reference period that are closest in comparison.
._ | _Work Plan
S.No.	Activity	Duration	Approach	Alternate Plan
1.	Data Collection 	14-18 December, 2026		
2.	Data Preparation (Indicators, aligning data format, developing the main database(original) and another to be used for analysis 	1-	4 January, 2027	Data to be prepared in MS Excel (statistical), for spatial data QGIS/ArcGIS Pro is to be used (already installed), database to be developed in QGIS/ArcGIS Pro	
3.	Development of Twin/Analysis 	5-15 January, 2027	Integration of input data, exploring the correlation, visualization 	In case of challenges with data visualization in Blender, the possibility of exploring to one of the options/tools from Track B will be taken up at the earliest 
4.	Compiling Results/Report Writing 	16-18 January, 2027		
1.		Presentation/Video	19-21 January, 2027	Canva/MS Powerpoint 	


References
Athid, R., Koeva, M., Nourian, P., and Krämer, U.-B.: A Digital Twin to Improve the Sustainability of Neighbourhood Scenario Planning, ISPRS Ann. Photogramm. Remote Sens. Spatial Inf. Sci., XII-4/W2-2026, 17–24, https://doi.org/10.5194/isprs-annals-XII-4-W2-2026-17-2026, 2026.

Cárdenas-León, I., Nourian, P., Koeva, M., & Pfeffer, K. (2026). Where to start with urban digital twins? Backward-chaining key indicators for cross-sector water, heat, and housing impact analysis. Computers, Environment and Urban Systems, 131, 102512. https://doi.org/10.1016/j.compenvurbsys.2026.102512


._ |

## 4. Insights

### 4.1 UI mockup

Create the mockup by hand, in Figma or with a similar tool, and save an image in `figures/`.

<!-- Uncomment and update this line to show your image:
![UI mockup of the Digital Twin](figures/ui-mockup.png)
-->

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

_Your answer here._

**What are the expected outcomes?**

_Your answer here._

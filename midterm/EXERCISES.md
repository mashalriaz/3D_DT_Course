# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** _Mashal Riaz_
**Date:** _16 December, 2026_

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [ ] **Track A – no programming:** the 5 initial exercises

---

## Track A – no programming

### Exercise A1: _Visualizing Existing Data from AHN and 3DBAG_

Exercise 1 - Visualizing Existing Data from AHN and 3DBAG
Following the exercise manual, the data from AHN was downloaded (the same tiles as mentioned in the tutorial. TerreSculptor 4.0 was installed and the data was explored in the software by modifying the dimensions and colours, cropping the original data tile, to reduce the data volume. Though there were no significant challenges related to data download and process, the TerreSculptor 4.0 did not have an activation key, and the software would run in the Demo mode for 5-6 minutes before ending the session automatically. To resolve this, TerreSculptor 4.8 was downloaded to complete the exercise, but the problem persisted. 
Blender was downloaded and used for processing Tile 8-968-664 only following the tutorial. The analysis steps for 3D visualization were followed, however there was a challenge in converting the coordinate system in Transform section (Figure 9) did not have any option to change the coordinate system to the (Dutch RD New coordinates), while the screenshots provided with the tutorial had this button, and this problem could not be resolved. 


![Exercise A1 result](figures/track-a/a1_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A2: _Making a 2D building plot in QGIS and exporting it to Blender_

**QGIS was pre-installed in the system with the XYZ Tile (OpenStreet Map) already present in the viewer tab. The Horst building outline was digitized following the tutorials with use of buffering and editing toolbar to digitize the polygon, create a separate polygon to connect the water body with the building and export both layers as ESRI shapefiles with adjusted coordinates to local Dutch coordinate system followed by storing temporary layers as permanent ones. In Blender, the GIS extension was installed and used to edit the vertices by snapping them together to prepare a building output. There was no significant challenge experienced during the exercise except for adjusting the viewer in Blender as with minor zooming in or out the frame tends to readjust itself. This problem was solved by adjusting the X,Y,Z, -X,-Y and -Z coordinates in the viewer. **

![Exercise A2 result](figures/track-a/a2_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A3: _Creating a 3D building in Blender_

**For this exercise, the building model created in previous exercises was used. One of the most significant challenges faced in this exercise was the automatic not responding mode of Blender and shutting down of the session when adding a new material layer was selected to be added for the building. This challenge could not be resolved despite refreshing and re-installing Blender a few times, hence only a basic material change for the building by selecting the outer walls and enabling the “Dissolve Orthogonal Edges” to delete the floating walls was followed, and using the existing material templates already present in the “Materials” section, the data layer was then exported in FBX (.fbx).**

![Exercise A3 result](figures/track-a/a3_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A4: _Creating a 3D road network from OSM Data_

**Following the polygon preparation from previous exercise, the shapefile was created using the create polygon tool in the editing toolbar in QGIS. The data was exported into Blender as shapefiles using BlenderGIS Add-On. However, despite smaller project boundary, the volume of data, with both roads and buildings caused slow data processing in Blender. In exercises where Blender is required to be used, a smaller subset of dataset supports comparatively quick analysis without risk of the session shutting down due to high data volume. In the view tab in Blender, the dimensions were adjusted to ensure the visibility of the data layers. This was followed by using the Extrude Region tool to adjust the thickness of the network and saving the project as Smart UV Project .  **

![Exercise A4 result](figures/track-a/a4_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A5: _name of the exercise_

**Result**

![Exercise A5 result](figures/track-a/a5_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

![Exercise B1 result](figures/track-b/b1_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/b2_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

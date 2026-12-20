# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** Mashal Riaz
**Date:** 16 December 2026

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [x] **Track A – no programming:** the 5 initial exercises
- [ ] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration (Exercise 06)
- [ ] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1:Visualizing Existing Data from AHN and 3DBAG

**Result**

![alt_text](figures/track-a/a1_result.png)<"https://github.com/user-attachments/assets/577de5cb-309c-4531-8d5a-b09378e93e8d" />
![alt_text]"https://github.com/user-attachments/assets/728f9a0e-221d-4fb6-80b0-1718449b5880" />
![alt_text]"https://github.com/user-attachments/assets/17c40570-b878-43e1-839e-8982e0bf1363" />
![alt_text]"https://github.com/user-attachments/assets/4efa6992-c083-4254-88ff-7e322c44787c" />
![alt_text]"https://github.com/user-attachments/assets/ccda53f1-259b-40b1-b05d-c1beb7183719" />

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Following the exercise manual, the data from AHN was downloaded (the same tiles as mentioned in the tutorial. TerreSculptor 4.0 was installed and the data was explored in the software by modifying the dimensions and colours, cropping the original data tile, to reduce the data volume. Though there were no significant challenges related to data download and process, the TerreSculptor 4.0 did not have an activation key, and the software would run in the Demo mode for 5-6 minutes before ending the session automatically. To resolve this, TerreSculptor 4.8 was downloaded to complete the exercise, but the problem persisted. 
Blender was downloaded and used for processing Tile 8-968-664 only following the tutorial. The analysis steps for 3D visualization were followed, however there was a challenge in converting the coordinate system in Transform section (Figure 9) did not have any option to change the coordinate system to the (Dutch RD New coordinates), while the screenshots provided with the tutorial had this button, and this problem could not be resolved. 
_
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A2: Making a 2D building plot in QGIS and exporting it to Blender

**Result**

![Exercise A2 result](figures/track-a/a2_result.png)![alt_text]"https://github.com/user-attachments/assets/d23fc1c7-1539-4e47-b9c1-975a2915bff1" />
![alt_text]"https://github.com/user-attachments/assets/8bb66420-921f-452e-b39c-a805cf6e1074" />
![alt_text]"https://github.com/user-attachments/assets/5e6c678f-1649-476e-978e-16ddd9c01ded" />
![alt_text]"https://github.com/user-attachments/assets/05ccff4c-969c-4843-90c5-d7fb9defab73" />
![alt_text]"https://github.com/user-attachments/assets/16e95d38-bfbe-4ae0-ad16-1651c33286ab" />


_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _QGIS was pre-installed in the system with the XYZ Tile (OpenStreet Map) already present in the viewer tab. The Horst building outline was digitized following the tutorials with use of buffering and editing toolbar to digitize the polygon, create a separate polygon to connect the water body with the building and export both layers as ESRI shapefiles with adjusted coordinates to local Dutch coordinate system followed by storing temporary layers as permanent ones. In Blender, the GIS extension was installed and used to edit the vertices by snapping them together to prepare a building output. There was no significant challenge experienced during the exercise except for adjusting the viewer in Blender as with minor zooming in or out the frame tends to readjust itself. This problem was solved by adjusting the X,Y,Z, -X,-Y and -Z coordinates in the viewer. _
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A3: Creating a 3D building in Blender

**Result**

![Exercise A3 result](figures/track-a/a3_result.png)![alt_text]"https://github.com/user-attachments/assets/3eaea044-2c4a-4f49-a066-abd297571f76" />


_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  For this exercise, the building model created in previous exercises was used. One of the most significant challenges faced in this exercise was the automatic not responding mode of Blender and shutting down of the session when adding a new material layer was selected to be added for the building. This challenge could not be resolved despite refreshing and re-installing Blender a few times, hence only a basic material change for the building by selecting the outer walls and enabling the “Dissolve Orthogonal Edges” to delete the floating walls was followed, and using the existing material templates already present in the “Materials” section, the data layer was then exported in FBX (.fbx).
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A4: Creating a 3D road network from OSM Data

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)![alt_text]"https://github.com/user-attachments/assets/acab0fc4-e3c7-448b-b08d-fa8d92d6080a" />
![alt_text]"https://github.com/user-attachments/assets/52eaebad-28b5-4c82-b7a2-2226ca404a04" />
![alt_text]"https://github.com/user-attachments/assets/38b35850-f808-4376-abd3-2b21e31e2299" />

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
 Following the polygon preparation from previous exercise, the shapefile was created using the create polygon tool in the editing toolbar in QGIS. The data was exported into Blender as shapefiles using BlenderGIS Add-On. However, despite smaller project boundary, the volume of data, with both roads and buildings caused slow data processing in Blender. In exercises where Blender is required to be used, a smaller subset of dataset supports comparatively quick analysis without risk of the session shutting down due to high data volume. In the view tab in Blender, the dimensions were adjusted to ensure the visibility of the data layers. This was followed by using the Extrude Region tool to adjust the thickness of the network and saving the project as Smart UV Project .  
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A5: _Exercise could not be completed due to invalid account error_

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

### Exercise B1: Experimenting with 3D modelling

**Result**

![Exercise B1 result](figures/track-b/b1_result.png)![alt_text]"https://github.com/user-attachments/assets/758947c9-c246-444c-839f-d1f8b5e45ef2" />
![alt_text]"https://github.com/user-attachments/assets/75576b0d-de3b-43f2-98c0-eeca1dbb129d" />
![alt_text]"https://github.com/user-attachments/assets/29e36c20-5d21-4423-8167-40ac71a90ed0" />
![alt_text]"https://github.com/user-attachments/assets/8a5d9ebb-65e1-449f-bd59-21adbe56fd40" />
![alt_text]"https://github.com/user-attachments/assets/f6f8a288-b836-4000-a978-157dbca2d6cb" />
![alt_text]"https://github.com/user-attachments/assets/16f90d45-6ab5-4df7-9dae-dd9d54216a20" />

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  In this exercise, the main activities followed were converting existing 2D spatial information into 3D visualizations in SketchUp. After uploading the 2d CAD plans of a building, the Push/Pull tool was used to add some volume to the 3D model followed by changing the colour from grey to red using the paint bucket. The main challenge was attaching different material from the library, as the V-Ray for SketchUp model could not connect to SketchUp due to licensing issue, the issue could not be resolved as the downloaded version of SketchUp was only a seven-day trail version, however the rest of the operations including lengthening of the line, copying object and mirroring were performed. Due to the presence of pre-existing models, performing different operations on the model was not difficult however, some practice is required to adjust the dimensions and change the material of the building. For the 3D Data Capture from New Data, a building on the University campus was selected, and nine images were captured for the exercise. Out of those images, only four were used and accepted by 3DF Zephyr. Since the top of the building were clearly visible in comparison to the lower portion, the point cloud and mesh generated were mostly representative of the visible part. This challenge could be solved by taking pictures from a close range, covering all main sides and angles of the building so that the point cloud and mesh could be reconstructed accurately in 3DF Zephyr. Also building with close by objects that can intrude into the picture, a tree in this case is also a reason for the low accuracy of the true height of the object. 
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._



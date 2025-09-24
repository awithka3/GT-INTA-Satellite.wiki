# Identifying the Boswash Megaregion

The following outlines the step-by-step process for identifying the Boswash Megaregion using satellite data. The primary tool used is **QGIS**, an open-source GIS application.

---

## Step-by-Step Process

1. **Obtain Nighttime Light VIIRS Data**
   - Downloaded the **2022 annual VIIRS dataset** from the Colorado School of Mines.
   - Dataset: [2022 VIIRS Nighttime Light Data](https://eogdata.mines.edu/nighttime_light/annual/v22/2022/VNL_v22_npp-j01_2022_global_vcmslcfg_c202303062300.median.dat.tif.gz).
   - **Key Information**:
     - Each pixel in the dataset represents the level of artificial lighting during nighttime.
     - Acts as a proxy for human activity and metrics such as urbanization, economic growth, and population density.

2. **Filter the Dataset**
   - Applied a **threshold of 0.9** to identify large, connected areas consistent with established megaregions.
   - **Purpose**:
     - Detect additional contiguous regions of development that could qualify as megaregions.

3. **Vectorize the Raster Data**
   - Used the QGIS **Processing Toolbox** to vectorize the raster data.
   - Resulted in multiple polygons for further processing.

4. **Extract Relevant Polygons**
   - Focused on polygons with the attribute `DN = 1` to create a new set of relevant polygons.

5. **Buffer the Polygons**
   - Applied a **buffer of 0.009 degrees** (approximately 10 meters) to the polygons.
   - **Pros of Buffering Before Filtering**:
     - Preserves boundary details by extending regions outward by 10 meters.
     - Reduces irregular results at the edges of megaregions.
   - **Cons of Buffering Before Filtering**:
     - Introduces overlapping polygons, requiring further cleanup using the **dissolve toolbox**.

6. **Dissolve Overlapping Polygons**
   - Used the **Dissolve Toolbox** to remove duplicate vertices and merge overlapping polygons.

7. **Calculate Polygon Areas**
   - Used an **area calculator** to compute the size of each polygon.

8. **Filter by Area**
   - Applied a threshold of **20,000 km²**
   - **Purpose**:
     - Excludes smaller areas
     - This value highlights large, intense light areas associated with megaregions, allowing visualization of established megaregions.
     - Excludes smaller regions while ensuring potential megaregions aren't unnecessarily filtered out.

9. **Delete Holes**
   - Applied the **Delete Holes** feature to remove unnecessary data within polygons.
   - **Purpose**:
     - Maintains dataset uniformity and integrity.
     - Ensures uniformity/integrity of our dataset by preventing parks or low-activity areas surrounded by a megaregion from being excluded.

---

## Raster Results

 - Final Result

![image](img/sr1.png)

 - No Buffer Step

![image](img/sr2.png)

 - Buffer after Filtering Area

![image](img/sr3.png)

 - No Hole Deletion

![image](img/sr4.png)





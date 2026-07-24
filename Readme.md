# SAR Crop Acreage Estimation Pipeline

This notebook estimates village-level kharif crop acreage for 29 villages using a multi-source SAR workflow.

## Pipeline Summary

### 1. Data Preparation
We used the following datasets:
- Sentinel-1 RTC kharif stack (VV, VH)
- Sentinel-1 RTC rabi stack
- ALOS/PALSAR L-band (HH, HV)
- Sentinel-1 InSAR coherence stack
- Capella X-band SAR
- Dynamic World cropland probability (used only as offline labels)
- Village boundary shapefile

All layers were reprojected to a common 20 m grid.

---

### 2. Feature Engineering
We built a radar-only feature stack using:
- Sentinel-1 temporal summary statistics
- VH/VV ratio and Radar Vegetation Index
- individual Sentinel-1 dates
- ALOS HH, HV, and texture layers
- coherence pairs and coherence summary statistics
- Capella backscatter, temporal range, and texture
- rabi-season Sentinel-1 summary features

---

### 3. Cropland Classification
Dynamic World cropland probability was used only during training:
- pixels with label > 0.3 were treated as cropland
- a 5-model `HistGradientBoostingClassifier` ensemble was trained
- each model used a random 88% subset of features
- predictions from all models were averaged into a final cropland probability map

---

### 4. Village Aggregation
For each village:
- cropland fraction was computed from pixels with probability > 0.5
- cultivated area was estimated as:

\[
\text{cultivated area} = \text{village area} \times \text{cropland fraction}
\]

---

### 5. Calibration and Submission
Village totals were calibrated using a shrinkage-based scaling formula to match the expected spread of cultivated area across villages.

A fixed regional crop proportion was then applied to split each village total into:
- Rice
- Cotton
- Maize
- Bajra
- Groundnut

The final output was written in competition submission format:
`ID, Rice_ha, Cotton_ha, Maize_ha, Bajra_ha, Groundnut_ha`

---

## Final Workflow
1. Load and align all SAR datasets  
2. Build radar feature stack  
3. Train 5-model gradient boosting ensemble  
4. Predict cropland probability map  
5. Aggregate to village cultivated fraction  
6. Apply calibration and crop split  
7. Export final submission

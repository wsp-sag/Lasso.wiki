
| **Variable Name** | **Source** | DBF Name (if applicable) | former name |
|-------------------|------------|----------|-----|
| lanes | network standard <-- osm + MRCC | lanes | LANES |
| HOV | network standard | | HOV |
| access | network standard | | |
| transit_priority | network standard / osm | t_priority | T_PRIORITY |
| traveltime_assert | network standard / osm | ttimeassrt | T_MANTIME |
| distance | calculated in lasso or from geometry if missing from network standard | distance | DISTANCE |
| roadway | network standard / osm | roadway | ASGNGRP | 
| name | network standard / osm | name | NC_NAME |
| roadway_class | calculated in lasso on input | rdclass | RCNUM |
| price_<time>_<group> | calculated in lasso on write out | P_XX_YYYY | ?
| access_<time>_<group> | calculated in lasso on write out | A_XX_YYYY | ?
| roadway_class_index | calculated in lasso on write out | rdclass_ix | RCI
| mpo | calculated in lasso on write out| mpo | MPO |
| area_type | calculated in lasso on write out | area_type | AREA |
| county | calculated in lasso on write out | county | COUNTY |
| centroid_connector | calculated in lasso on write out | centroid | CENTROID |
| mrcc_id | calculated in lasso on input from spatial join to MnDOT data | mrcc_id | TGLID |
| AADT | calculated in lasso from spatial join to MnDOT data
| count_year | calculated in lasso from spatial join to MnDOT data | count_year | 
| count_AM | calculated in lasso from spatial join to MnDOT data | count_AM |
| count_MD | calculated in lasso from spatial join to MnDOT data | count_MD |
| count_PM | calculated in lasso from spatial join to MnDOT data | count_PM |
| count_NT | calculated in lasso from spatial join to MnDOT data | count_NT |
| count_daily | calculated in lasso from spatial join to MnDOT data | count_day |  

Dropped variables from old MetCouncil network:

 * NC_SPD
 * TOM  
 * TOM_FRC_ID  
 * CID
 * FUN_CLAS
 * SHAPE_LENGTH
 * PA
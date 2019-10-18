
| **Variable Name** | **Source** | DBF Name (if applicable) | former name |
|-------------------|------------|----------|-----|
| county | calculated in lasso | county | COUNTY |
| transit_priority | network standard / osm | t_priority | T_PRIORITY |
| traveltime_assert | network standard / osm | ttimeassrt | T_MANTIME |
| distance | calculated in lasso or from geometry if missing from network standard | distance | DISTANCE |
| mrcc_id | calculated in lasso from spatial join to MnDOT data | mrcc_id | TGLID |
| name | network standard / osm | name | NC_NAME |
| area_type | calculated in lasso | area_type | AREA |
| HOV
| lanes | network standard <-- osm + MRCC | lanes | LANES |
| centroid_connector | calculated in lasso | centroid | CENTROID |
| roadway_class | calculated in lasso | rdclass | RCNUM |
| roadway_class_index | calculated in lasso | rdclass_ix | RCI
| mpo | calculated in lasso | mpo | MPO |
| roadway | network standard / osm | roadway | ASGNGRP | 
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
RIF TODO LIST
=============

* David Morley, September 2017
* Peter Hambly, October 2017

# Java

1.	Note that Kevin Garwood was the lead Java developer who left in March 2017. Since then there has not been a full-time Java developer 
    working on the RIF. The below are just things that I have noticed and not had the time and/or expertise in Java to fix.

2.	DataStorageLayer is split into ms and pg. All web services have either /ms or /pg in the URL to signify which database is being used.
    This needs to be refactored into a common super class for both databases and dispense of the two separate lumps of code for each 
	database type. The actual differences between ms and pg are not very big. The RIF works the way things are now, but there is a lot 
	of duplication of code and it will cause a huge maintenance problem in the future.

3.	The R script uses ODBC. Now that JRI is used this can be changed to JDBC to allow Linux version of RIF.

4.	Improved logging. [PH done September 2017]; including correct error recovery tracing.

5.	Still A LOT of redundant, dead-end, stubbed, duplicate or unused code resulting from the lack of initial scoping as to what the RIF 
    was going to do.

6.	Risk Analysis: The Front-end can supply the following to the middleware as part of the JSON submission posted as submitStudy:
	type = 'risk_analysis_study';
	```
            areaType = 'risk_analysis_study_area';
	```
	OR
	```
            type = "disease_mapping_study";
            areaType = "disease_mapping_study_area";
	```
	
	Depending on the study type selected by the user. Currently, only disease mapping will 	work. If you attempt to submit risk_analysis you will get an error. This lump of JSON is read 	by the middleware as getRIFSubmissionFromJSONSource(inputStream).

	Also, each map area has a band attribute (for disease mapping this is not expected by the middleware and is not used (Sequential and unique band IDs are assigned in the database by 	Peter). For risk analysis, the bands assigned by the user in the front-end must be used.

	```"map_areas":{"map_area":[{"id":"01.008","gid":8,"label":"01.008","band":1}]}```

	THERE IS NOTHING IN THE MIDDLEWARE/DATABASE/R TO HANDLE RISK ANALYSIS (at least I don't think so)

	There exists a class 'DiseaseMappingStudy' this will probably form the basis of a risk 	mapping study processing via runStudyThread. 
	Either by incorporating risk analysis into this class, or duplicating the class, renaming to RiskAnalysisStudy and adjusting to 
	handle risk analysis.

	The best possible outcome here is that we just have to keep the diseaseMappingStudy class as it is (assuming that the extract table 
	for disease mapping and risk analysis can be the same). Then, within this class there is some kind of switch that just sets of a 
	different R script to run risk analysis.

	Anna FS is tasked to write the associated R script to do risk analysis. This will be run in the RIF using JRI as is the disease 
	mapping Bayesian INLA R script.

7.   Rengine not being shutdown correctly on reload of service:
     ```
     Cannot find JRI native library!
     Please make sure that the JRI native library is in a directory listed in java.library.path.

     java.lang.UnsatisfiedLinkError: Native Library C:\Program Files\R\R-3.4.0\library\rJava\jri\x64\jri.dll already loaded in another classloader
        at java.lang.ClassLoader.loadLibrary0(Unknown Source)
        at java.lang.ClassLoader.loadLibrary(Unknown Source)
        at java.lang.Runtime.loadLibrary0(Unknown Source)
        at java.lang.System.loadLibrary(Unknown Source)
        at org.rosuda.JRI.Rengine.<clinit>(Rengine.java:19)
        at rifServices.dataStorageLayer.pg.PGSQLSmoothResultsSubmissionStep.performStep(PGSQLSmoothResultsSubmissionStep.java:183)
        at rifServices.dataStorageLayer.pg.PGSQLRunStudyThread.smoothResults(PGSQLRunStudyThread.java:257)
        at rifServices.dataStorageLayer.pg.PGSQLRunStudyThread.run(PGSQLRunStudyThread.java:176)
        at java.lang.Thread.run(Unknown Source)
        at rifServices.dataStorageLayer.pg.PGSQLAbstractRIFStudySubmissionService.submitStudy(PGSQLAbstractRIFStudySubmissionService
     ```
     The solution is to restart tomcat. Server reload needs to stop R. This requires a @WebListener 
	 [Context Listener (javax.servlet.ServletContextListener)].
  
# JavaScript

1.	Code mostly works - may need some tidying in places

2.	Export map to png functionality. This is very difficult to implement as it is not really supported in Leaflet and in all browsers. 
    In reality, this functionality may have to be removed. The user can download the data to import into a GIS anyway. Another option 
	would be to recommend the use of making the map full screen then using the Print Scrn button to copy to clipboard. Same goes for the export D3 to png code. This sort of works, but does not work at all in IE, but right click save works. Needs looking at or maybe removing functionality.

3.	Save rifSubmission to text file (.JSON). This is currently done with a directive in JS and as such is a bit temperamental because of 
    various browser/security issues. We need a new middleware method to save the rifSubmission.txt as a .json file.

4.	Some of the references to parent and child scopes are messy and non-angular and may need looking at. But it does work. 

5.	Adapt front-end (investigation) to accept multiple covariates (database cannot this yet, but should in future). Change drop-down to 
    a check-box list.

6.	Adapt front-end (investigation) to accept multiple investigations (database cannot this yet, but should in future).

7.	Possible refactor the submission mapping tools (rifd-dsub-maptable) to fit in with the Leaflet stuff used in disease mapping and data 
    viewer as there is a lot of duplication. It works fine as it is though, just a maintenance issue.

8.	Main CSS needs removal of redundant code

9.	At some point, Leaflet version used will need to be updated to v1.2.x. Breaking changes to the RIF expected.

10.	New D3 output graphs as-and-when requested by users. It is likely that when risk analysis is done, new graphs and/or tables will be 
    needed.
	
11. A download link is required to download the actual ZIP file [this requires a Middleware method too!]

# Missing information not stored in database

1.	Retrieve information on a completed study. Used in the info button in disease mapping and data viewer. The database cannot return 
    all the required information. This requires changes to both the backend and middleware.

2.	I'm not sure the statistical method is being stored in the database correctly, that is it is always NONE.

# PH October TODO:

This is focussed on getting the RIF ready for testing by SAHSU and the CDC.

1. R tracing of faults:

* Dump adjacency matrix in R to CSV
* Develop a script to re-run R without front end (i.e. recreate the R faults)

2. Reporting study run to users:

* Fix rifc-util-tabctrl.js to handle studies completing correctly; currently reports all studies and does not report errors from either  
  the data extract or the R smoothing.

3. Postgres Export program

* Add rif40_dmp_pkg.csv_dump to SQL server port (and fix the Postgres one!). Issues:

  The function processes rows in batches of 100. On the last row of each batch a new line is not added (/n or whatever) 
  so we get 2 rows on one row every 100 rows in the csv.
 
  Probably here is the culprit (line 203)
  ```   
	   RETURN NEXT trim(trailing line_term_text from select_text); /* Remove last CRLF */
  ``` 
 
# TileMaker/TileViewer

TileMaker is ciurrently working with some minor faults but needs to:

* Run the generated scripts
* Support very large shapefiles (e.g. COA2011)
* Needs a manual!
* GUI's needs to be merged and brought up to same standard as the rest of the RIF. The TileViewer screen is in better shape 
  than the TileMaker screen. Probably the best solution is to use Angular.
* Support for database logons
* Needs to calculate geographic centroids using the database

## Minor issues

The following minor issues from PH's development notes will be explained properly, reviewed and then categorised:

* US geography and centroids fixes
* Add area name to results map table
* Area tests (area_check.sql) is failing for Halland - suspect area is too small, could be projection is wrong. 
* Use of the Geography datatype in SQL Server - needs to be converted to geometry
* NVarchar support for areaName
* Get fetch views to handle zoomlevel beyond max zoomlevel (returning the usual NULL geojson)
* Add tileid to tile topoJSON/GeoJSON; include in error messages; add version number 
  (yyyymmddhh24mi) for caching (i.e. there is no need to age them out if auto compaction is running)
* Fix blank name properties
* Add all properties from lookup table
* Missing name in level2 sahsuland (caused by mixed case field names)
* Add parent area_id, name
* Resize not working correctly
* Add all Shapefile DBF fields to lookup table;
* UUID support
* Add Winston logging to backend
* Separate DB logons using UUID; add username/password support
* Convert v4_0_create_sahsuland.sql to use tileMaker sahsuland, and remaining test scripts)
* Tilemaker drop scripts. Probably needed for v4_0_drop.sql and hence sahsuland_dev rebuild
* SAHSULAND was using Nevada north 1927, now using OSGB at present. The original plan
  was for standard test configurations:
  * SAHSULAND: relocated to Utah: reprojected to 1983 North American Projection (EPSG:4269)
	* Obsolete t_rif40_sahsu_geometry/t_rif40_sahsu_maptiles; use rif40_geolevels lookup_table/tile_table
  * DOGGERLAND: relocated to 54°20'0"N 5°42'59"E on the Dogger Bank. This is the site of wreck of SMS Blucher. 
    https://www.google.co.uk/maps/place/54%C2%B020'00.0%22N+5%C2%B042'59.0%22E/@54.3332107,0.9702213,5.92z/data=!4m5!3m4!1s0x0:0x0!8m2!3d54.3333333!4d5.7163889 
  * USA: USA to county level [this is OK]
  
  These will need to use a suitable projection within bounds and also be translated to the desired place. i.e. using proj4 in Node.
  
* Fix zoomlevel field miss-set from config file (defaults are wrong)
* Convert remaining use of geography:: datatype in SQL Server to geometry::. The geography:: datatype is used in the build
  to intersect tiles and will may have issues. Production SQL Server is using the geometry:: datatype. This will be parked if 
  it is not a problem.
* JSZip 3.0 upgrade required (forced to 2.6.0) for present
* Tilemaker etc:
  * Add old files in DBF file to lookup tables;  
  * Drive database script generator from XML config file (not internal data structures);
  * Missing comments on other columns from shapefile via extended attributes XML file;
  * Dump SQL to XML/JSON files (Postgres and SQL Server) so Kevin does not need to generate it;
  * Add trigger verification code from Postgres to tilemaker build tables (t_rif40_geolelvels, rif40_geographies);
  * Fix in Node:
    - Triangles (to keep QGIS happy)
    - Self-intersections, e.g. at or near point -76.329400888614401 39.31505881204005
    - Too few points in geometry component at or near point -91.774770828512843 46.946012696542709
  * Check Turf JS centroid code (figures are wrong);
  * Compare Turf/PostGIS/SQL Server area and centroid caculations;
* Tilemaker Get methods: 
  * ZIP results;
  * Run front end and batch from XML config file.
  * Add CSV files meta to XML config;
  
Note: no bounding box (bbox) in tiles.

## Parked TODO (todon't) list (as required):

* MS Sahsuland projection problem; must be fully contained within the projection or area calculations and intersections will fail. 
  This needs to be detected. Currently geography datatype caluclates area wrong even after the polygon has been reorientated (i.e. 
  follow the right hand rule). The script: area_check.sql fails on SQL Server at this point. PostGIS will complain:

	transform: couldn't project point (-77.0331 -12.1251 0):
		latitude or longitude exceeded limits (-14)
  
   PostGIS, SQL Server and PROJ.4 (i.e. the projection file)  does not  have these bounds. Each projection's bounds are unique, and are 
   traditionally published by the authority that designed the projection. One of the primary sources for this data is from 
   https://www.epsg-registry.org. This would require an additional table. 

   So it is not easy to check if the geometry not within projected bounds, although possible.
* Read DBF header so shapefile reader knows number of expected records; add to status update
* Timeout recovery (switches to batch mode).
* Favicon support: https://github.com/expressjs/serve-favicon
* Database connection; clean, check OK and ST_Union(); area support [and checks]; PK support. Turf probably removes requirement 
  for any DB port, subject to acceptable performance
* Handle when areaID == name; allow NULL name
* Detect area mismatch between shapefiles	
* Prevent submit whilst running shpConvert method
* Prevent tab change during map draw and aoccordion setup or JQuery UI and Leaflet do bad things unless tkey have focus
* Fix customFileUpload styling so it uses the correct JQuery UI class style; the .css() function won't work on form file upload buttons
* Add support for XML config file so shpConvert can do all processing without further input;
* Restrict geolevels to a minimum 3, or more if the total topojson_size < ~20-30M (possibly browser dependent). 

* Add areaKm2 (using bounding box) as jsonfile property. Needs turf.
* Calucation of quantization and the max zoomlevel using area. Enforcement in browser. 
* Hover support for area name, area_km2 and shapefile supplied data at highest resolution
* SQL server RHR force to support mixed LH and RH in multipolygons
  [c.%1.ReorientObject() is used as c.%1.STUnion(%1.STStartPoint()) does NOT work] where %1 is the geometry column 
  [Needs Turf support]
* Display of zoomlevel contextual information: total topojson size, suppressed or not. 
* Status in write JSON file Re-test COA2011: json memory and timeout issues are solved
* Add simplify to zoomlevel 11, spherical simplify limit (in Steraradians) [Probably no, only use quantization at max zoomlevel] .
* Duplicate file names in zip files. Flattening of directory structure causes duplicates which are not detected
* Add convertedTopojson array meta data to topojson config
* Add startup parameterisation (db, if, port etc) using cjson
* Test json file
* Change audit trail: Unions, linestring to polygon conversions, ST_invalid => ST_MakeValid geomtery validators; 
* Add tests:
	- Unsupported projection files (modify proj data slightly...)
	- Wrong shapefile (by bounds) in set
	- No shapefile with only 1 area if > 1 shapefile
	- Total area mismatch between shapefiles
* Add GID, shapefile fields to lookup tables;
* Add areaid as well as <geolevel_name> in lookup tables;
  
  
RIF TODO LIST
=============

* David Morley, September 2017
* Peter Hambly, October 2017

# Contents

- [Java](#java)
- [JavaScript](#javascript)
- [Database](#database)
  - [Missing information not stored in the database](#missing-information-not-stored-in-the-database)
  - [Postgres Port](#postgres-port)
- [PH October TODO](#ph-october-todo)
- [TileMaker and TileViewer](#tilemaker-and-tileviewer)

# Java

1.	Note that Kevin Garwood was the lead Java developer who left in March 2017. Since then there has not been a full-time Java developer 
    working on the RIF. The below are just things that I have noticed and not had the time and/or expertise in Java to fix.

2.	DataStorageLayer is split into ms and pg. All web services have either /ms or /pg in the URL to signify which database is being used.
    This needs to be refactored into a common super class for both databases and dispense of the two separate lumps of code for each 
	database type. The actual differences between ms and pg are not very big. The RIF works the way things are now, but there is a lot 
	of duplication of code and it will cause a huge maintenance problem in the future.

3.	The R script uses ODBC. Now that JRI is used this can be changed to JDBC to allow Linux version of RIF. The JRI code has now been 
    isolated into RIF_odbc.R proior to conversion.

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
     The solution is to restart tomcat. Server reload needs to stop R. This requires a ```@WebListener 
	 [Context Listener (javax.servlet.ServletContextListener)]```.
  
# JavaScript

1.	Code mostly works - may need some tidying in places

2.	Export map to png functionality. This is very difficult to implement as it is not really supported in Leaflet and in all browsers. 
    In reality, this functionality may have to be removed. The user can download the data to import into a GIS anyway. Another option 
	would be to recommend the use of making the map full screen then using the Print Scrn button to copy to clipboard. Same goes for the 
	export D3 to png code. This sort of works, but does not work at all in IE, but right click save works. Needs looking at or maybe 
	removing functionality.

	PH suggestion: this may be best done in R. Will probably need a shapefile with the results in it.
	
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

# Database

## Missing information not stored in the database

1.	Retrieve information on a completed study. Used in the info button in disease mapping and data viewer. The database cannot return 
    all the required information. This requires changes to both the backend and middleware.

2.	I'm not sure the statistical method is being stored in the database correctly, that is it is always NONE.

## Postgres Port

1. The Postgres port is slow. This iscause by the logging function *rif40_log()* is not compiled in Postgres and therefore slow. Needs to 
   either be made acceptablely fast or the debug messages commented out. This particularily effects triggers.
2. Data loading scripts needs to be made make independent - i.e. run from a single script like the SQL server ones, with one file/object. 
3. Patches needs to be merged.

# PH October TODO

This is focussed on getting the RIF ready for testing by SAHSU and the CDC.

1. R tracing of faults: [DONE]

   * Dump adjacency matrix in R to CSV
   * Develop a script to re-run R without front end (i.e. recreate the R faults)

2. Reporting study run to users:

   * Fix rifc-util-tabctrl.js to handle studies completing correctly; currently reports all studies and does not report errors from either
     the data extract or the R smoothing.

3. Postgres Export program; [DONE: used R extracts, rif40_dmp_pkg.csv_dump obsolete]

   * Add rif40_dmp_pkg.csv_dump to SQL server port (and fix the Postgres one!). Issues:

     The function processes rows in batches of 100. On the last row of each batch a new line is not added (/n or whatever) 
     so we get 2 rows on one row every 100 rows in the csv.
 
     Probably here is the culprit (line 203)
     ```   
	   RETURN NEXT trim(trailing line_term_text from select_text); /* Remove last CRLF */
     ``` 
    * As an alternative I may use the R CSV files since they already exist. The rownumber column needs to be removed!

4. Export download

# TileMaker and TileViewer

TileMaker is currently working with some minor faults but needs to:

1. Run the generated scripts. This requires the ability to logon and PSQL copy needs to be replaced to SQL COPY from STDIN/to STDOUT with STDIN/STOUT
   file handlers in Node.js.
2. Support very large shapefiles (e.g. COA2011)
3. Needs a manual!
4. GUI's needs to be merged and brought up to same standard as the rest of the RIF. The TileViewer screen is in better shape 
   than the TileMaker screen. Probably the best solution is to use Angular.
5. Support for database logons.
6. Needs to calculate geographic centroids using the database.


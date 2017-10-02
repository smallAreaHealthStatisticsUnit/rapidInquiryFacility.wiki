# What is the RIF?

The Rapid Inquiry Facility (RIF) is a freely available software application that supports two types of environmental health activities: 
disease mapping studies and risk analysis studies. It was designed to help epidemiologists and public health researchers to rapidly 
investigate potential environmental hazards, especially those related to industrial sites. The tool uses health, environmental, 
socio-economic, population and geographic data to calculate risks in relation to sources of exposure and to generate maps.

Disease mapping studies are used to visualise mortality or morbidity rates and risks across an area.  They are used to explore spatial 
patterns of health outcomes; identify potential issues regarding data quality by geographical area; and identify areas which need 
additional study.  

Risk analysis studies are used to provide an initial investigation into whether a suspected source of some particular exposure is having 
an impact on health in a local population.  The tool can generate standardised rates and relative risks for a set of health outcomes. 
The RIF allows for full flexibility in the selection of a range of ages; a time frame specifying an era for data set collections; and 
a geographic area.
 
The software application was originally developed in the late 1990s by SAHSU staff. The most widely used RIF distribution 
(version 3.x) an embedded plug-in for ArcGIS 9.x has been employed by many institution and public health practitioners around the world 
to both automatically  generate disease maps and asses disease risk in proximity to known source of pollution.

# Screen Shots
##Screenshot of the old RIF 3.x, an embedded plug-in for ArcGIS 9
![RIF 3.0 screenshot](http://www.sahsu.org/sites/impc_sahsu/files/rif%203%20screenshot.png)

## Screenshots of the new RIF 4.0: 

* Initial Screen

![RIF 4.0 Initial Screen](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/Screenshot%202015-06-01%2014.00.54.png)

This is the current view of the web facing test server (still behind two firewalls until it passes penetration testing). Currently the middleware is not running, hence the error.  

* Run Dialog
![RIF 4.0 Run Dialog](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/runDialog.png)

This shows a study about to be run. Unlike the old RIF the front end sends the study to the middleware which verifies it and them saves the study in the database. The study is then run by the RIF batch. The databaser extracts the health data and then hands the data over to R for processing before saving the process data in the database.   

* Investigation Parameters
![RIF 4.0 Investigation Parameters](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/invParameters.png)

This shows an investigation being setup.

* Disease Mapping Study Area Selection
![RIF 4.0 Disease Mapping Study Area Selection](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/studyArea.png)

This shows a disease mapping study area being selected.

* Map Synchronisation
![RIF 4.0 Map Synchronisation](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/syncMap.png)

This shows the user being asked to pick between the map or the table of areas.

* Statistics Dialog
<img src="https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/StatDialog.png" alt="RIF 4.0 Start Dialog" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;"/>

This box show the choosing of the statistical methods.

# Funders

The software application was originally developed in the late 1990s by SAHSU staff.  The RIF was further developed as part of the 
[EUROHEIS and EUROHEIS2] (http://www.euroheis.org/) projects, funded by the European Commission’s Directorate for General Health and 
Consumer Protection.  The aim of these projects was to improve health information and analysis in order to assess relationships between environmental pollution and disease. 

The RIF also received funding from the US Center for Disease Control (CDC) as part of the [US] [Environment and Health Public Tracking 
Program](http://www.cdc.gov/nceh/tracking).  As an example, the State of Utah Department of Health used the RIF to investigate the 
perceived excess of leukaemia in relation to oil refineries in Utah [3].  The CDC support enabled modifications to the RIF to increase its functionality, ease of use and versatility.

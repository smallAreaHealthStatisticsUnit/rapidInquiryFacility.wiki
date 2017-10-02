Welcome to the rapidInquiryFacility wiki!
=========================================

# Contents

- [1. What is the RIF?](#1-what-is-the-rif)
- [2. What does the RIF do?](#2-what-does-the-rif-do)
- [2.1 Screen Shots](#3-screen-shots)
- [2.1.1 Screenshot of the old RIF 3.x](#211-screenshot-of-the-old-rif-3x)
- [2.1.2 Screenshots of the new RIF 4.0](#212-screenshots-of-the-new-rif-40)
- [3. Authors](#3-authors)
- [4. Funders](#4-funders)
- [4.1 Funders](#4-funders)
- [4.2 Other Contributors](#4-other-contributors)
- [5 Licensing](#5-licensing)

# 1. What is the RIF?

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

# 2. What does the RIF do?

The RIF automatically generates contextual maps showing the area under study. A report is generated summarising the study details, and 
reporting the crude and adjusted rates and risks for each health outcome investigated. Graphs comparing the age, gender and 
socio-economic (or other covariate) structure of the study, and comparison populations, are provided to aid interpretation.

As well calculating the rates and relative risks (and associated 95% confidence intervals) for each exposure group or distance band, 
the RIF also runs Chi-square tests for homogeneity and linear trends to test the global association between distance/exposure covariate 
and disease risk. In disease mapping analyses, maps showing crude, adjusted and smoothed risks by area are also displayed. 
Demonstrations of the current RIF are available. These are large Windows Media Video (.wmv) files, and must first be unzipped 
(use WinZip on Windows), and then they can be viewed using Windows Media Player.

[Old V3 RIF Disease mapping example video](http://www.sahsu.org/Disease%20Mapping%20Demo.zip)

## 2.1. Screen Shots

### 2.1.1 Screenshot of the old RIF 3.x

The old RIF was an embedded plug-in for ArcGIS 9 and used Oracle or access as a database backend. It was written in VBA 

![RIF 3.0 screenshot](http://www.sahsu.org/sites/impc_sahsu/files/rif%203%20screenshot.png)

### 2.1.2 Screenshots of the new RIF 4.0 

The Rapid Inquiry Facility (RIF) is a freely available software application that supports two types of environmental health activities: 
disease mapping studies and risk analysis studies.

It was designed to help epidemiologists and public health researchers to rapidly investigate potential environmental hazards, especially 
those related to industrial sites. The tool uses health, environmental, socio-economic, population and geographic data to calculate risks 
in relation to sources of exposure and to generate maps.

The RIF 4.0 is an open source, freely accessible web platform which can be used off and on-line. It uses a three layers framework in which 
all data can be stored locally or remotely on a spatially enabled database, PostGIS. This is  directly linked to a Java middleware whose  
role is to check, validate and secure all communications between the graphical user interface, a JavaScript/HTML5 platform, and the database. 
  
The RIF 4.0 integrates advanced methods in statistics, exposure assessment and data visualization. It is integrated with R and offers  
linkage to external software for the assessment  of air pollution exposure and noise. Each block has been developed independently using 
a mixture of technologies which are connected together using an abstract interface (Middle layer).

![RIF 4.0 login screen](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/RIF_login.png)

This is the current view of the web facing test server (still behind two firewalls until it passes penetration testing). Currently the 
middleware is not running, hence the error.  

![RIF 4.0 study submission](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/RIF_submission.png)
![RIF 4.0 study area selection](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/RIF_studyarea.png)
![RIF 4.0 investigation setup](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/RIF_investigation.png)
![RIF 4.0 data viewer](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/RIF_viewer.png)
![RIF 4.0 mapping](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/RIF_mapping.png)

* Initial Screen

![RIF 4.0 Initial Screen](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/Screenshot%202015-06-01%2014.00.54.png)

* Run Study Dialog

This shows a study about to be run. Unlike the old RIF the front end sends the study to the middleware which verifies it and then 
saves the study in the database. The study is then run by the RIF batch. The databaser extracts the health data and then hands the 
data over to R for processing before saving the process data in the database.   

![RIF 4.0 Run Study Dialog](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/runDialog.png)


* Investigation Parameters

This shows an investigation being setup.

![RIF 4.0 Investigation Parameters](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/invParameters.png)


* Disease Mapping Study Area Selection

This shows a disease mapping study area being selected.

![RIF 4.0 Disease Mapping Study Area Selection](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/studyArea.png)


* Map Synchronisation
This shows the user being asked to pick between the map or the table of areas.

![RIF 4.0 Map Synchronisation](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/syncMap.png)


* Statistics Dialog

This box shows the choosing of the statistical methods.

![RIF 4.0 Statistics Dialog]
(https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility/blob/master/Progress%20Reports/Screenshots/StatDialog.png)

# 3. Authors

The RIF was developed by the ![The Small Area Health Statistics Unit](http://www.sahsu.org/) at 
![Imperial College London](http://www.imperial.ac.uk/)

# 4. Funders

The software application was originally developed in the late 1990s by SAHSU staff.  The RIF was further developed as part of the 
[EUROHEIS and EUROHEIS2] (http://www.euroheis.org/) projects, funded by the European Commission’s Directorate for General Health and 
Consumer Protection.  The aim of these projects was to improve health information and analysis in order to assess relationships between 
environmental pollution and disease. 

The RIF also received funding from:

* The US Center for Disease Control (CDC) as part of the [US] [Environment and Health Public Tracking 
  Program](http://www.cdc.gov/nceh/tracking).  As an example, the State of Utah Department of Health used the RIF to investigate the 
  perceived excess of leukaemia in relation to oil refineries in Utah [3].  The CDC support enabled modifications to the RIF to increase 
  its functionality, ease of use and versatility.
* ![The National Institute for Health Research Health Protection Research Unit](http://www.nihr.ac.uk/)

## 4.1 Collaborators

* ![The US Centers for Disease Control and Prevention (CDC)](http://www.cdc.gov/)
* ![The National Institute for Health Research Health Protection Research Unit](http://www.nihr.ac.uk/)

## 4.2 Other Contributors

* ![The European Commission has supported previous RIF versions](http://ec.europa.eu/)
* ![Public Health England (PHE)](https://www.gov.uk/government/organisations/public-health-england)

## 5. Licensing

The RIF is licensed GNU LESSER GENERAL PUBLIC LICENSE and is freely available from 
[RIF GitHub](https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility)


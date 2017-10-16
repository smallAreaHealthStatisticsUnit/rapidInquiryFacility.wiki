Creating a new restful web service
----------------------------------


# Contents

- [1. Define the web service](#1-define-the-web-service)
  - [1.1 GetExtractStatus Definition](#11-getextractstatus-definition)
  - [1.2 GetExtractStatus Parameters](#12-getextractstatus-parameters)
  - [1.3 GetExtractStatus Return Data](#13-getextractstatus-return-data)
  
# 1. Define the web service

The object of this document is to detail how to add a restful web service to the RIF.

This is work in progress and is not complete.

## 1.1 GetExtractStatus Definition

Get textual extract status of a study.                          
  
This fucntion determines whether a study can be extracted from the database and the results returned to the user in a ZIP file 

Returns the following textual strings:

* STUDY_INCOMPLETE_NOT_ZIPPABLE: returned for the following rif40_studies.study_state codes/meanings:
  * C: created, not verified;
  * V: verified, but no other work done; [NOT USED BY MIDDLEWARE]
  * E: extracted imported or created, but no results or maps created;
  * R: initial results population, create map table; [NOT USED BY MIDDLEWARE] design]
  * W: R warning. [NOT USED BY MIDDLEWARE]

* STUDY_FAILED_NOT_ZIPPABLE: returned for the following rif40_studies.study_state codes/meanings:
  * G: Extract failure, extract, results or maps not created;
  * F: R failure, R has caught one or more exceptions [depends on the exception handler]

* STUDY_EXTRACTABLE_NEEDS_ZIPPING: returned for the following rif40_studies.study_state code/meaning of: S: R success; 
  when the ZIP extrsct file has not yet been created

* STUDY_EXTRABLE_ZIPPID: returned for the following rif40_studies.study_statu code/meaning of: S: R success; 
  when the ZIP extrsct file has been created

* STUDY_NOT_FOUND: returned where the studyID was not found in rif40_studies
	
## 1.1 GetExtractStatus Parameters

* userID: Database username of logged on user.
* studyID: Integer study identifier (database study_id field).
	
## 1.3 GetExtractStatus Return Data

GetExtractStatus returns textual extract status, e.g. ```STUDY_EXTRABLE_ZIPPID``` or a JSON error:
```
[{"errorMessages":["Record \"Study\" with value \"535\" not found in the database."]}]
```
	 
## Add to PG/MSSQLRIFStudySubmissionWebServiceResource class:

rapidInquiryFacility\rifServices\src\main\java\rifServices\restfulWebServices\ms\MSSQLRIFStudySubmissionWebServiceResource.java
rapidInquiryFacility\rifServices\src\main\java\rifServices\restfulWebServices\pg\PGSQLRIFStudySubmissionWebServiceResource.java

This extends the PG/MSSQLAbstractRIFWebServiceResource class

```
	@GET
	@Produces({"application/json"})	
	@Path("/getExtractStatus")
	public Response getExtractStatus(
		@Context HttpServletRequest servletRequest,
		@QueryParam("userID") String userID,
		@QueryParam("studyID") String studyID) {
	
		return super.getExtractStatus(
			servletRequest, 
			userID, 
			studyID);
	}
```
The function super.getExtractStatus() is PG/MSSQLAbstractRIFWebServiceResource.getExtractStatus()

## Add to PG/MSSQLAbstractRIFWebServiceResource.

rapidInquiryFacility\rifServices\src\main\java\rifServices\restfulWebServices\ms\MSSQLAbstractRIFWebServiceResource.java
rapidInquiryFacility\rifServices\src\main\java\rifServices\restfulWebServices\pg\PGSQLAbstractRIFWebServiceResource.java

```
	protected Response getExtractStatus(
			final HttpServletRequest servletRequest,
			final String userID,
			final String studyID) { 
		
			
		String result = null;

		try {
			User user = createUser(servletRequest, userID);

			RIFStudySubmissionAPI studySubmissionService
			= getRIFStudySubmissionService();

			result=studySubmissionService.getExtractStatus(
					user, 
					studyID);
		}
		catch(RIFServiceException rifServiceException) {
			rifLogger.error(this.getClass(), 
				"MSSQLAbstractRIFWebServiceResource.getExtractStatus error", rifServiceException);
			result 
			= serialiseException(
					servletRequest,
					rifServiceException);			
		}

		return webServiceResponseGenerator.generateWebServiceResponse(
				servletRequest,
				result);		
	}
```

## Add to RIFStudySubmissionAPI

rapidInquiryFacility\rifServices\src\main\java\rifServices\businessConceptLayer\RIFStudySubmissionAPI.java

```
	public String getExtractStatus(
		final User user,
		final String studyID)
		throws RIFServiceException;
```

## Add to PG/MSSQLAbstractRIFStudySubmissionService

rapidInquiryFacility\rifServices\src\main\java\rifServices\dataStorageLayer\pg\PGSQLAbstractRIFStudySubmissionService.java
rapidInquiryFacility\rifServices\src\main\java\rifServices\dataStorageLayer\pg\MSSQLAbstractRIFStudySubmissionService.java

```
	/**
	 * Get textual extract status of a study.                          
	 * <p>   
	 * This fucntion determines whether a study can be extracted from the database and the results returned to the user in a ZIP file 
	 * </p>
	 * <p>
	 * Returns the following textual strings:
	 * <il>
	 *   <li>STUDY_INCOMPLETE_NOT_ZIPPABLE: returned for the following rif40_studies.study_state codes/meanings:
	 *     <ul>
	 *	     <li>C: created, not verified;</li>
	 *	     <li>V: verified, but no other work done; [NOT USED BY MIDDLEWARE]</li>
	 *	     <li>E: extracted imported or created, but no results or maps created;</li> 
	 *	     <li>R: initial results population, create map table; [NOT USED BY MIDDLEWARE] design]</li>
	 *	     <li>W: R warning. [NOT USED BY MIDDLEWARE]</li>
	 *     <ul>
	 *   </li>
	 *   <li>STUDY_FAILED_NOT_ZIPPABLE: returned for the following rif40_studies.study_state codes/meanings:
	 *	     <li>G: Extract failure, extract, results or maps not created;</li> 
	 *	     <li>F: R failure, R has caught one or more exceptions [depends on the exception handler]</li> 
	 *   </li>
	 *   <li>STUDY_EXTRACTABLE_NEEDS_ZIPPING: returned for the following rif40_studies.study_state code/meaning of: S: R success; 
	 *       when the ZIP extrsct file has not yet been created
	 *   </il>
	 *   <li>STUDY_EXTRABLE_ZIPPID: returned for the following rif40_studies.study_statu  code/meaning of: S: R success; 
	 *       when the ZIP extrsct file has been created
	 *   </il>
	 *   <il>STUDY_NOT_FOUND: returned where the studyID was not found in rif40_studies
	 *   </il>
	 * </il>
	 * </p>
	 * <p>
	 * Calls MSSQLStudyExtractManager.getExtractStatus()
	 * </p>
	 *
	 * @param  _user 		Database username of logged on user.
	 * @param  studyID 		Integer study identifier (database study_id field).
	 *
	 * @return 				Textual extract status 
	 *						NULL on exception or permission denied by sqlConnectionManager
	 */
	public String getExtractStatus(
			final User _user,
			final String studyID) 
					throws RIFServiceException {
						
						
		String result = null;
		RIFLogger rifLogger = RIFLogger.getLogger();
		
		//Defensively copy parameters and guard against blocked users
		User user = User.createCopy(_user);
		PGSQLConnectionManager sqlConnectionManager
		= rifServiceResources.getSqlConnectionManager();			
		
		if (sqlConnectionManager.isUserBlocked(user) == true) {
			return null;
		}

		Connection connection = null;
		try {

			//Part II: Check for empty parameter values
			FieldValidationUtility fieldValidationUtility
			= new FieldValidationUtility();
			fieldValidationUtility.checkNullMethodParameter(
					"getExtractStatus",
					"user",
					user);
			fieldValidationUtility.checkNullMethodParameter(
					"getExtractStatus",
					"studyID",
					studyID);	

			//Check for security violations
			validateUser(user);
			fieldValidationUtility.checkMaliciousMethodParameter(
					"getExtractStatus", 
					"studyID", 
					studyID);

			//Audit attempt to do operation
			String auditTrailMessage
			= RIFServiceMessages.getMessage("logging.getExtractStatus",
					user.getUserID(),
					user.getIPAddress(),
					studyID);
			rifLogger.info(
					getClass(),
					auditTrailMessage);

			//Assign pooled connection
			connection
			= sqlConnectionManager.assignPooledWriteConnection(user);

			PGSQLRIFSubmissionManager sqlRIFSubmissionManager
			= rifServiceResources.getRIFSubmissionManager();
			RIFStudySubmission rifStudySubmission
			= sqlRIFSubmissionManager.getRIFStudySubmission(
					connection, 
					user, 
					studyID);

			PGSQLStudyExtractManager studyExtractManager
			= rifServiceResources.getSQLStudyExtractManager();
			result=studyExtractManager.getExtractStatus(
					connection, 
					user, 
					rifStudySubmission,
					studyID);

		}
		catch(RIFServiceException rifServiceException) {
			//Audit failure of operation
			logException(
					user,
					"getExtractStatus",
					rifServiceException);	
		}
		finally {
			rifLogger.info(getClass(), "get ZIP file extract status: " + result);
			//Reclaim pooled connection
			sqlConnectionManager.reclaimPooledWriteConnection(
					user, 
					connection);			
		}	
		
		return result;
	}	
```

## Add to PG/MSSQLStudyExtractManager

* rapidInquiryFacility\rifServices\src\main\java\rifServices\dataStorageLayer\ms\MSSQLStudyExtractManager.java
* rapidInquiryFacility\rifServices\src\main\java\rifServices\dataStorageLayer\pg\PGSQLStudyExtractManager.java

```
	/**
	 * Get textual extract status of a study.                          
	 * <p>   
	 * This fucntion determines whether a study can be extracted from the database and the results returned to the user in a ZIP file 
	 * </p>
	 * <p>
	 * Returns the following textual strings:
	 * <il>
	 *   <li>STUDY_INCOMPLETE_NOT_ZIPPABLE: returned for the following rif40_studies.study_state codes/meanings:
	 *     <ul>
	 *	     <li>C: created, not verified;</li>
	 *	     <li>V: verified, but no other work done; [NOT USED BY MIDDLEWARE]</li>
	 *	     <li>E: extracted imported or created, but no results or maps created;</li> 
	 *	     <li>R: initial results population, create map table; [NOT USED BY MIDDLEWARE] design]</li>
	 *	     <li>W: R warning. [NOT USED BY MIDDLEWARE]</li>
	 *     <ul>
	 *   </li>
	 *   <li>STUDY_FAILED_NOT_ZIPPABLE: returned for the following rif40_studies.study_state codes/meanings:
	 *	     <li>G: Extract failure, extract, results or maps not created;</li> 
	 *	     <li>F: R failure, R has caught one or more exceptions [depends on the exception handler]</li> 
	 *   </li>
	 *   <li>STUDY_EXTRACTABLE_NEEDS_ZIPPING: returned for the following rif40_studies.study_state code/meaning of: S: R success; 
	 *       when the ZIP extrsct file has not yet been created
	 *   </il>
	 *   <li>STUDY_EXTRABLE_ZIPPID: returned for the following rif40_studies.study_statu  code/meaning of: S: R success; 
	 *       when the ZIP extrsct file has been created
	 *   </il>
	 * </il>
	 * </p>
	 *
	 * @param  connection	Database specfic Connection object assigned from pool
	 * @param  user 		Database username of logged on user.
	 * @param  rifStudySubmission 		RIFStudySubmission object.
	 * @param  studyID 		Study_id (as text!).
	 *
	 * @return 				Textual extract status 
	 * 
	 * @exception  			RIFServiceException		Catches all exceptions, logs, and re-throws as RIFServiceException
	 */
	 public String getExtractStatus(
			final Connection connection,
			final User user,
			final RIFStudySubmission rifStudySubmission,
			final String studyID
			)
					throws RIFServiceException {
		String result=null;
		File submissionZipFile = null;
		
		try {
			//Establish the phrase that will be used to help name the main zip
			//file and data files within its directories
			
			String studyStatus=getRif40StudyState(connection, studyID);
			
			if (studyStatus == null) { // Study ID does not exist
				result="STUDY_NOT_FOUND";
			}
			if (result != null && studyStatus != null) { 
				switch (studyStatus.charAt(0)) {
					case 'C':
					case 'V':
					case 'E':
					case 'R':
					case 'W':
						result="STUDY_INCOMPLETE_NOT_ZIPPABLE";
						break;
					case 'G':
					case 'F':
						result="STUDY_FAILED_NOT_ZIPPABLE";
						break;
					case 'S':	/* R success */
						break;
					default:
						throw new Exception("Invalid rif40_studies.study_state: " + studyStatus);
				}
			}
			
			if (result == null) {
				String baseStudyName 
				= createBaseStudyFileName(rifStudySubmission, studyID);
				
				submissionZipFile = createSubmissionZipFile(
						user,
						baseStudyName);
				if (submissionZipFile.isFile()) { // ZIP file exists - no need to recreate
					result="STUDY_EXTRABLE_ZIPPID";
				}
				else { // No zip file 
					result="STUDY_EXTRACTABLE_NEEDS_ZIPPING";
				}
			}
		}
		catch(Exception exception) {
			rifLogger.error(this.getClass(), "MSSQLStudyExtractManager ERROR", exception);
				
			String errorMessage
				= RIFServiceMessages.getMessage(
					"sqlStudyStateManager.error.unableToGetExtractStatus",
					user.getUserID(),
					submissionZipFile.getAbsolutePath());
			RIFServiceException rifServiceExeption
				= new RIFServiceException(
					RIFServiceError.ZIPFILE_GET_STATUS_FAILED, 
					errorMessage);
			throw rifServiceExeption;
		}
		finally {
			return result;
		}
	}

	public String getRif40StudyState(
			final Connection connection,
			final String studyID)
					throws Exception {
						
		//get study_state
		SQLGeneralQueryFormatter studyStatusQueryFormatter = new SQLGeneralQueryFormatter();	
		studyStatusQueryFormatter.addQueryLine(0, "SELECT a.study_state");
		studyStatusQueryFormatter.addQueryLine(0, "FROM rif40.rif40_studies a");
		studyStatusQueryFormatter.addQueryLine(0, "WHERE a.study_id = ?");
					
		ResultSet studyStatusResultSet = null;
		String studyStatus = null;
		
		try {
			logSQLQuery("getRif40StudyState", studyStatusQueryFormatter, studyID);
			PreparedStatement studyStatusStatement = createPreparedStatement(connection, studyStatusQueryFormatter);
			studyStatusStatement.setInt(1, Integer.parseInt(studyID));	
			studyStatusResultSet = studyStatusStatement.executeQuery();
			studyStatusResultSet.next();
			studyStatus = studyStatusResultSet.getString(1);
		}
		catch (Exception exception) {
			rifLogger.error(this.getClass(), "Error in SQL Statement: >>> " + lineSeparator + studyStatusQueryFormatter.generateQuery(),
				exception);
			throw exception;
		}
		finally {
			return studyStatus;
		}
	}		
```

## Add audit trail message

To: rapidInquiryFacility\rifServices\src\main\resources\RIFServiceMessages.properties

```
logging.getExtractStatus=User:\"{0}\" IP:\"{1}\" Cheking status of extract for study {2}.


sqlStudyStateManager.error.unableToGetExtractStatus=Unable to get extract zipfile ststus for user \"{0}\", zipfile \"{1}\".
```

## To error code to RIFServiceError enum

To: rapidInquiryFacility\rifServices\src\main\java\rifServices\system\RIFServiceError.java
```
	ZIPFILE_GET_STATUS_FAILED,/* Unable to get Zipfile status*/
```

## To add debug to AbstractSQLManager properties file

To: rapidInquiryFacility\rifServices\src\main\resources\AbstractSQLManager.properties

```
getRif40StudyState=true
```

* Example stack for documnet restful services
```
java.lang.NullPointerException
	rifGenericLibrary.dataStorageLayer.pg.PGSQLQueryUtility.createPreparedStatement(PGSQLQueryUtility.java:328)
	rifServices.dataStorageLayer.ms.MSSQLAbstractSQLManager.createPreparedStatement(MSSQLAbstractSQLManager.java:163)
	rifServices.dataStorageLayer.ms.MSSQLStudyStateManager.checkNonExistentStudyID(MSSQLStudyStateManager.java:761)
	rifServices.dataStorageLayer.ms.MSSQLRIFSubmissionManager.getDiseaseMappingStudy(MSSQLRIFSubmissionManager.java:280)
	rifServices.dataStorageLayer.ms.MSSQLRIFSubmissionManager.getRIFStudySubmission(MSSQLRIFSubmissionManager.java:258)
	rifServices.dataStorageLayer.ms.MSSQLAbstractRIFStudySubmissionService.getStudyExtractFIleName(MSSQLAbstractRIFStudySubmissionService.java:1194)
	rifServices.restfulWebServices.ms.MSSQLAbstractRIFWebServiceResource.getZipFile(MSSQLAbstractRIFWebServiceResource.java:975)
	rifServices.restfulWebServices.ms.MSSQLRIFStudySubmissionWebServiceResource.getZipFile(MSSQLRIFStudySubmissionWebServiceResource.java:1233)
```

  
Peter Hambly
16th October 2017
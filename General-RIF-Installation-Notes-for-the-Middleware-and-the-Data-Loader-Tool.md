by Kevin Garwood

This page covers some installation notes for setting up parts of the RIF that are not already covered by the database installation notes.

# Building and Installing the Main RIF Web Application






















# Building and Installing the Data Loader Tool

**Step 1**: Ensure the scratch database for the Data Loader Tool has been created.
Make sure you have installed PostgreSQL correctly and that you are able to make a new blank database.  Currently,
that is called 'tmp_sahsu_db'.  This is going to be the temporary database that the Data Loader Tool uses for
scratch space as it transforms data files that it imports.  We need to do more to set this up but we need a code 
file in the repository to do it.

**Step 2**: Ensure you have checked out the repository
Go to the main code repository page and choose how you want to acquire the RIF code base.  You can either use the
Github Desktop tool to clone it, or you can download it all as a zip file.
https://github.com/smallAreaHealthStatisticsUnit/rapidInquiryFacility

Now go and run the script that is located at: rapidInquiryFacility/rifDataLoaderTool/PGCreateRIFDataLoaderToolDatabase.sql
You can either try to run the script from a command line, or you can use pgAdminIII, open a query window for the
'tmp_sahsu_db' database and copy-and-paste all the text.  Then execute the query.

However you do it, the result is that a few critical tables and a bunch of functions will be created.  The Data Loader
Tool assumes that these exist.  Take note of the host and port that you would access the database.  Typically, it 
would be host=localhost and port=5232 for PostgreSQL. In SQL Server, port would typically be 1433.  You'll need these
pieces of information for the next step.

**Step 3**: Set database connection parameters for your database.
Edit the properties file located at:
rapidInquiryFacility\rifDataLoaderTool\src\main\resources\RIFDataLoaderToolStartupProperties.properties file.

First, ensure the property databaseType is set to the correct value.  By default it is 'pg', which tells the Data
Loader Tool to use the properties prefixed with 'pg.' that are designed for Postgres.  If you're using PostgreSQL
you don't have to change this parameter.  Second, set port and host properties (eg: pg.host=localhost, pg.port=5432). 
The Data Loader Tool will now know enough to determine how to connect with the tmp_sahsu_db that you have set up
already.  This property file will automatically be included in the build we do to create an executable jar file,
but to do that, we'll need Maven.

**Step 4**: Ensure you have installed Maven
We've set up the database, and now we want to create an executable image for the application that uses the database.
For that, we'll rely on maven to produce a single executable jar file that you should be able to double click on to
start the Data Loader Tool Application.

Download Maven 3.3.9 and ensure that you have added the path to the mvn executable to your path variable.  For example, you might add something like C:\apache-maven-3.3.9\bin.  Ensure that you can type 'mvn' from the command line, no matter
what directory you're in.

**Step 5**: Use Maven to build an Executable Jar File
Open a command-line window and navigate to the rifDataLoaderTool directory in the Github repository.  It might look like:
C:\Users\kgarwood\Desktop\GitHub\rapidInquiryFacility\rifDataLoaderTool.  You should see a pom.xml file there that will
contain all the details Maven needs to produce the jar file. 

Type: "mvn compile assembly:single" and press Enter.  The script will probably take awhile to run as it gathers all
the dependencies it needs to work.  When the script has successfully completed, you should be able to see a new
JAR file called rifDataLoaderTool.jar.  It will be located in the target directory Maven uses to generate its build
products.  For example, it could be something like "C:\Users\kgarwood\Desktop\GitHub\rapidInquiryFacility\rifDataLoaderTool\target\rifDataLoaderTool.jar"

We're almost ready to go but we have to ensure we have the following file installed:
C:\rif_scripts\db\RIFDatabaseProperties.txt.  You can see this referenced in these two classes:
1. dataLoaderTool.dataStorageLayer.pg.PGSQLConnectionManager
2. dataLoaderTool.dataStorageLayer.ms.MSSQLConnectionManager

This is a hard-coded dependency that should be changed soon.  The file name should be migrated to be another
property in the RIFDatabaseProperties.txt file.  It is just a properties file that will contain entries like
userID=postgres
password=[whatever the password is for your postgres role is]

This file is where the Data Loader Tool finds out the password for the user that will execute the queries that the tool generates.

Now you should be able to double click on the executable jar file and see the application come up.


















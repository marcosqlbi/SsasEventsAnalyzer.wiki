SSAS Events Analyzer is a simple reporting system to monitor processing and query events of an instance of Analysis Services.

It is based on Extended Events available in Analysis Services 2012 or later version.
The XMLA scripts provide start and stop statements to collect events for monitoring queries and processing.
The SQL scripts helps in automating collection and extraction of data from *.xel files

# Collect Extended Events
There are two XMLA scripts.
One is for capturing queries executed on the server, the other for capturing processing information.
When you run these XMLA scripts, you start collecting data in two different files (you might want to change the directories where the files are saved).
The file name you specify is automatically extended with a numeric suffix that makes the file unique in case of rollover.

**TraceQuery.xmla**: start queries collection by only intercepting the QueryEnd event.
**TraceProcess.xmla**: start processing events collection by only intercepting the CommandEnd and ProgressReportEnd event.
For the both scripts above, you might have to adapt the filename parameter, using an existing directory for the filename.

If you want to stop the collection, you can use the following scripts.
**TraceQueryStop.xmla**: stop queries collection
**TraceProcessStop.xmla**: stop processing events collection

## Automatic collection
One open problem is how to automate the collection of extended events when the service starts. It is necessary to investigate in more reliable techniques that would guarantee the start of the collection when the service starts, just as the Flight Recorder works in Analysis Services. There is an AutoRestart property in the DISCOVER_TRACES DMV in Analysis Services, but it is unknown whether it works or not (and how to set it) .
By now, there is a T-SQL script polling the DISCOVER_TRACES DMV in Analysis Services and starting a SQL Server Job Agent that executes the XMLA script if the corresponding trace is not active.
In order to use the following script in a SQL Server Agent job, you have to create the following jobs in SQL Server Agent first, which are all jobs with a single step of type SQL Server Analysis Services Command, including the corresponding XMLA syntax:
* Start Trace Process: TraceProcess.xmla
* Start Trace Query: TraceQuery.xmla
* Stop Trace Process: TraceProcessStop.xmla
* Stop Trace Query: TraceQueryStop.xmla

The PollAndStartTraceJobs.sql script can be included in a SQL Server Agent job that you can schedule at a regular frequency.

## Archive Extended Events files
At the moment, there is no automatic archive of the *xel files by storing data in a SQL Server database. In principle, you should be able to move the files to another directory and import the data in a SQL Server database. The file in use cannot be moved, so you have to figure out a strategy to close the file in use and open a new one. Since you cannot enforce a rollover, at the moment you have to stop the session and restart a new one. You might lose events between stop and start, so you should do that in a nightly maintenance batch.
This is an area where improvement is required.

# Analyze Events
The Extended Events files (*.xel) have to be translated in a regular table using a number of transformations, which requires SQL Server as a database for accessing the fn_xe_file_target_read_file stored procedure. 

## Analyze Expensive Queries
The only events that are interesting for analyzing queries are MDX and DAX queries collected by the QueryEnd event. SQL queries are ignored, because you would see requests made to the DMVs of Analysis Services, which are usually not interesting in user workload analysis. The script **XEvents-Query.sql** returns a table with the events that are interesting. The column Query Checksum could be used if you want to insert the content of the view in a Tabular model, and you want to save memory avoiding to store the column Query, containing the complete text of each statement sent to the server. Once you find a bottleneck, you could identify the query by looking at the Checksum in the view.


## Analyze Processing Time
The events that are interesting for processing are Command End and Progress Report End. If you analyze the result using the SQL query directly, you might want to filter particular subclasses, such as ReadData (17) and Process (1). The script **XEvents-Process.sql** contains the code for that.

# Data Models for Analysis
There is a Power Pivot data model for the analysis, SsasEventsAnalyzer.xlsx. It contains a description of the events to make it easier to filter data. In the current version, there is only one table containing all the events (see script Extract Event Descriptions.sql). Future versions of this model might contains specific measures and/or tables for particular analysis. Also two tables for date and time analysis could be welcome.
In order to refresh the data model, you have to access to a SQL Server instance that have access to the directory containing the *.xel files.
Possible evolutions are:
* Implementing a DirectQuery model using a columnstore index, converting the *.xel files to SQL Server tables in an incremental way
* Removing the Query column to save memory (storing data to SQL Server tables in order to retrieve a query text based on the Query Checksum value)

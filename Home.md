Welcome to the com.castsoftware.uc.jackcess wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a set of blackbox files defining additional `target methods` for SQL injection methods.

<a name="situation"></a>
# In what situation should you install this extension?    
* When your JEE application interacts with MS Access, and you want to enable User input check Data flow analyzer with accurate results regarding SQL injection QRs.    

How can one notice such a configuration is required ?     
* When the architecture review revealed that the application interacts with MS Access thanks to Jackcess library.    
* When some of these client methods are listed in the SecurityAnalyzer.log after the message :    
**`2022-01-10 04:07:00,181 [1] INFO  Method without neither implementation nor definition for the current flaw search:`**      
...    
			 [jackcess-1.2.6]com.healthmarketscience.jackcess.Column.getLengthInUnits()
			 [jackcess-1.2.6]com.healthmarketscience.jackcess.Column.getName()
			 [jackcess-1.2.6]com.healthmarketscience.jackcess.Column.getType()
			 [jackcess-1.2.6]com.healthmarketscience.jackcess.Cursor.createCursor(ref [jackcess-1.2.6]com.healthmarketscience.jackcess.Table)
			 [jackcess-1.2.6]com.healthmarketscience.jackcess.Cursor.getCurrentRow(ref [classpath]java.util.Collection)
			 [jackcess-1.2.6]com.healthmarketscience.jackcess.Cursor.getNextRow()
			 [jackcess-1.2.6]com.healthmarketscience.jackcess.Cursor.isAfterLast()
...

This means these methods are called by your application.    
Indeed some of them need a semantic definition:    
* `Database.write` for methods reading or writing to the MS Access database          

**List of supported libraries and classes** (partial support) for the last release :    

| Library name             | class package name                        | promoted in AIP since V. |
| -------------------------|:----------------------------------------- |:------------------------ |
| Jackcess                 | com.healthmarketscience.jackcess.Cursor   | not yet                  |
| Jackcess                 | com.healthmarketscience.jackcess.Table    | not yet                  |


**Upside** (not yet implemented)

| Library name             | class package name                        | status                  |
| -------------------------|:----------------------------------------- |:----------------------- |
 

and more to come as soon as reported by observation in the field and systematic researches


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/#/extension?id=com.castsoftware.labs.dataflow.sme.kit&version=latest)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the 1 custom blackbox named **`sqli.sani.JEE.Datastax_1.0.0`** (version will vary) has been loaded correctly as follow:              

2022-02-19 03:48:47,960 [1] INFO  Load custom blackbox files
2022-02-19 03:48:47,960 [1] INFO  Load blackbox files in active extension folders
2022-02-19 03:48:47,990 [1] INFO  Adding blackbox C:/CARL/carl_windows_2.0.0.20220103/extensions/com.castsoftware.cassandra.labs.blackboxing.1.0.0\configuration\blackboxes\sendcredentials.JEE.Datastax.blackbox.xml
2022-02-19 03:48:47,995 [1] INFO  Validating sendCredentials.JEE.Datastax_1.0.0
2022-02-19 03:48:48,010 [1] INFO  Adding blackbox C:/CARL/carl_windows_2.0.0.20220103/extensions/com.castsoftware.cassandra.labs.blackboxing.1.0.0\configuration\blackboxes\sqli.JEE.Datastax.blackbox.xml
2022-02-19 03:48:48,015 [1] INFO  Validating sqli.JEE.Datastax_1.0.0
2022-02-19 03:48:48,017 [1] INFO  Adding blackbox C:/CARL/carl_windows_2.0.0.20220103/extensions/com.castsoftware.cassandra.labs.blackboxing.1.0.0\configuration\blackboxes\sqli.NET.CassandraCSharpDriver.blackbox.xml
2022-02-19 03:48:48,023 [1] INFO  Validating sqli.NET.CassandraCSharpDriver_1.0.0    
...    


<a name="expect"></a>
# What results can you expect?

Dataflow analysis will be enabled correctly for JEE and .Net applications using Jackcess clients to interact with MS Access.   
As a consequence, you may get flaws found in the SecurityAnalyzer log for `Avoid SQL injection`,  `Avoid second order SQL injection` & `Avoid SQL injection through API requests`, and violations displayed in the Dashboard, as follow:     

TOBE :  add a screen-shot of Dashboard   


<a name="rules"></a>
## List of quality rules

none defined, but the set of SQL injection rules will be further **enabled** thanks to this extension:   
7742 - Avoid SQL injection  
8420 - Avoid second order SQL injection  
8490 - Avoid SQL injection through API requests   


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- ****remove Column's methods****: the Column interface is purely a column definition/schema descriptor — it describes the structure of a column within a Table, not the data inside it.
-**** add the CRUD methods on the Table interface**** : Object[] addRow(Object... row), <M extends Map<String,Object>> M addRowFromMap(M row), Iterator<Row> iterator(),  Row getNextRow(), Row getNextRow(Collection<String> columnNames), int getRowCount(), Row updateRow(Row row) ,...
- Extend the coverage: define more methods for SQL injection flaw search, if needed.      
- Add Java parametrization rules, to create ensured C/S links.    

<a name="RNs"></a>
## Release Notes

## Version 1.0.0 Release Notes
* Initial publication
* Define database target methods for 2 classes of Jackcess library.       
   





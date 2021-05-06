Welcome to the com.castsoftware.labs.eagle88 wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an extenstion for Eagle88 Language.

<a name="situation"></a>
# In what situation should you install this extension?
If your application contains Eagle88 application source code and you want to view these object types and their links with other objects, then you should install this extension.

Use Cases of Extension:
- Function Point Counting

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.0, and will be also in future versions.
It relies on UA.    
Furthermore, it has been tested with:    
- CAST AIP 8.3.21  

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions

Add KB update tool with the following lines.

select 
distinct
caller.object_id,
egl88.object_id,
'callLink'
from
cdT_objects caller,
cdt_objects callee,
cdt_objects jcldataset,
cdt_objects egl88,
ctv_links caller_callee,
ctv_links jcldataset_caller
where  caller_callee.caller_id = caller.object_id
and caller_callee.called_id = callee.object_id
and caller.object_type_str = 'JCL Step'
and callee.object_name = 'EAGLE88'
and callee.object_type_str = 'JCL Procedure'
and jcldataset.object_type_str = 'JCL Data Set'
and jcldataset_caller.caller_id = caller_callee.caller_id
and jcldataset_caller.called_id = jcldataset.object_id
and egl88.object_type_str = 'Eagle88 Program'
and egl88.object_name = SPLIT_PART(egl88.object_name::TEXT, '(', 1)


Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed


<a name="preparation"></a>
## Source preparation and analysis configuration instructions

The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories:
The source code for Eagle88 need to be delivered with the following file extensions:

|Source Code Type   | Required Extension |  Mandatory/Optional | Comments   |
| ------------- | ----------------- |  ------------------ | -------------   |
| Eagle88 programs  | *.egl88       | Mandatory   | 1 program per file   |

<a name="analysis"></a>
## Analysis processing

Analyze your delivered application source code in the CAST Management Studio using a User Defined UA Job by Selecting Eagle88 from the technology list.

## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten


<a name="expect"></a>
## What results can you expect?

![Supported](https://github.com/CAST-Extend/com.castsoftware.labs.eagle88/blob/master/Flow.JPG)


The following objects will be displayed in CAST Enlighten.

| Object type       | Object Description     |
| ----------------|:----------------|
| Eagle88 Program| Eagle88 Program  | 
| Eagle88 File| File used in Eagle88 Program  | 
| Eagle88 Tag| Tag  | 

This translates to the following in CAST Enlighten: 

<a name="links"></a>


## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| UseLink| Source file  | Eagle88 Tag  |
| UseLink| Source file  | Eagle88 File  |
| UseAccessReadLink| Source file  | Eagle88 File  |
| UseAccessWriteLink| Source file  | Eagle88 File  |


<a name="graphical"></a>
## Sample graphical view in Enlighten
![Language Links](https://github.com/CAST-Extend/com.castsoftware.labs.eagle88/blob/master/Flow.JPG)


<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements

- none

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast Labs Community.

## Version 1.1.0 Release Notes
Added pre processor python script to make it compatible with AIP Console.
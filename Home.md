>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
This extension adds support, especially quality checks, for **XSLT** (Extensible Stylesheet Language Transformations).

# In what situation should you install this extension?
When your JEE application makes usage of XSLT and .xsl files are delivered along with Java source code.
This extension will analyze XML and XSL source files.

# XSLT versions compatibility

This extension is compatible with following versions of XSLT:

| XSLT version   | Supported | Comment |
| ---------------|:---------:|:--------|
| XSLT 1.0          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| XSLT 2.0          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| XSLT 3.0          |   ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)  | Not tested : XSLT 3.0: became a W3C Recommendation on 8 June 2017  |




# CAST AIP compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.3.6, and will be also in future versions.
It relies on Universal Analyzer and Metric Assistant v2 (MAv2).

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Configuration instructions

Once registered, this extension is integrated to the normal process of a Universal analysis.

* Edit Dashboard Service
* Import Assessment Model

If installed on a fresh triplet, a unique **Import Assessment Model** is sufficient (AIP 8.2.x).        
For AIP 8.3.x, this is no more required.

# Operation instructions

## Source preparation and analysis configuration instructions

Before each analysis, a **source preparation operation** is required to make the .xsl files ready for UA parsing.     
* Copy all the files in **input** folder of preprocessor.       
* Run preprocessor.      
* Select the **output** folder as part of a DMT package (existing or new package), of type **Files on you file system**.       
* Add **manually an Analysis Unit**, of type Universal Analyzer, selecting **XSLT**.       
* Select the root of DMT package files in Deploy folder.       

Please note that XSLT preprocessor is responsible to add 
1. start and end tags (BEGIN_XSL and END_XSL) in the XSL files (*.xsl).
2. start and end tags (BEGIN_TEMPLATE and END_TEMPLATE) in the XSL files (*.xsl)
3. start and end tags (BEGIN_XML and END_XML) in the XML files (*.xml)
4. Other files are copied unchanged.


## Analysis processing

Analysis will be conducted as follow:       
* The UA engine will run on the selected source code, and save XSLT objects in the Analysis Service.
  * This task produces a log file, important to check.       
* MAv2 (Metric Assistant) will decorated these objects with additional properties.       
  * This task produces a log file, important to check.       
* At snapshot time, the framework will computed XSLT quality rules for these object types.       
  * This task writes records in mytriplet_local.dss_history table, important to check in case of issue.       

## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Error should be fixed.
  * Warning messages should be explained or fixed        
Following Warning is harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	An unnamed object of type 'XXXXX' has been detected         

* Check Analysis Unit content
  * Check at least that the number of XSLT Stylesheet is equal with the DMT package content (number of .xsl files)
  * Check that you have a decent number of XSLT Templates (greater than XSLT Stylesheet)
In case of mismatch, there is likely a parsing error.
- Check that the source code in Deploy folder **has been preprocessed**.
- Use **UA Assistant** tool, Preview feature to test interactively a few source files (preprocessed ones).
- Adapt the LanguagePattern.xml's regexp if needed.
    
Sample AU content:
![XSLT_AU_content](https://github.com/CAST-Extend/com.castsoftware.uc.xslt/blob/master/XSLT_AU_content.png)


# What results can you expect?

Custom objects will be created in Analysis Service as follow:

## List of custom objects
| ID          | Custom object type    | 
| ------------|:----------------------|
| 12000009    | XML File              |
| 12000006    | XSL Stylesheet        |
| 12000007    | XSL Template          |

## List of links between custom objects
| link type       | Caller type  | Callee type   | Comment                                                          | 
| ----------------|:-------------|:------------- |:-----------------------------------------------------------------|
| accessLink      | XML file     |  XSL file     |  Handled by UA MM                                                |
| calllink        | XSL Template |  XSL Template |  Handled by UA MM                                                |

## Sample graphical view in Enlighten
![Enlighten](https://github.com/CAST-Extend/com.castsoftware.uc.xslt/blob/master/XML_To_XSL_To_Template.JPG)

New quality rules will be visible in CAST Dashboards.

## List of quality rules
| ID          | Quality Rule name                                                                                       | 
| ------------|:--------------------------------------------------------------------------------------------------------|
| 12700010    | Avoid using the operator // near the root (XSLT)                                                        |
| 12700014    | Avoid using empty content for instructions like xsl:for-each, xsl:if, xsl:when and xsl:otherwise (XSLT) |
| 12700006    | Avoid using xsl:element or xsl:attribute (XSLT)                                                         |
| 12700008    | Set the indent attribute in the output declaration to off when outputting XML or HTML (XSLT)            |
| 12700016    | Don't use node-set extension function if XSLT 2.0 (XSLT)                                                |
| 12700004    | Avoid use of very long xpath queries (XSLT)                                                             |
| 12700002    | Avoid xsl:for-each, use Template Match (XSLT)                                                           |
| 12700012    | Avoid using the operator // in XPath expressions (XSLT)                                                 |

They are contributing to 3 different Technical Criteria as follow:

## List of quality rules - per technical criteria
| 61009       | Complexity - Algorithmic and Control Structure Complexity                                     | 
| ------------|:----------------------------------------------------------------------------------------------|
| 12700010    | Avoid using the operator // near the root (XSLT)                                              |
| 12700012    | Avoid using the operator // in XPath expressions (XSLT)                                       |
| 12700016    | Don't use node-set extension function if XSLT 2.0 (XSLT)                                      |

| 61024       | Programming Practices - Structuredness                                                        | 
| ------------|:----------------------------------------------------------------------------------------------|
| 12700002    | Avoid xsl:for-each, use Template Match (XSLT)                                                 |
| 12700004    | Avoid use of very long xpath queries (XSLT)                                                   |
| 12700006    | Avoid using xsl:element or xsl:attribute (XSLT)                                               |
| 12700008    | Set the indent attribute in the output declaration to off when outputting XML or HTML (XSLT)  |

| 61031       | Complexity - Empty Code                                                                                 | 
| ------------|:--------------------------------------------------------------------------------------------------------|
| 12700014    | Avoid using empty content for instructions like xsl:for-each, xsl:if, xsl:when and xsl:otherwise (XSLT) |


# Known issues

- Missing icons for all 3 objects types

- Preprocessor not automated (no prepro\launch.bat) : need a manual preprocessing, using BAT script in XSLT_Preprocessor folder.


# Limitations and potential enhancements

- Move to an SDK-based extension (get rid of preprocessor, LanguagePattern and CASTMetrics (MA v2))
- Preprocessor do modify the XML files, this could be a problem for other component of JEE analysis.
- Add links from Java to XML, Java to XSLT.
- Add CWE rules related to XSLT injection.

# Versions

## Version 2.1.1 Release Notes
* Initial package repackaged as extension for publication.    

## Version 2.2.0 Release Notes
* IMPORTANT FIX: Added the manual preprocessor, in **XSLT_Preprocessor** folder.    
** It must be used prior to deliver source code. Only preprocessed source code will be parsed correctly.    

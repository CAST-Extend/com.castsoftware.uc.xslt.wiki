# Introduction
This extension adds support, especially quality checks, for **XSLT**. 

# In what situation should you install this extension?
When your JEE application makes usage of XSLT and .xsl files are delivered along with Java source code.
This extension will analyze XSL source files.

# XSLT versions compatibility

This extension is compatible with all recent versions of XSLT.


# CAST AIP compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.2.6, and will be also in future versions.
It relies on Universal Analyzer.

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

In **DMT**, create a package to deliver source files.
Package and Deliver.
No discoverer : in **CMS**, add manually an Analysis Unit, or type Universal Language, select **XSLT** as language.    

## Analysis processing

TODO : See PSFT security extension (Application level log)     

## Checks to be performed upon analysis


# What results can you expect?

New quality rules will be visible in CAST Dashboards.
They are contributing to X different Technical Criteria as follow:

## List of quality rules - per technical criteria

| 61004       | Architecture - OS and Platform Independence         | 
| ------------|:----------------------------------------------------|
| 2979000     | XSLT: blabla                                      |



# Known issues

- TOBE completed     


# Limitations and potential enhancements

- TOBE completed

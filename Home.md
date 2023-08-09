ACUITY system is intended to perform an effective analysis of ongoing clinical trial information while providing integrated and interactive views of the clinical data.  

# Project Architecture Overview
The system includes several applications:  
* **VAHub** - a web application that enables users to view and interact with clinical data. This raw data is uncleaned and unvalidated. Data is read into the ACUITY database, which in turn populates the graphs and tables that users see in ACUITY
* **AdminUI** - a web application that provides the ability to fine-tune the clinical study data before loading to ACUITY DB
* **VASecurity** – a web application providing authentication/authorization settings for the system

![HighlevelScheme](uploads/images/common/Scheme_Modules.jpg)

# Getting started

* [System Requirements](./System-Requirements)

## ACUITY deployment and configuration
### Actual instructions:
* [Azure Setup](./Azure-Setup) - preparation of all settings for ACUITY on the Azure portal (includes VM creation and setup, applications registration, file storage creation etc).
* [SSL Certificates](./SSL-Certificates) - generation (if needed) and installation of SSL certificates for ACUITY. 
* [Applications Setup](./Applications-Setup) - installation of ACUITY applications in containerized (actual) form. Requires prepared Azure-side customizations and SSL certificate for full-featured work, but running in development mode is available without them.
* [Application Spring Configs](./Applications-Spring-Configs) - structure of ACUITY Spring configuration files with comments.
* [Github packages and Docker images](./Github-Packages) - description of Github packages which contain Maven artifacts and docker images

# Explore the documentation

**VAHub**
* [Overview](./VAHub-ACUITY-(Visual-Analytics-Hub-for-Clinical-Trials))  
* [Front end documentation](./VAHub-Front-End-Overview)
* [Back end documentation](./VAHub-Back-End-Overview)
* [QA process](./VAHub-Manual)

**AdminUI**
* [Overview](./Admin-UI-(Clinical-Data-Mapping-and-Loading-Application))
* [QA process](./AdminUI-Manual)

**VASecurity**
* [Overview](./VASecurity-(User-Access-Settings-Application))
* [QA process](./VASecurity-Manual)

**Database**
* [Overview](./ACUITY-DB-overview)
* [Result data tables](./ACUITY-DB-result-tables) — tables for data uploaded by **AdminUI** during ETL and presented by VAHub.
* [Mapping data tables](./ACUITY-DB-mapping-tables) — tables for service data mostly used by AdminUI for ETL.
* [Third party solution tables](./ACUITY-DB-third-party-solutions-tables)
* [Other data tables](./ACUITY-DB-acuity-schema-tables)
* [Tables to delete](./ACUITY-DB-tables-to-delete) - supposedly useless tables.

**ACUITY-transform (SDTM tool)**
* [Overview and running](./Acuity-Transform_Overview)

**Using application**
* ["How to"](./Using-Application#how-to)

**General FAQ**
* [Test report](./Test-Report)

# How to get help
[To be added]

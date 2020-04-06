## Technological solution and implementation
-----
<p>
The developed solution extracts data from the existing eProcurement system and converts it to the OCDS standard while allowing the legacy solutions to continue running unaffected. Once the data has been converted to the OCDS it is consolidated in one database. A reporting module for public authorities has been set up, which access this data directly through an API. This module allows users to analyse the eProcurement data and view it through a number of different angles and filters. The overall result is accessible to all government bodies and enforcement agencies with access control, to ensure that each type of user would have access to the appropriate level of public procurement information.

-----

### Data extraction and transformation

The data drawn upon is extracted in the following ways:
* Directly from the eProcurement system 
* Middleware is used to extract this data, convert it to the OCDS and store it in a consolidated database. 
This process is shown in Figure 1. 

_Figure 1: OCDS Transformation and Analytics_

![](https://github.com/DPAteam/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Architecture.png)

The process of developing this data extraction and transformation system has a number of steps. First, there is a systems exploration stage. During this stage, the project team describes the processes by which the eProcurement system operates, it conducts technical analysis of these business processes and models them using business process modelling notation (BPMN). Following this, an analysis of the system database is conducted in order to understand how it operates, to assess the quality and consistency of the data, and to judge how best to extract the data. Following this, business analysis is conducted in order to map the data in the database onto the OCDS standard. 
Once these analytical phases are complete, the project team develops the APIs through which the data is extracted from the live eProcurement systems and those through which the data is made available for the business intelligence tool also developed.

-----

### Data analytics tool

The EBRD provides a pre-defined set of dashboards which provide different analytical angles through which the OCDS data can be viewed. These dashboards provide a breakdown between different stages, processes and markets. Aspects such as the number of complaints and challenges, purchases made by a particular public entity, or the number of successful procurement procedures completed can be measured. The data to be examined at different levels of detail, ranging from an overview of the functioning of the procurement system to data on individual public procurers or tenderers.
Drawing on these dashboards, the data analytics tool - “Explorer” has been provided. The “Explorer” is built for public procurement analysts within the Ministry of Finance as well as other public administrations and is intended to support their decision-making. The Ministry makes use of Qlik Business Intelligence software in order to view the “Explorer” data. The standard set of dashboards provided by the EBRD was tailored according to the needs of the Ministry and according to the nature and quality of the data available. The Ministry is able to further develop its own aspects to measure and visualise according to their priorities. Using the “Explorer” tool, automated reports on public procurement in Kazakhstan can also be generated. 


_Figure 2: Data analytics tool_

![](https://github.com/DPAteam/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/BI%20purpose%20Data%20Audience.png)

The EBRD provided support to the public authorities for the development of the business intelligence tool. This includes not just technical support in relation to the digital tools being used, but support regarding the methodologies to use to calculate the measures of the various procurement procedures. This was done to ensure the proper alignment of the procurement processes followed and the indicators used to measure them.
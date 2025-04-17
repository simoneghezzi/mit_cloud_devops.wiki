
![image](https://github.com/user-attachments/assets/b8c9fea4-3558-4cc4-86b8-4d8abf44b817)  
  

![image](https://github.com/user-attachments/assets/a4ea91f1-9557-4aff-b34d-66a6031d9e0f)  




### Background

This is the case of a Swiss university hospital, employing ~11.000 people.
There is a technology department, and part of it is the data team, composed of 2 separate teams, Dev and Ops; the 2 teams are responsible for all insights and data deliveries for the hospital personnel, as well as research projects conducted from external entities.   
Over the years, the Dev team has created a few dozens SQL snippets, shared among the team, that help solve the most frequent SQL requests.
This is the major data knowledge base available in the hospital. Most of the remaining knowledge is in the heads of its employees, and not written anywhere.
    
The DWH runs on-prem, using SQL server; ETL consists of a bunch of SSIS scripts and currently takes 10 hours every day to run.  
The hospital recently replaced 50+ systems with a large EHR monolith.  
The new system also uses SQL server for DWH, however, a huge data migration is underway, involving several changes to the DWH architecture.  
  
  
### Problems

1. Ops is struggling to keep the datawarehouse stable
    - ETL takes 10 hours
    - frequent errors, normally fixed within hours
    - migration to new system adds to an already excessive workload
    - deployment requests from the dev team take weeks to months: requests are sent to a DL with the new code attached. Tests or error handling are in principle required, but nobody respects it; no SLA and poor feedback from Ops.

2. Devs overloaded with requests:
    - difficult communication with medical teams, skillset very far from each other
    - new requests typically wait weeks to months
    - Data is often difficult to find, especially data coming from SAP, due to lack of proper documentation
 

### Solution  
Regarding problem 1, Dev team should support the Ops team, i.e. taking some of the following actions:

1. Put all code and most knowledge on GitLab
    - make code easily available/findable
    - change requests to Ops team go through GitLab merge requests
    - knowledge base on GitLab, eventually reference Sharepoint or other sources when needed 
2. Have Devs and Ops jointly go through all SSIS jobs, making sure each job is tested, has error handling and respects naming convention. This should reduce the errors. Then, establish a process that each merge request is only accepted when the code passes the tests needed in regard to working properly with real data, handling errors properly, and respecting the naming convention.
3. If compliant with healthcare regulations, migrate to the cloud, parallelize ETL tasks to reduce ETL time from 12 hours to ~2 hours.
    - Re-platform: move to the cloud and change the database tool from SQL server to i.e. Databricks, Snowflake or Amazon Aurora.
    - Replace SSIS scripts with a more modern orchestration

Regarding problem 2:  
5. Continue developing the knowledge base of SQL snippets to include the new system, to share frequently used code among the dev team  
6. Build a data catalog for the SAP based part of the DWH (still missing)  


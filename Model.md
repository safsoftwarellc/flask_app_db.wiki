-----------------------------------------------------------------
* Given I have login into Service Automation Framework Tool
* When I Create Test for Posting Message to MQ
* Then I have validated in Database
-----------------------------------------------------------------
* Given I have login into Service Automation Framework Tool
* When I Create Test for Posting Message to Solace
* Then I have validated in Database
-----------------------------------------------------------------
* Given I have login into Service Automation Framework Tool
* When I Create Test for Posting Message to REST Service
* Then I have validated in Database
-----------------------------------------------------------------
* Given I have login into Service Automation Framework Tool
* When I Create Test for Posting Message to NAS location
* Then I have validated in Database
-----------------------------------------------------------------

Users and Projects:
  - SAF_Projects
  - SAF_Users
  - SAF_UserProjects
  - SAF_UserRoles
  - SAF_Images
-----------------------------------------------------------------
Resources:
  - SAF_Resource_PayloadTemplates
  - SAF_Resource_PayloadTemplate_Mappings
  - SAF_Resource_Payload_Split_Messages
  - Test Data related (Excels)
  - Validation Data related (Excels)
      - SAF_Resource_Excel_Files
      - SAF_Resource_Test_Data_Info
      - SAF_Resource_Validation_Data_Info
      - SAF_Resource_Validation_Data_Sheet_DB_Table_Mapping
  - SAF_Resource_Queue_Info
  - SAF_Resource_DB_Info
  - SAF_Resource_Certificate_Info
-----------------------------------------------------------------
Tests:
  Basic 3 sections 
    > (Payload Info, Test Data Info)
>     (Queue Info)
>     (Validation Info)
  Next Level
    > Call Basic level tests one by one
>     Read Output of One Test into Another
>     Build a Sequence
-----------------------------------------------------------------
TestRun:
  > Run Basic Tests
>   Run Next Level Tests
-----------------------------------------------------------------
Results:
  > Have results for each run with Run ID


  

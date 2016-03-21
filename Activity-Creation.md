Make sure that you have reporting-organisation entered before entering Activity Information. In any case, you will not be able to create Activity without entering **Reporting Organsation** information in the settings page.

There are two ways to create activity.

1. Form-based Entry
2. Bulk Activity Import

### 1. Form-based Entry
You will be asked to enter the activity identifier first and then you will be able to add other activity information like title, description, transactions and so on.

![Activity Identifier: First step in Activity Creation](https://cloud.githubusercontent.com/assets/120488/13633984/e033ba62-e61a-11e5-9096-82a8b4f3faec.png)

Your activity [iati-identifier](http://iatistandard.org/201/activity-standard/iati-activities/iati-activity/iati-identifier/) must be prefixed with your [organisation identifier](http://iatistandard.org/201/activity-standard/iati-activities/iati-activity/reporting-org/). In AidStream, you have to enter the latter part of the iati-identifier, since you already have entered the reporting-organisation-identifier in the settings page.

Your activity-identifier must be unique in your account else you will be prompted to update the identifier. 

You will see some of the default values (if entered in **settings**) when you create activity, which you may edit after activity creation. 

![Part of new Activity creation which you may change later](https://cloud.githubusercontent.com/assets/120488/13633994/f5eb2232-e61a-11e5-9f24-d2564da8e6c1.png)

After activity creation, you will see **Reporting Organisation** and **Activity Identifier** being filled. Now you may start filling different fields of Activity. See information on [adding General Information to your Activities](https://github.com/younginnovations/aidstream-new/wiki/Adding-General-Information-to-Activity)

![image](https://cloud.githubusercontent.com/assets/120488/13634065/504d4db8-e61b-11e5-9917-b7fad73c44e1.png)

There's a basic workflow in place to ensure that your activity is valid and compliant to the IATI standard version that you are using in AidStream. In the publishing workflow, you will be prompted with different errors based on whether mandatory fields are present or not. Also if you have legacy data that have been migrated from the previous system, you might see strange kinds of errors based on how you have entered data in previous system. 

### 2. Bulk Activity Import
You can also import the activities directly into the system using standard csv template. There are only limited fields (see below) that you can import for now. These are minimum required fields for valid IATI activity file. 

* Activity_Identifier
* Activity_Title
* Description_General
* Description_Objectives
* Description_Target_Group
* Description_other
* Activity_Status
* Actual_Start_Date
* Actual_End_Date
* Planned_Start_Date
* Planned_End_Date
* Funding_Participating_Organization
* Implementing_Participating_organization
* Recipient_Country
* Recipient_Region
* Sector_DAC_5Digit

**Activity_Identifier** is the internal identifier of your activity. The system will automatically create iati-identifier - which is concatenation of your reporting-organisation-identifier and activity-identifier.

You see there are 4 different types of **description** - write under the one that's applicable for you or you may have all 4 types of descriptions. But you need at least one description for valid activity xml.

**Activity status** requires one of the available [codelist](http://iatistandard.org/201/codelists/ActivityStatus/). So it takes only numeric value (1 to 6).

The **dates** are also expanded to multiple columns based on the [date type codelist](http://iatistandard.org/201/codelists/ActivityDateType/). You need to mention at least one of the planned or actual start date for the valid activity xml. 

For the **participating organisation**, the template includes only the funding and implementing roles as one of these are must for the activity to be valid. If you have other types of [participating organisation](http://iatistandard.org/201/codelists/OrganisationRole/), then you may enter those after importing activity with the use of forms. 

You need to mention the codes from the [Countries codelist](http://iatistandard.org/201/codelists/Country/) in the **Recipient country**.

Similarly you may mention the codes from the [Regions codelist](http://iatistandard.org/201/codelists/Region/) under **Recipient region** column
Currently, AidStream supports XML of IATI version "1.03" , "1.05", "2.01" and "2.02". Please make sure your activities are either any one of these mentioned version. 

## Uploading the XML file
* Hover on 'Add Activity' and click on 'Import Activity XML'. 
* Choose the XML file and click on upload button.

![import-xml-step1](https://cloud.githubusercontent.com/assets/5945626/23746743/25a58f0a-04e5-11e7-985e-818cd7c5c93e.gif)

Once the Xml file is uploaded, it will be sent to the queue and processed.

## Status of Activities Being Imported
If the xml file is valid, then the status of activity being imported is displayed.

![xml-import-status](https://cloud.githubusercontent.com/assets/5945626/23746952/0b87ae90-04e6-11e7-80a7-778357964906.png)

While the activities are being imported, you can perform other tasks in AidStream. If you refresh the site, then you can see the list of the imported activities.

## Identifying Xml Imported Activities
The activities that are imported from the xml have red warning icon besides its title.

![imported-activities](https://cloud.githubusercontent.com/assets/5945626/23747499/fd01d2cc-04e7-11e7-8c13-8070895e4a4e.png)

## Xml Imported Activities
All the xml imported activities are mapped to the latest version of IATI standard (currently 2.02).The imported activities might not have fulfilled the standard of latest version so the imported activities cannot be taken into completed, verified or published state.

![xml-error-status-bar](https://cloud.githubusercontent.com/assets/5945626/23747977/cd4d9dca-04e9-11e7-93fc-6a03ee4ec598.png)

The data which has been deprecated or is invalid for the latest version are skipped. Most of the time, users have to enter the data which are required in the latest version but not present in the imported version. To help users enter those data, AidStream will display the list of the elements along the description messages(data that are missing or invalid). Clicking on the message will redirect them to the form where you can enter/correct the value.

![error-message-displayed](https://cloud.githubusercontent.com/assets/5945626/23748983/0a306c14-04ee-11e7-9097-9e7c5e1045d6.png)

Once you have corrected the data then you can take the data to complete,verified and published state. 











 



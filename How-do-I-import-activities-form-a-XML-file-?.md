Currently, AidStream supports XML of IATI version "1.03" , "1.05", "2.01" and "2.02". Please make sure your activities are either any one of these mentioned version. 

## Uploading the XML file
* Hover on 'Add Activity' and click on 'Import Activity XML'. 
* Choose the XML file and click on upload button.

![import-xml-step1](https://cloud.githubusercontent.com/assets/5945626/23746743/25a58f0a-04e5-11e7-985e-818cd7c5c93e.gif)

Once the Xml file is uploaded, it will be sent to the queue and processed.

## Status of Activities Being Imported
If the xml file is valid, then the status of activity being imported is displayed.

![xml-import-status](https://cloud.githubusercontent.com/assets/5945626/23746952/0b87ae90-04e6-11e7-80a7-778357964906.png)

While the activities are being imported, users can perform other tasks in AidStream. If the site is refreshed, then the list of the imported activities can be seen.

## Failed Activities
The activities whose IATI identifier is already present in AidStream are not imported. It means that if you already have an activity with IATI Identifier (AA-AAA-123-ABC) in AidStream and if same IATI identifier is present in XML, then only the activity with the identifier is not imported from xml.

## Identifying Xml Imported Activities
The activities that are imported from the xml have red warning icon besides its title.

![4](https://cloud.githubusercontent.com/assets/5945626/23782759/df2a1bc8-057e-11e7-8ece-a90aaa1f0b5e.jpg)

## Xml Imported Activities
All the xml imported activities are mapped to the latest version of IATI standard (currently 2.02).The imported activities might not have fulfilled the standard of latest version so the imported activities cannot be taken into completed, verified or published state.

![1](https://cloud.githubusercontent.com/assets/5945626/23782739/ba4dfe14-057e-11e7-977d-30cc3dfeaec2.jpg)

The data which has been deprecated or is invalid for the latest version are skipped. Most of the time, users have to enter the data which are required in the latest version but not present in the imported version. To help users enter those data, AidStream will display the list of the elements along the description messages(data that are missing or invalid). Clicking on the message will redirect them to the form where you can enter/correct the value.

![2](https://cloud.githubusercontent.com/assets/5945626/23782767/ee9c1ff2-057e-11e7-889b-c2083fff70a5.jpg)

Once the data is corrected then the activity can be taken to completed, verified and published state. 

## Malformed XML

If the uploaded xml file doesn't validate with xml schema, then the users are redirected to page where schema errors are displayed. The line where errors are present is highlighted.

![3](https://cloud.githubusercontent.com/assets/5945626/23782763/e7061f9a-057e-11e7-9c11-7bdbfc7c6c2a.jpg)

## Having Trouble Importing Activities from XML

If you have any queries or issues in importing activities from xml, then please shoot us an email at support@aidstream.org. Also, please attach the xml file you were trying upload.












 



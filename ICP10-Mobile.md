****Name:Yamini Reddy Dontireddy****

****Class ID: 12****

****Moto:****

EarthQuake APP -The user should be able to view the list of earthquake places and should be able to navigate to the USGS link - android application.

****Tools & Technologies used:****

Android Studio, Java, GitHub

****App Icon:****

The app name is "EarthQuakeApp". If searched in the phone, you will be able to find the icon as below.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/Appsearch.png)

****EarthQuake ListItems Screen:****

Below is the Screen where the user can view the different places where the Earthquakes occured.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/EarthquakeApp.png)

After clicking on any of the listed view, you will be able to navigate to the USGS link as below. a

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/RoutingOutput.png)

****Code Snippets:****

****API - JSON Data:**** Below is the JSON data where the respective paramenters/queries such as limit , minmag, maxmag etc.. used.

The USGS link with all the parameter details are gathered from the below site. 

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/API.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/JSON.png)

****Android Mainfest XML file:****

This is the key building block of the Android apps and can define all the permissions.I have added the internet permission in AndroidManifest.xml file to enable internet access in device/emulator .

****AndroidMainfest.XML Snippet:****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/AndroidMainfestXML.png)

****Java Code Snippets:****

The activity navigation functionalities have been defined in the Java code below.

API is passed below in the EarthQauake Activity. 

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/Earthquakeactivity-api.png)

A URL is created, and a connection is established.Various data for the fields such as url, place, features etc are feteched from the JSON data.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/QU1.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/QU2.png)

Using Adapters, the data items is converted into the view items.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/EQAdaptar1.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/EQAdaptar2.png)

And finally the Asynctask to retrieve the earthquake data

****Layout Snippets:****

Place where you can play with the components.You can change the alignments, color insert all the properties and can switch between the design and text tabs .

****ActivityXML Snippet - Earthquake List view****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/Layoutactivity1.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/Layout_design.png)

****Deploying App:****

Installed the Simulator and have run the program.Below is the Virtual machine i have created to run the app.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP3-Mobile/EarthquakeApp/ScreenPrints/emulator.png)

****Source code Link:****

https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/tree/master/Mobile/ICP3-Mobile


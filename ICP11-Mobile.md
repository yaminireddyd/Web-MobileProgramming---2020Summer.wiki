Name:Yamini Reddy Dontireddy

Class ID: 12

Moto:

Android Hardware Components APP -The user should be able to view the list of earthquake places and should be able to navigate to the USGS link - android application.

Tools & Technologies used:

Android Studio, Java, GitHub

App Icon:

The app name is "EarthQuakeApp". If searched in the phone, you will be able to find the icon as below.

image

EarthQuake ListItems Screen:

Below is the Screen where the user can view the different places where the Earthquakes occured.

image

After clicking on any of the listed view, you will be able to navigate to the USGS link as below. a

image

Code Snippets:

API - JSON Data: Below is the JSON data where the respective paramenters/queries such as limit , minmag, maxmag etc.. used.

The USGS link with all the parameter details are gathered from the below site.

image

image

Android Mainfest XML file:

This is the key building block of the Android apps and can define all the permissions.I have added the internet permission in AndroidManifest.xml file to enable internet access in device/emulator .

AndroidMainfest.XML Snippet:

image

Java Code Snippets:

The activity navigation functionalities have been defined in the Java code below.



image

A URL is created, and a connection is established.Various data for the fields such as url, place, features etc are feteched from the JSON data.

image

image

Using Adapters, the data items is converted into the view items.

image

image

And finally the Asynctask to retrieve the earthquake data

Layout Snippets:

Place where you can play with the components.You can change the alignments, color insert all the properties and can switch between the design and text tabs .

ActivityXML Snippet - E

image

image

Deploying App:

Installed the Simulator and have run the program.Below is the Virtual machine i have created to run the app.

image

Source code Link:
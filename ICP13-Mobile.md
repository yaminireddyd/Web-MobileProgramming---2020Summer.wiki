
****Name:Yamini Reddy Dontireddy****

****Class ID: 12****

**Moto:**

****Medical Assistance APP**** -The user should be able to speak and the google assistance will play back and pass its comments(Android application).

****Tools & Technologies used:****

Android Studio, Java, GitHub , Vysor(Google chrome Extension)

****App Icon:****

The app name is "SpeechtoText". If searched in the phone, you will be able to find the icon as below.

****MainScreen:****

Below is the Screen where the system says "Hello".

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP6-Mobile/SpeechToText/Documentation/Screen-Prints/Output1.png)

After clicking on the mic , the user can talk and and the text gets displayed in the editor.

i.e Once the user said hello, the app should speak, "what is your name? and then the user clicks on the mic button to say, "My name is" +<your name> and extracts the name of the user and then save it as editor level.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP6-Mobile/SpeechToText/Documentation/Screen-Prints/Output2.png)

Displays the time too as below.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP6-Mobile/SpeechToText/Documentation/Screen-Prints/Output3.png)

****Code Snippets:****

****Vysor: google Chrome Extension ****

Installed the Vysor extension and used the Android phone.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP6-Mobile/SpeechToText/Documentation/Screen-Prints/VysorExtension.png)

**Android Mainfest XML file:**

This is the key building block of the Android apps and can define all the permissions.I have added the internet permission in AndroidManifest.xml file to enable internet access in device/emulator .

****AndroidMainfest.XML Snippet:****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP6-Mobile/SpeechToText/Documentation/Screen-Prints/AndroidManifestXM.png)

****Java Code Snippets:****

Using Intents and various methods , the speech is taken and the text is displayed in the editor.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP6-Mobile/SpeechToText/Documentation/Screen-Prints/MainActivity_Java2.png)

Below are the important steps for this:

1.Firstly, recognised the intent by  "Intent intent= new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH)"

2.Then specified package to identify your application.

3.Displayed a hint to the user in the dialog box.

4.Then given a hint to the recogniser about what the user is going to say and finally you can launch the activity for a result.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP6-Mobile/SpeechToText/Documentation/Screen-Prints/MainActivity_Java1.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP6-Mobile/SpeechToText/Documentation/Screen-Prints/MainActivity.png)

****Layout Snippets:****

Place where you can play with the components.You can change the alignments, color insert all the properties and can switch between the design and text tabs .

****ActivityXML Snippet - MainActivity**** 

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/ICP6-Mobile/SpeechToText/Documentation/Screen-Prints/Layout-MainactivityXML.png)

****Source code Link:****

https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/tree/master/Mobile/ICP6-Mobile/SpeechToText




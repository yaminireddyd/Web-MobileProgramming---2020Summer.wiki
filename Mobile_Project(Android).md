****Android Project Report:****

****Team Members:****

****Yamini Reddy Dontireddy - 12****

****Aarthi Nagireddy - 25****

****Anusha Pratipatti - 28****

****Sundeep Meesala -23****

****Objective:****

The main objective of our project is to demonstrate the capabilities of Android Platform, especially developing simple application or use case in Android stack with user friendly UI, service layer with data base interaction. 
NewsHub, an android mobile app that serves as online news aggregator and news information is classified based on topics such as Business, Science, and Entertainment etc with more features for better user experience such as book marks, videos and email sharing. 

****Tools & Technologies Used:**** Android, JAVA, Retrofit, RoomDatabase, GitHub

****Application:****

Application is developed using Java/XML to align with overall architecture and responsive UI that is adaptable to all screens.  

****Front End Overview**** – Application contains below screens for the ease of use and designed intuitively based on cognitive needs.

****Features:****

Current phase is a pilot implementation with simple use case with below features,

• News by categories
• Bookmark 
• Email sharing to anyone
• News Trend
• News related videos from YouTube
• Integration with News API
• Integration with YouTube API
• Swipe Actions
• Full YouTube controls within Mobile App

****Work Flow:****

Mobile App is developed using JAVA and Room Database to align with overall architecture and responsive UI that is adaptable to all screens.

****Data Store****

****Room Database****

Room provides an abstraction layer over SQLite to allow fluent database access while harnessing the full power of SQLite. 

There are 3 major components in Room:

Database:Contains the database holder and serves as the main access point for the underlying connection to your app's persisted, relational data.

Entity:Represents a table within the database.

DAO:Contains the methods used for accessing the database.

****Home Screen**** – Swipe menu with colorful UI designed to improve the app navigation.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/LandingPage.png)

****News Home:**** This screen contains news categories and news items are grouped under above categories and this is extendible to add more news categories.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/MainPage.png)

****Swipe Action****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/Swipenavigation.png)

****Business News Tab**** News grouped under any specific category is displayed in the above screen.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/BusinessNews.png)

****Sports News Tab****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/SportsNews.png)

****Technology News Tab****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/TechnologyNews.png)

****Health News Tab****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/HealthNews.png)

****Science News Tab****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/ScienceNews.png)

****Bookmarks Screen****

User can book mark any news link and read it later.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/Bookmarked_saved.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/Bookmarks.png)

****Email Sharing**** 

Users can share the news articles through email and link would be shared with recipient.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/Email.png)

****YouTube Videos****

User can view news related videos directly in the app with all controls just like watching in YouTube platform. 

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/YoutubeVideo.png)

****Trending News****

Trending news articles are displayed in Trending screen to know about the latest news trend.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/Link_TrendingNews.png)

****Emulator****

There are various different types of emulators available, which can be installed and can be used as Android devices. 

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/AVD%20Manager.png)

****Android App Search****

After installation, search for the app “News Hub” as below.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/AppSearch.png)

****API's****

Two APIs are used to integrate with News and YouTube.

• News  API
• YouTube API

****News API:****

It is a simple HTTP REST API for searching and retrieving live articles from all over the web. Singed up in NewsApi account and got the End Points and API secret Keys. 

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/NewsAPI.png)

****Youtube API:****

API key from the Youtube developers account and also got the SHA-1 Key from the Gradles (Android) and synced both.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/youtubeapi.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/googleconsole_youtubeapi.png)

****Code Snippets****

****Android Manifest XML****

This is the key building block of the Android apps and can define all the permissions.I have added the internet permission in AndroidManifest.xml file to enable internet access in device/emulator .

****AndroidMainfest.XML Snippet:****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/AndroidMainfestXML.png)

****Layout Snippets:****

Place where you can play with the components.You can change the alignments, color insert all the properties and can switch between the design and text tabs .Here are the few main layout snippets.

****MainActivityXML Snippet****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/ActivityMainXML.png)

****HomeActivityXML Snippet****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/HomeActivityXML.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/HomeActivityXML1.png)

****LandingActivityXML Snippet****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/LandingPageActivityXML.png)

****YoutubeActivityXML Snippet****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/YoutubeActivityXML.png)

****Java Code Snippets:****

The activity navigation functionalities have been defined in the Java code below.Here are the few snippets.

****Main Activity:****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/MainActivity_JAVA.png)

****Home Activity:****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/HomeActivity_JAVA.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/HomeAdapter_JAVA.png)

****LandingPage Activity:****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/LandingPageActivity_JAVA.png)

****YoutubeActivity:****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/youtubeActivity_JAVA.png)

****API Classes - NEWS & YOUTUBE:****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/NewsAPI_JAVACLASS.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/YoutubeAPI_JAVAClass.png)

****Database JAVA files****

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/DB1_JAVA.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/DB2_JAVA.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/DB3_JAVA.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Mobile/Mobile_Project/NewsHub/Documentation/ScreenPrints/DB4_JAVA.png)

****Expected Project Outcome:****

This use case and the reference implementation is a good case study to expand the scope on both technology and functional sides. This can be developed as open app for the use of community to improve the reach and authenticity of news on online and social media platforms. 

****GitHub Link:**** 

https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/tree/master/Mobile/Mobile_Project

****Video Link:**** 

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=cf6e1206-19bb-4fdb-9ec4-ac0800425c05&edit=true


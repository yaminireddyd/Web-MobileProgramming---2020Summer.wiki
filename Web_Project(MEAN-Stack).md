****MEAN Stack Project Report:****

****Team Members:****

**Yamini Reddy Dontireddy - 12**

**Aarthi Nagireddy - 25**

**Anusha Pratipatti - 28**

**Sundeep Meesala -23**

****Objective:****

The main objective of our project is to demonstrate the capabilities of Microservices Architecture, especially developing simple application or use case in MEAN stack with all front end, service layer and a data store.

Shifu aka Master Shifu, a secure online application that serves as open online education platform for the community. 

****Languages Used:**** HTML, CSS

****Tools Used:**** WebStorm & GitHub

****Application:****

This platform would enable professors and students across the globe to collaborate and drive education in all native languages that can be accessible across the globe. 

****Features:****

Simple use case with below features,
* Courseware creation by Faculty users
* Edit / Delete Courseware by Faculty users
* Search Courseware by Student users
* Schedule Sessions by Student users
* Resources with course video library (Completed)
* Integration with Google Library for books
* Google Location API integration 

****Work Flow:****

Application is developed using Angular to align with overall architecture and responsive UI that is adaptable to all screens.  

****Data Store****

**MongoDB Cloud**

MongoDB is a cross-platform document-oriented database program. Classified as a NoSQL database program, MongoDB uses JSON-like documents with optional schemas.The application developed is connected to the cloud DB through Express framework.  MongoDB stores BSON documents, i.e. data records, in collections; the collections in databases.

Below are the connection and the DB details, 

**MongoDB Cluster:**

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/mongodb1.png)

**MongoDB Collections:**

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/mongodb2.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/Mongodb3.png)

**Front End Overview –** Application contains below screens for the ease of use and designed intuitively based on cognitive needs.

****Landing Page:**** Slider screens with colorful UI to easily connect with user and convey the mission of this platform.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/Landing%20Page.png)


![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/maincomponent.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/indexhtml.png)

**TypeScript & JavaScript Files:**

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/mainjavascriptfile.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/maintypescript.png)

**App Routing Component Files:**

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/appcomponent_typescript.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/approutingmodulets.png)


****Courses Creation Page:**** Faculty users can log on to the platform and design courses based on their expertise.  Role based access for students and faculty is planned for future development.

Core creation involves a CRUD operation that invokes node service to store the course information in data store vis JSON. 
Also integrated with Google Maps and Places API to enable location suggestions in the location field to capture accurate location information. Once the location is entered, the user can view the map of the location below (Where the Google MAP API is called) 

**Google Maps API:**

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/GoogleMaps_API.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/coursecreation%26edition.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/coursecomponent.png)


****Google Books Page:**** Integrated with Google Books API ,the user can click on the “Read More” button and can navigate to respective site (Where the Google Books API is called) .

**Google Books API:**

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/GoogleBooks%20API.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/GoogleBooksAPIUI.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/bookscomponent.png)


****Course Registration Page:**** The Student users can view the list of courses and register based on the subject, schedule and location. Students can also view the list of other students (only names and skill) who has already registered for any specific course to understand the peer group proficiency level and open slots.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/CoursesView.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/RegisteredUsersList.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/Registrationpage.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/coursescomponent.png)

****Resources Page:**** Students can learn from the offline and recorded videos in this page for offline education. The user can pause or perform any actions on the video. 

Resources pages would be enhanced with other online resources such as books, research papers and reference links in future.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/Resources.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/aboutcomponent.png)

****Contact Us Page:**** Both type of users can contact both admin and academic teams through below contact coordinates.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/ContactPage.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/Web_Project1/MEAN_Stack_Project/projectvektor-master/public/Screenprints/contactcomponent.png)

Responsive Page- Designed to provide the Best Experience for all users. Web pages can be viewed using many different devices: desktops, tablets, and phones. Your web page should look good, and be easy to use, regardless of the device.


****Expected Project Outcome:****

This use case and the reference implementation is a good case study to expand the scope on both technology and functional sides. This can be developed as community online platform where scholars and students can collaborate seamlessly. 

Cloud based microservices architecture will make it scalable for an enterprise level usage and can serve users across the globe.

****GitHub Link:**** https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/tree/master/Web/Web_Project1/MEAN_Stack_Project

****Video Link:**** https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=45d470b9-08f5-404d-8db5-abed003b04de






 







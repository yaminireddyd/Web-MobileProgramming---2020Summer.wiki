**In Class Programming 7**

**Name: Yamini Dontireddy**

**Class ID: 12**

**Languages Used:**
HTML, CSS, Javascript, jQuery, Angular, Typescript, MongoDB

**Tool Used:**
WebStorm, GitHub

**Moto:**

The main moto of this ICP is to implement to implement the MongoDB CRUD operations through Library Management system application.

**UI Snippets:**

Below is the landing page screen , where the user can click on the "+" button to add the new book details. All the created books will be listed in the main page too.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/LandingPage.png)

Only one entry is present in the DB .

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/DB1.png)


**Book Creation Snippet:**

The user is supposed to enter the IBN, Author, Title, Description, Publisher, Published Year and can click on Save button below for the details to be saved.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/DetailsEntry.png)

Once the entry is added, you can view the details saved in the DB. Below is the snippet , where the details are added in the DB.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/DB2.png)

You can view the list updated in the UI too.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/Outputafter%20enteringsaving.png)


**Book Update Snippet:**

The user can click on the edit button below to modify the changes . 

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/Adding%20Details.png)

After modifying the details of the published year.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/UIEdit.png)

Once, the details are updated, the DB also gets updated . Modified the published year from "2018" to "2001" .

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/DBEdit.png)

**Book Delete Snippet:**

The user can click on the delete button below to delete the record. 

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/Adding%20Details.png)

Once the record is deleted in UI it also gets deleted in the DB. 
![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/DB3.png) 

**DB Connection Snippet :**

Gave the cloud MongoDB connection details , with my user credentials and DB details.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/appjs_mongodbconnectiondetails.png)


**HTML& JavaScript Code Snippet:**

**Books List**

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/bookcomponenthtml.png)

Below is the JavaScript logic to show the list of books.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/bookjs1.png)

**Book Creation**

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/bookcreatecomponenthtml.png)

Below is the JavaScript logic for the creation & saving of the details.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/bookjs1.png)


**Book Updation & Deletion**

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/bookeditcomponethtml.png)

Below is the JavasScript code snippet for the record updation.

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/bookjs2.png)

**App module & Routing Services Snippets:**

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/appmodule.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/appjs2.png)

**Compilation Steps Snippet:**

"node app.js" - To show the DB connectivity.
"npm run start" - To run the project. 

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/compilation1.png)

![image](https://github.com/yaminireddyd/Web-MobileProgramming---2020Summer/blob/master/Web/ICP-7(Web%20Lesson7)/LibraryManagementSystem_MongoDB/Screenprints/Compilation2.png)


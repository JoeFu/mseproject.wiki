## 1. Introduction
Currently, the teaching staff working at School of Computer Sciences of University of Adelaide regularly analyze the collected data for improving the teaching practice and evaluating student work. In general, a huge number of data have been collected for several years, and organizing data therefore becomes the problem for the staff for searching and trend analysis.
Fundamentally, there are two data sources which have been operating: the Web Submission (including old and new data systems) and the Moodle forum.

![System Overview](https://github.com/JoeFu/mseproject/blob/master/Documents/Architecture%20and%20design/SystemOverview.png)

## 2. System architecture

The following picture is the architecture of the whole system:

![System Architecture](https://github.com/JoeFu/mseproject/blob/master/Documents/Architecture%20and%20design/SystemArchitecture.png)

Data from the two data sources: Moodle Forum and Web Submission are imported from external files into the database. The website can therefore retrieve data to show charts on user interfaces.

## 3. Website application architecture

The following picture is the architecture of the website:

![Website Application Architecture](https://github.com/JoeFu/mseproject/blob/master/Documents/Architecture%20and%20design/Website_Application_Architecture.jpg)

As soon as users perform actions on the user interface, ajax requests are proceeded by PHP methods before making queries to retrieve data from tables in database. The results, which are returned from those queries, are sent to PHP before rendering them on the UI. 

## 4. DataImporter tool architecture

The following picture is the architecture of the tool for importing data from data sources:

![DataImporter Tool Architecture](https://github.com/JoeFu/mseproject/blob/master/Documents/Architecture%20and%20design/DataImporterTool_Architecture.png)

On the user interface, which is written by using Swing library, users select the data source file(Excel format for Moodle Forum and Text format for Web Submission) and then make a JSON request to Restful API to conduct a query to save data into tables of database. The Restful API module is mainly implemented by utilizing Jersey Framework while Hibernate is used to get access to database. Lastly, the database is managed by MySQL database server.

## 5. Data Query architecture

The following picture is the architecture of the Data Query module:

![Data Query module architecture](https://github.com/JoeFu/mseproject/blob/master/Documents/Architecture%20and%20design/DataQuery_Architecture.png)

The architecture of Data Query module slightly shares a similarity to the architecture of Data Importing tool. Although the flows of sending requests and receiving responses of Data Query module and Data Importing tool through Rest API are identical, the technologies which were used are different. While Jersey Framework was utilized to implement Rest API, the Slim Framework was used for the Data Query module. There is a difference of usage because Data Importing tool is Java-based application, while most of codes at server side of the website are written by PHP. Another difference is that Hibernate ORM was used in Data Importing tool, while PHP Data Objects (PDO) was used in Data Query module at the data access layer.

## 6. Charts and analysis module architecture

Charts and analysis module (Zeyu Lin's component) includes the following codes in the folder "Website/dashboard" [MoodleCharts.html](https://github.com/JoeFu/mseproject/blob/master/Website/dashboard/MoodleCharts.html), [WebsubmissionCharts.html](https://github.com/JoeFu/mseproject/blob/master/Website/dashboard/WebsubmissionCharts.html), [CriticalQuestions.html](https://github.com/JoeFu/mseproject/blob/master/Website/dashboard/CriticalQuestions.html), [controller.php](https://github.com/JoeFu/mseproject/blob/master/Website/dashboard/controller.php), [service_class.php](https://github.com/JoeFu/mseproject/blob/master/Website/dashboard/service_class.php)

The following picture is the architecture of charts and analysis module:

![Data Query module architecture](https://github.com/JoeFu/mseproject/blob/master/Documents/Architecture%20and%20design/ChartsAndAnalysisModule_Architecture.jpg)

The architecture of the component applies the 2-tier model including presentation (view) and business logic (controller) layers. By separating the system into different modules, 2-tier application architecture provides a flexible, reusable and upgraded model. In addition to the usual strengths of modular system with clearly-defined interfaces, the 2-tier architecture is designed for the purpose of decoupling the components independently in reaction to changes in technologies or requirements. To give an example, changes of the interface at the view layer would only have influence on the user interface code.  

Users manipulate on the website at the presentation layer, established by HTML, CSS, JavaScript, jQuery, jQuery UI and ECharts.    

HTML, CSS and JavaScript are the essential elements of front end web page development.  

jQuery is a popular, small and powerful JavaScript library. The aim of jQuery is summarised as "write less, do more". It greatly simplifies things like event handling, DOM manipulation and traversal, calling Ajax and animation with an easy-to-use API that works across different browsers. In native JavaScript, it might need several lines of code to do DOM manipulation. In contrast, this may only need a single line of code in jQuery, which significantly reduces the amount of code, cost, time and improves development efficiency.  

jQuery UI is a collection of widgets, UI interactions, effects, and utilities based on jQuery. It provides various plugins (e.g. Datepicker, Autocomplete), which can be easily applied to interactive web applications. Developing UI components takes huge amounts of time and generally it is not wise to invest time doing that. Under these circumstances UI libraries come to full play. jQuery UI greatly simplifies the process of developing common UI components. It also enables customization by using options.  

ECharts is an interactive, powerful data visualization and charting library for browser. It is written in pure JavaScript. It can run smoothly on PC, mobile devices and support most browsers. Fundamentally, it provides a variety of charts, including line charts, bar charts, scatter diagram, pie chart, thermodynamic diagram, geographical map and so on. Besides, it supports different coordinate systems: cartesian, polar and geo. In addition, it allows data interaction, data screening, view zooming, showing details by providing components, which include visualMap, legend, tooltip, dataZoom and so on. There are also some other features of ECharts: support multidimensional data, display data dynamically and brilliant special effects.  

In business logic layer, PHP programmes are created for handling the requests coming from the presentation tier. The requests from users through actions on the website are transferred to the business logic layer as requests to the controller. The business logic layer is further divided into two parts. "service_class.php" is a class that contains all the functions. "controller.php" determines which function of "service_class.php" to invoke based on the parameter passed in the request. The reason for having a class that contains all the functions is that class and functions are prerequisites for unit testing. The reason for further dividing business logic layer into two parts is that it provides a flexible, reusable and upgraded model. To give an example, changes of a function of "service_class.php" would not have influence on "controller.php".  

The business logic layer is established by PHP programming language. In fact, PHP, which is a scripting language, is extensively used and particularly appropriate for web development and can be embedded into HTML. One difference that distinguishes PHP from other client side languages like JavaScript is its basis of execution on the server. Furthermore, the best things in using PHP is definitely easy to be used and it offers numeric advanced features for professional programmers.  

The presentation layer sends AJAX request to the business logic layer. The reason for using AJAX is that it can update the content of the web page dynamically without refreshing the page and it can pass parameters in the request. After the business logic layer receives the AJAX request from the presentation layer, it will perform different tasks according to the business logic. If the business logic layer executes database queries and needs to send back the data to the presentation layer, JSON data type is used. There are two reasons for using JSON. One reason is that ECharts requires JSON data type, which is compulsory. The other reason is that JSON is language independent, which means that these functions can be reused in other applications and systems.  

The database of this project is MySQL, which is an open-source relational database management system (RDBMS). The major advantage of MySQL is that it is free and it can work on different platforms, including Windows, Linux, Unix and so on. It is stable, fast and it supports multi-threads and multi-users. Besides, MySQL is the most common database used with PHP. PHP combined with MySQL are cross-platform (one may develop in Windows and deploy on a Linux platform).
-------------------------------------------------

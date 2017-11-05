## 1. Introduction
Currently, the teaching staff working at School of Computer Sciences of University of Adelaide regularly analyze the collected data for improving the teaching practice and evaluating student work. In general, a huge number of data have been collected for several years, and organizing data therefore becomes the problem for the staff for searching and trend analysis.
Fundamentally, there are two data sources which have been operating: the Web Submission (including old and new data systems) and the Moodle forum.

![System Overview](https://github.com/JoeFu/mseproject/blob/master/Documents/UI%20design/SystemOverview.png)

## 2. System architecture

The following picture is the architecture of the whole system:

![System Architecture](https://github.com/JoeFu/mseproject/blob/master/Documents/UI%20design/SystemArchitecture.png)

Data from the two data sources: Moodle Forum and Web Submission are imported from external files into the database. The website can therefore retrieve data to show charts on user interfaces.

## 3. Website application architecture

The following picture is the architecture of the website:

![Website Application Architecture](https://github.com/JoeFu/mseproject/blob/master/Documents/UI%20design/Website_Application_Architecture.jpg)

As soon as users perform actions on the user interface, ajax requests are proceeded by PHP methods before making queries to retrieve data from tables in database. The results, which are returned from those queries, are sent to PHP before rendering them on the UI. 

## 4. DataImporter tool architecture

The following picture is the architecture of the tool for importing data from data sources:

![DataImporter Tool Architecture](https://github.com/JoeFu/mseproject/blob/master/Documents/UI%20design/DataImporterTool_Architecture.png)

On the user interface, which is written by using Swing library, users select the data source file(Excel format for Moodle Forum and Text format for Web Submission) and then make a JSON request to Restful API to conduct a query to save data into tables of database. The Restful API module is mainly implemented by utilizing Jersey Framework while Hibernate is used to get access to database. Lastly, the database is managed by MySQL database server.

## 5. Data Query architecture

The following picture is the architecture of the Data Query module:

![Data Query module architecture](https://github.com/JoeFu/mseproject/blob/master/Documents/UI%20design/DataQuery_Architecture.png)

The architecture of Data Query module slightly shares a similarity to the architecture of Data Importing tool. Although the flows of sending requests and receiving responses of Data Query module and Data Importing tool through Rest API are identical, the technologies which were used are different. While Jersey Framework was utilized to implement Rest API, the Slim Framework was used for the Data Query module. There is a difference of usage because Data Importing tool is Java-based application, while most of codes at server side of the website are written by PHP. Another difference is that Hibernate ORM was used in Data Importing tool, while PHP Data Objects (PDO) was used in Data Query module at the data access layer.

## 6. Charts and analysis module architecture

charts and analysis module (Zeyu Lin's component) includes the following codes in the folder "Website/dashboard" [MoodleCharts.html](https://github.com/JoeFu/mseproject/blob/master/Website/dashboard/MoodleCharts.html), [WebsubmissionCharts.html](https://github.com/JoeFu/mseproject/blob/master/Website/dashboard/WebsubmissionCharts.html), [CriticalQuestions.html](https://github.com/JoeFu/mseproject/blob/master/Website/dashboard/CriticalQuestions.html), [controller.php](https://github.com/JoeFu/mseproject/blob/master/Website/dashboard/controller.php), [service_class.php](https://github.com/JoeFu/mseproject/blob/master/Website/dashboard/service_class.php)

The following picture is the architecture of the Data Query module:

![Data Query module architecture](https://github.com/JoeFu/mseproject/blob/master/Documents/UI%20design/DataQuery_Architecture.png)

The architecture of Data Query module slightly shares a similarity to the architecture of Data Importing tool. Although the flows of sending requests and receiving responses of Data Query module and Data Importing tool through Rest API are identical, the technologies which were used are different. While Jersey Framework was utilized to implement Rest API, the Slim Framework was used for the Data Query module. There is a difference of usage because Data Importing tool is Java-based application, while most of codes at server side of the website are written by PHP. Another difference is that Hibernate ORM was used in Data Importing tool, while PHP Data Objects (PDO) was used in Data Query module at the data access layer.
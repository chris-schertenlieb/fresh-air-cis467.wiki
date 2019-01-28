# Overview
Our team will develop a web application that will help users easily access and visualize air quality data in the city of Grand Rapids in a way that is relevant and meaningful to them. In addition, we will also develop one or more channels of communication to keep users informed about the latest air quality updates. The data, which is stored in an AWS Dynamo Database, is gathered from sensors placed all throughout the city by Seamless IoT.

It is important to both us and Seamless that this application has a positive effect on every part of our community. Therefore we intend to make the information available to as many users as possible, reaching out to every part of the community. This includes people who might not have access to smartphones, computer, or even to the internet.

# Languages
We were given very little direction by our corporate sponsor in regards to platforms and languages. This gives us the flexibility to use a system that we think will not only be fast, efficient, and easy to integrate, but also provide a unique challenge to the team. We plan to use Python and a variety of web-based languages to build our application. We are planning to use Python for web app setup, and data visualization. While we will use HTML, CSS, and JavaScript for content formatting, stylization, user interface development. We are choosing to use python because it is a simple and powerful language that all of us have some experience with. Additionally, our corporate sponsor at Seamless IoT has provided us with startup code also written in python. This will ensure our web app integrates nicely with existing systems once deployed. 

# Frameworks, Libraries, and APIs
We decided that Django will be the best option for the framework of our web app. We selected Django for several reasons, one of which being that it is free and has an abundance of online documentation so we can all pick it up rather easily. Django also allows easy and fast web development. This is ideal because it will allow us to visualize data very quickly. To create the actual data visualizations we decided to use the Dash Python library from Plotly. Plotly was designed to create interactive, high-quality graphs. Plotly has a substantial amount of documentation as well. We will be using the low-level API provided by Amazon DynamoDB to access our air quality data and pull it into the web app. For the visuals on our web app, we will use Bootstrap HTML/CSS library. This will help keep our web app design consistent across desktop and mobile platforms. 

# Code Repository Organization
We are planning to use GitHub to organize our code repository. The idea for the repository will be to have a master branch with existing, reviewed, functional code. Then an additional branch for each page/feature/bug fix. We will merge these branches via pull requests until all non-trivial features are complete. For the actual project, we plan to follow a Model/View/Controller structure similar to that found in many JavaScript web apps, except using python’s Django. We will have a primary directory for the site and each page view. We will also have additional apps within the project that handle different aspects of the project such as the data visualization, dashboard feed, and email/text notifications. These apps will be imported into the main site and used inside on various web pages. See project structure output below.

![](https://github.com/chris-schertenlieb/fresh-air-cis467/blob/master/1.PNG)

# Preliminary Database Structure
We will likely end up using two databases. The primary one is the AWS Dynamo Database which will contain all collected air quality data. We will use this database provided by Seamless IoT to pull the air quality statistics into our web app. Additionally, we will also be using a SQL database to store lists of people enrolled in our text/email alerts, and any additional user data we may need to collect as the project evolves. 

The dynamoDB database that Seamless provided has three tables, one of which is currently not being used.

* This table contains most of the air quality data that we will be using for our reports:

        **ost_data(dev_id, time, o3, pm10Average, pm1Average, pm25, pm25Average, pm25Count, pm25Max, pm25Min, pmStatus, port, specHumid, specO3Count, specO3max, specO3min, specStatus, specTemp)**
* This table contains information from a different type of sensor that most likely will not be used in the overall plan:

        **simms_data(dev_id, time, co, humidit, no2, no2_o3, o3, pm25, so2, status, temperature, vin)**

The SQL database will likely only have one table to begin with for the email alerts. As we implement text alerts, we may change this table to add the text information, or we will add a new table for them. It will be more clear which option is better once the email alerts have been implemented.

# System Organization
Users will access our web application through a web browser on either their desktop or mobile device. Each person will then have access to the air quality data through graphical displays on the web app. We will get this data through a series of GET and POST calls from the API that allows communication between the Amazon DynamoDB and our web app. The DynamoDB is populated by various air quality sensors placed around the city of Grand Rapids by the Seamless IoT team. When the sensors achieve network connection then the data collected and stored remotely is pushed directly into the DynamoDB. We will be using hypertext transfer protocols to develop our web app. The web app will be handling the data noise reduction as well as the SMS/Email alerts. 

![](https://github.com/chris-schertenlieb/fresh-air-cis467/blob/master/2.PNG)

# Development 
We decided the best place to do our python development is in the IDE Pycharm created by JetBrains. Pycharm has features such as autocomplete, code analysis, and debugging tools which will help to optimize the coding process while improving our code quality. We will host and test our web app locally on our personal computers during development. However, once our project is complete we will hand our code off to Seamless IoT so they can host it on whichever platform they best see fit. We will push our code to GitHub consistently to aid our development and assist with our testing. 

# Non-Trivial Requirements
Below is a list of the features that our team has decided are essential to the project. Implementing these features will be a priority to the team, as they provide the basic functionality we believe the project should have. 

## Management and analyzation of sensor collected air quality data
The proper management and analyzation of the data collected is a key requirement for the rest of our features to be functional and for the information provided to be accurate, and therefore useful to the users of the platform. As it has been mentioned previously, the raw data collected by the sensors is stored in an AWS Dynamo Database. This data is currently coming in inconsistently, and somewhat inaccurately, which is something that Seamless IoT is working on at the moment and we should see an improvement on soon. 
The data from the database will be queried directly from our web application, where it will be cleaned and processed using Python before being graphically displayed. Based on our experience we don’t think that this processing will be too heavy on the front-end of our application, however it is possible that it will slow down the application significantly. In this case, we have a back-up plan, which is pre-processing the data on the back-end and feeding clean, processed data to our front-end application.

## Web application
Once the data is processed, we must display it in a way that’s meaningful to the users. This is where our web application comes into place. Our website will not only be the face of this project, but it will also be the way most users interact with our platform. It is important that the site we create displays all the features in a simple and clear manner so that it’s easy for all users to interact with and make use of the resources. 
In order to achieve success in our plan of reaching out to all parts of the community, we also must implement the site with compatibility in mind. This is why the website will be optimized to work with web browsers on both desktops and mobile devices. This will be achieved by using Django, a Python framework, to develop the site, along with HTML, CSS and JavaScript.
Lastly, we will use the Dash Python library from Plotly to show our data in a user-friendly way. This will help us build heat maps, graphs, and other graphical data representations that we think will help users understand the provided data.

## Updates feed for dashboard display in clinics
In order to reach certain people of the community that might not have internet access, Seamless IoT proposed a solution that would allow these users to have access to the latest air quality updates. It consists of an air quality updates feed that can be displayed on screens located in the Mercy Hospital clinics. Although we are still waiting on confirmation from Mercy about how what these displays run, we are planning on building an RSS feed, as it’s a highly compatible standard across the web, delivering information in an easily readable format.

## Email alerts
While navigating the website, users will have the option of signing up for email notifications. They will be able to sign up for daily email updates on the air quality of the area they live in and/or emergency email notifications in case of outstanding low air quality. Emails will be sent via our web application, which will gather the necessary information from both the SQL Database, which will hold the users that are signed up for these notifications, and the Dynamo Database, from which the air quality data will be extracted.

# Extra Requirements
Apart from our non-trivial requirements, we have come up with a list of features that we would like to implement but that are not utterly necessary to the completion of the project. This extra features further extend the capabilities of our platform and would be built upon our non-trivial features.

## Educational section with guides on air quality effects
Including an education section in our website that contains guides explaining the meaning of air quality measurements and its effect on people’s health, could make our website a one-stop resource for all air quality related matters. For this feature we would most likely work directly with Mercy Health, who could provide us with guides.

## CSV data downloads for citizen scientists
The data that our platform will handle could have many potential uses outside of our web application, and therefore it should be available to download on a format that is easy to work with. This is why we will try to have air quality data downloads available in CSV format in our site. This will allow anyone that is interested in this data to download it without having to manually query the database. We have chosen the CSV format because it is easily user readable but it also can be used in a wide array of scientific software.

## Text alerts
The purpose of this feature is for users to have the option of receiving air quality updates and notifications directly through SMS. This way, users can choose if they want to get email notifications, text notifications, or both, depending on their individual needs and resources.
Text notifications can be set up through SMS APIs, such as TextBelt. Although the team is exploring the different options, we are prioritizing our non-trivial requirements and have not yet decided on one.

## Spanish translation of website 
In our effort to reach as many potential users in the community as possible, we believe that making the website available in Spanish will open our doors to many people. This feature would simply consist of a button, located somewhere in the website that is easy enough to spot right away, that would instantly translate the page to Spanish.

# Wireframes
Since we’re trying to make this data as accessible as possible, it makes the most sense to create a website/web app that is accessible to the public. As such, the format of the site is very horizontal - making it easy to navigate from one topic or feature to the next. This also means that the structure of the site can be easily modified and grouped in the future if the project is developed further.

![](https://github.com/chris-schertenlieb/fresh-air-cis467/blob/master/3.PNG)

# Division of labor
**Chris Schertenlieb - Front End Developer**

Responsible for the setup of the front end application. Responsible for ensuring that all web-based technologies are functional and compatible and that the website displays in a usable manner and promotes a good user experience. 

**Tressa Groelsma - Back End Developer**

Responsible for managing the data that is sent through the sensors. She will make sure that the data can be received, cleaned, and processed, and can be used on the website, as well as make sure that it can be used for the consolidation and visualization.

**Javier Ramirez - Data Consolidation/Visualization**

Responsible for implementing all data visualization code. He will use the mentioned Python library to show the processed data in a readable and user-friendly manner. This will include heat maps, charts, and graphs, with which users will be able to interact.

**Megan Thomas - Full Stack Developer**

Responsible for implementing several features such as the SMS/Email notifications. She will also work as more of a floater, meaning if someone is having a difficult week or needs any sort of assistance on their section she will work with them. If no one needs any assistance that sprint she will work on some of the supplemental features. 

# Test Plan 
The nature of this project has us working on numerous different things with the air quality data that we will receive that ultimately need to make their way to the website. This means that the website code is going to be the most important thing the team members will need to keep an eye on as the project moves forward, and will be the main thing in GitHub to work on.
Throughout the project we will need to slowly integrate things into the website. As an example, displaying the current air quality data on the website will need to start by just displaying a number on the website that it pulls from the table. Then the website will need to be able to pull from that information regularly as it continues to update. Essentially, the data will be worked on separately, but as it is being worked on it will be updating the website as well. In a project with regularly upgrading data, we will need to test these functions on the website every time we hit a milestone with them to ensure they will work as intended.

# Deliverables and Milestones

**With each sprint after the first, we will have a better idea of what work we will be getting done based on the work in the previous sprints. For instance, in sprint 1 we aim to determine what software we can use to display our information at clinics, but that is not followed up on in the later sprints because it is dependant on what we find out.**

## Sprint 1 
* Have a barebones website that can display some fake numbers.
* Determine what software we could use to display at clinics and find the feasibility of getting our information to that software.
* Perform data reduction techniques on the data that we have already been provided to see what would be most effective.
* Begin building python analysis of data.
* Research what air quality levels would be poor enough to send email/text notifications.
* Display sample graph on website.

## Sprint 2
* Get the data we have been provided to display on the website as is.
* Begin making the website mobile compatible.
* Start putting together heat maps from the information we can get from Mercy.
* Set up email alerts with some sample emails.

## Sprint 3
* Refine the website visually to display all the information on both desktop and mobile well for users.
* Test the website on multiple different browsers and phones.
* Begin applying data cleaning techniques to information coming in regularly. (If no information like this is available from Seamless yet, split up the data we currently have to simulate it.)
* Start using the air quality data available to make air quality maps of the city.

## Sprint 4
* Start sending constant air quality data to the website to update real-time.
* Get the map information to display on the website.
* Send email/text notifications to sample emails according to what is being displayed on the website.
* Set up other graphs and tables to display the data on the website for users to see.

## Sprint 5
**If things have gone well, this is the sprint where we can start working on the extra requirements. However, we will also be refining the things that have already been done.**
* Begin a Spanish translation for the website.
* Put together a list of outside sources users can go to in order to learn more about air quality.
* Continue working on integrating real-time data and maps into the website.

## Sprint 6
* Integrate text alerts.
* Allow a CSV data download for any citizens who want to examine the data.
* Put an educational page on the website with basic information and outside links for further research.
* Polish up any remaining issues on the website for presenting.

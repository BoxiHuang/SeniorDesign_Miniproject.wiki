# Boston University College of Engineering
# EC463 Fall 2018 Mini-Project Report

Team Member: Jon-Michael Washington, Boxi Huang

### Mini-Project Objective:
○ Practice Cloud Services

○ Practice basic service APIs (e.g., login)

○ Practice Database basic skills

○ Simulate service

■ Efficiency and productivity: So you can develop your SW with APIs while
your colleagues are working to complete their parts

■ System Design: Define expected behavior with unit tests to ensure
components can can be done independently with high quality.

## HOW TO RUN SOFTWARE: 
In order to run our web application for mini-project, please go to the master branch of this repository and download the entire folder. Extract the .zip file so the program can be run later. Open cmd/terminal and move the current directory (Ex: cd desktop) to where the newly extracted file located. Input the following code to access the project folder. This guide is conducted under the assumption that local user already have pip installed. If not, please go to https://pypi.org/project/pip/ in order to download pip.

source venv/bin/activate 

(starts virtual environment)

***


pip install -r requirements.txt 

(downloads dependencies, requires pip to be installed)

***

flask run

(trigger code for starting the program)

***


Access localhost in browser and user will be taken to login page. If hit register and create account, user will be redirected to login page. Once logged in, user will be taken to a page where you can select a current sensor to view data or create a new sensor. For the purpose of this project, our team prepares a page to go to localhost/edit-data ,where user can input new sensor data. Try out localhost/logout will log the user out.

### ALTERNATIVELY: 

Login with a username we created and data we have already entered for that user: testUser password: password
 
Only one sensor available with data pre-entered for you to view.

### Software Design Process Report:

Project Components: Python Flask -- SQLAlchemy -- AWS Lambda -- Plotly -- WebPage Design(HTML) 

Project programming language: Python

Our team decided to approach this project by designing a web application that fulfills the requirements of user authentication, scalable cloud service, backend database design as well as data plotting. After the first meeting, Jon agreed to take responsibility of front end design as well as SQLAlchemy implementation in Flask framework. Boris also agrees on helping out with SQLAlchemy design and mostly focus on implementation of AWS Lambda and Plotly. We developed our web using MVC model, which we tried to test the functionality of the database in the first sprint(Input, Output functionality). In the first sprint, Jon designed the backend database and integrated it with the front end web page design to fulfill the requirements of user authentication. After designing and testing the database, Boris began the second sprint to register for AWS credentials and learned how to scale the project using amazon web cloud service. Later, Boris registered for plotly credentials to plot the sensor data with respect to time. In the end, Jon integrated all the component together and configure. Last but no least, Jon and Boris conduct testing of the project program to check the functionalities of the web application.



### Project Individual Contribution

Jon: Front-end Design, Database Design and Implementation, Integration of project component

Boris: AWS Cloud services, Plotly plotting service




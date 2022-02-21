1. <a href="#intro">Introduction</a>
1. <a href="#overall">Overall product characteristics</a>
3. <a href="#sysReqs">System requirements</a>
4. <a href="#design">UML Diagrams

<a name="intro" />

## 1 Introduction
Provided in this section is an overview of the requirements document. Additionally, terms used throughout the document are defined here. 

### 1.1 Purpose
This documents is intended to provide complete description of the Employee Assignment System (EAS) software. Each section, overall product characteristics and specific requirements, presents more in-depth information about the EAS software. Limitations and constrains regarding the software are also provided in the document as well as a disclaimer and UML diagrams. 

### 1.2 Terms and descriptions
![](https://i.imgur.com/cBqNujR.png)

### 1.3 Disclaimer
The [How it works](https://github.com/ggkfox/Employee-Assignment-Software/wiki/How-It-Works) page provides a walk-through of the algorithm used. This walk-through assumes that the algorithm has been used before and that the database is populated. However, if the client is new and has not yet ran the algorithm, then the database is completely empty; as a result, a different approach will be taken. The algorithm will assign employees a position by taking the first employee, assigning that employee a position, and move down to the next employee until all positions are filled.

<a name="overall" />

## 2 Overall product characteristics
Found in this section is an outline of the entire software. A visual representation of the communication between the software and external systems is provided. Moreover, software constrains are presented and users are defined.

### 2.1 Product View
The EAS software will be implemented as a web application. The point of the application is to generate schedules for the user and, if needed, allow the user to make certain changes to their schedule. 

In order for the application to work, there must be communication between the application and the server and between the server and the database. Data used will be stored in the database and accessed by the server. The application will provide functionality to the user and communication to the server. The sever, in turn, will communicate to and from the database to manipulate the data. 
![](https://i.imgur.com/IUy1o6T.png)
###### Diagram 1- Communication 


### 2.2 Product functions

Once the user has signed up and is signed in, they should be able to create schedules for their workers. Input will be extracted from a spreadsheet (.xlsx file) provided by the user. The algorithm will then use the spreadsheet file to determine each employee's placement. The user will be able to add rotations and rotations as necessary to meet their scheduling needs, remove the employees from the database, and hide schedules.

### 2.3 Users

There will only be one type of user, the employer; the users will be able to generate schedules. Additionally, options to clear spots, add rotations, and add employees will be available to the user. The user will be responsible for providing a spreadsheet to generate schedules.

### 2.4 Constraints

The web application is limited to certain constraints.<br />
* Internet access must be available in order to allow communication between the application, the server, and the database.
* The user must have a valid account and be logged in to access the application.<br />
* The spreadsheet file must be an Excel Microsoft Office Open XML Format Spreadsheet file (.xlsx).<br />
* All fields, id, first name, and last name, must be provided.

<a name="sysReqs" />

## 3 Specific requirements
Found in this section is a full description of each system requirement. A comprehensive description of all features and the software as whole are provided.

### 3.1 User interface
A first-time user will be presented with the home page (Figure-1) and will have two button options: one to login (Figure-2) and one to signup (Figure-3).

![Homescreen](https://i.imgur.com/SHlh0OH.jpg)
###### Figure 1-Home page 
![Login](https://i.imgur.com/1dndbMA.jpg)
###### Figure 2-Login
![Signup](https://i.imgur.com/J0KcHiL.jpg)
###### Figure 3-Signup

If the user is not a first time user then they will have a third option, "App" which will redirect them to another page that has the Employee Assignment Application. There they will be able to add rotations, remove employees, generate a schedule, and import an excel file to add employees see Figure-4. 

![app](https://i.imgur.com/SekMHTj.png)
###### Figure 4-Application

### 3.2 Functional requirements

#### 3.2.1 Functional requirement 1

**ID: FR1**<br/>
TITLE: User registration<br/>
DESC: Given that the web application is available, the perspective user should be able to sign up by clicking the "Sign up" button.
<br />In order to signup:<br/>
* The user must provide an e-mail address.
* The user must provide a username.
* The user must provide a password.
<br/>Once registered, the user shall be redirected to the about page.
<br/>RAT: Given that the user wishes to use the web application
#### 3.2.2 Functional requirement 2

**ID: FR2**<br/>
TITLE: Registration verification - username<br/>
DESC: Given that the user provided a username, the username must be verified to be no more than 20 characters in length; the user shall not be able to include more characters. If the field is left empty, the user shall not be able to register and a message shall be displayed. <br/>
RAT: Given that the user wishes to register. <br/>
DEP: FR1
#### 3.2.3 Functional requirement 3

**ID: FR3**<br/>
TITLE: Registration verification - e-mail<br/>
DESC: Given that the user provided an e-mail address.<br/>
The e-mail address:<br/>
* Shall be verified to be of the correct format.
* Shall no be the same as that other registered users.
* Shall be filled out.
<br/>If any of these conditions are not met, then a message shall be displayed and the user shall not be able to register.<br/>
RAT: Given that the user wishes to register.<br/>
DEP: FR1
#### 3.2.4 Functional requirement 4

**ID: FR4**<br/>
TITLE: Registration verification - password<br/>
DESC: Given that the user is attempting to register, the user must fill out the password field. If the field is left empty, the user shall not be able to register and a message shall be displayed.<br/>
RAT: Given that the user wishes to register.<br/>
DEP: FR1
#### 3.2.5 Functional requirement 5

**ID: FR5**<br/>
TITLE: Automatic login<br/>
DESC: Given that the user has successfully registered, the user shall be logged in automatically and redirected to the about page.<br/>
RAT: To eliminate the redundancy of logging in right after signing up.<br/>
DEP: FR1
#### 3.2.6 Functional requirement 6

**ID: FR6**<br/>
TITLE: User login <br/>
DESC: Given that the user has already registered, the user shall be able to login. <br/> 
To login the user:<br/>
* Must provide an e-mail address
* Must provide a password
<br/>Once logging in, the user shall be redirected to the about page.
<br/>RAT: Given that the user wishes to login. <br/>
DEP: FR1
#### 3.2.7 Functional requirement 7

**ID: FR7**<br/>
TITLE: Authentication <br/>
DESC: If the user attempts to login but provides an incorrect e-mail or password, the user shall be prompted with an error message and shall not be able to login. <br/>
RAT: Given that the user did not provide the correct email and/or password or is not authorized to login. <br/>
DEP: FR6
#### 3.2.8 Functional requirement 8

**ID: FR8**<br />
TITLE: Upload a file<br />
DESC: If the users wish to add employees for a schedule generation, they must click the "Upload a File" button which shall display the upload file window.<br />
RAT: The user wishes to add employees.
#### 3.2.9 Functional requirement 9

**ID: FR9**<br/>
TITLE: Choose file<br/>
DESC: If the user wishes to upload a file, the user must: click the "choose file" button, select the desired file, and click the "upload" button. <br/>
RAT: Given that the user wishes to upload a file.<br/>
DEP: FR8
#### 3.2.10 Functional requirement 10

**ID: FR10**<br />
TITLE: File verification<br />
DESC: In order for a file to be uploaded it must have the correct file extension. The file extension must be .xlsx; if it is not, the user shall not be able to upload the file and a message shall be displayed.<br/>
RAT: Given that the user wishes to upload a file.<br/>
DEP: FR9
#### 3.2.11 Functional requirement 11

**ID: FR11**<br />
Title: Add rotations<br />
DESC: Before the users can generate a schedule, they shall first insert rotations by clicking the "Add Rotation" button and clicking clicking the "Save changes" button. If rotations are not sufficient, the user must have the option to add rotations as needed Additionally, the user can edit the name of each rotation by typing the name in the rotation name field box.<br />
RAT: The user wishes to add more rotations.<br />
DEP: FR9
#### 3.2.12 Functional requirement 12

**ID: FR12**<br />
Title: Add stations<br />
DESC: If the users wish to add stations to a given rotation they can do so by clicking the "+" button within the Add rotation window. The user can also edit the name of each station by typing the name in the station name field box.<br />
RAT: The user wishes to add more stations<br/>
DEP: FR11
#### 3.2.13 Functional requirement 13

**ID: FR13**<br />
Title: Delete stations<br />
DESC: If the users wish to delete stations on a given rotation they can do so by clicking the "-" button within the Add rotation window.<br />
RAT: The user wishes to delete certain stations<br/>
DEP: FR11
#### 3.2.14 Functional requirement 14

**ID: FR14**<br />
Title: Generate schedule<br />
Desc: Once the spreadsheet has been uploaded, the user can click the "Generate Schedule" button. By doing so, the algorithm will take input from the file and produce placements for each employee. More details on this can be found [here](https://github.com/ggkfox/Employee-Assignment-Software/wiki/How-It-Works). <br />
RAT: In order to produce placements for each employee <br />
DEP: FR8, FR9, FR10, FR11
#### 3.2.15 Functional requirement 15

**ID: FR15**<br />
Title: Delete<br />
DESC: If the user wishes to hide a schedule, the user should do so by clicking the red "x" next to the desired schedule.<br />
RAT: The user wishes to hide a schedule.<br />
DEP: FR14
#### 3.2.16 Functional requirement 16

**ID: FR16**<br />
Title: Remove employees<br />
DESC: If the user wishes to clear all employees from the database, the user should click "Remove Employees." If successful, a message must be displayed.<br />
RAT: In order to clear the database of all employees.<br />
DEP: FR14

### 3.3 Non-functional requirements

#### 3.3.1 Non-functional requirement 1

**ID: NFR1**<br />
Title: Security<br />
DESC: In order to control what users can access, we have middleware installed to ensure that the authorized users only have access to pages and data that they have the rights to see. Users can send get and post requests to any page in the application, but they must only be able to access their own data (if logged in) or they shall encounter an error if they do not have sufficient privileges.<br />
#### 3.3.2 Non-functional requirement 2

**ID: NFR2**<br />
Title: Usability<br />
DESC: To ensure usability, the application must be intuitive for all users. All buttons must be self explanatory as to what they do and all pages must include a "need help?" link for users who need help using the application.<br />
RAR: In order to ensure ease-of-use of the application.<br />

<a name="design" />

## 4 UML Diagram

### Use Case Diagram

![](https://i.imgur.com/oSmgDnX.png)

### Sequence Diagram

![](https://i.imgur.com/5hm8dPq.png)
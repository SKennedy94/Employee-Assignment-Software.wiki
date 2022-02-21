1. <a href="#UsingTheApplication">Using the Application (Users)</a>
1. <a href="#purpose">Running the Application (Developers)</a>

<a name="UsingTheApplication" />

## Using the Application (Users)

**STEP 1:** Set up an EAS Account at https://empas.herokuapp.com/ Once verified and logged in, you will be sent to the App page.
 
![](https://i.imgur.com/v8h8hCe.png)

**STEP 2:** Begin by creating an excel sheet for your Employees like so;

![](https://i.imgur.com/mTuuHpO.png)

Save the document as an .xlsx file.

![](https://i.imgur.com/9bLNISM.png)

**STEP 3:** Upload your .xlsx file by clicking on the blue upload a file button,

![](https://i.imgur.com/IRFkv0o.png)

Then click the upload button.

![](https://i.imgur.com/G4hb4sn.png)

**STEP 4:** After uploading your schedule, you will be sent back to the App screen.

![](https://i.imgur.com/v8h8hCe.png)

Click on the yellow add rotation button to add a rotation.

![](https://i.imgur.com/275mcl0.png)

Once complete, click save changes

![](https://i.imgur.com/vtWSpMt.png)

or the red Remove Employees button to remove all employees from the database.

![](https://i.imgur.com/gqSQZTm.png)

**STEP 5:** Click the green Generate Schedule button to generate a schedule for your employees.

![](https://i.imgur.com/PcTgcgG.png)

You're done! Feel free to make as many schedules as you'd like!

![](https://i.imgur.com/ms4hG2w.png)

## Running the Application (Developers)

Since many people are using different operating systems, these instructions will be on how to run the application in the Cloud9 IDE in order to mitigate installation problems as well as to maintain consistency. Cloud9 is a web-based, Ubuntu-based, integrated development environment. It is very easy to set up and share your projects.

**STEP 1:** Set up a Cloud9 account at https://c9.io/. Once verified and logged in, you will be sent to this screen:

![](https://github.com/AbhishekNose/images/blob/master/ETS/wiki/c90.PNG)

**STEP 2:** Click on "Create a new workspace." You will be sent to the screen below. Fill out the workspace name, select "Node.js" under the "Choose a template" section, and then insert the GitHub clone link.

![](https://github.com/AbhishekNose/images/blob/master/ETS/wiki/c91.PNG)

**STEP 3:** Select "Create a workspace" and wait for your workspace to load. Once it has loaded, you will see the below page. Welcome to our application!

![](https://github.com/AbhishekNose/images/blob/master/ETS/wiki/c92.PNG)

**STEP 4:** There are a few things we must do before we can run this application. The first thing we will do is install MongoDB. Go back a previous directory via "cd .." Then type "sudo apt-get install -y mongodb-org" and then wait for the process to finish.

![](https://github.com/AbhishekNose/images/blob/master/ETS/wiki/c93.PNG)

**STEP 5:** Once the process has finished, execute the following commands in the exact order.

* mkdir data
* echo 'mongod --bind_ip=$IP --dbpath=data --nojournal --rest "$@"' > mongod
* chmod a+x mongod

Typing "ls" will result in the following contents:

![](https://github.com/AbhishekNose/images/blob/master/ETS/wiki/c94.PNG)

**STEP 6:** Type "./mongod" in order to start MongoDB. This process must always be running in the background in order for the application to work. If something goes wrong and this command is not working or exits, run "./mongod --repair" and then run "./mongod" again.

![](https://github.com/AbhishekNose/images/blob/master/ETS/wiki/c95.PNG)

**STEP 7:** Test to ensure that MongoDB is actually working. Open up a new terminal (don't exit the terminal that mongod is running in) and then type "mongo" and if you see a console, congratulations. You followed the instructions!

![](https://github.com/AbhishekNose/images/blob/master/ETS/wiki/c96.PNG)

You can exit this console if you want. Hold "Ctrl + c" to exit.

**STEP 8:** Go back into the workspace directory via "cd workspace" and then run "npm install" in order to install all dependencies and packages that are necessary to get our project to run.

![](https://github.com/AbhishekNose/images/blob/master/ETS/wiki/c97.PNG)

**STEP 9:** Cloud9 ships with version 6 of Node.js at the time of writing this. We want to use Node.js version 8. We will use the Node Version Manager (NVM) to help us with this. Type "nvm install 8" to install the latest version 8 of Node.js. You can type "node -v" to check what version of Node.js you are running. For this application, version 8.x.x will be preferred.

![](https://github.com/AbhishekNose/images/blob/master/ETS/wiki/c98.PNG)

Sometimes Cloud9 will default to version 6 if you logout. You can switch back to version 8 via the "nvm use 8" command.

**STEP 10:** Our setup is now complete! Now how do we run this thing? Type "node server.js" to start our server.

![](https://github.com/AbhishekNose/images/blob/master/ETS/wiki/c99.PNG)

This server must always be running in order to view our application. 

**STEP 11:** To view the running application, click "Preview" and then "Preview Running Application."

![](https://github.com/AbhishekNose/images/blob/master/ETS/wiki/c910.PNG)

**STEP 12:** A new tab will have opened up, click "Open the App" and feel free to copy the link in the url and open it up in a separate browser tab. The C9 tab is a bit small.

![](https://github.com/AbhishekNose/images/blob/master/ETS/wiki/c911.PNG)

**STEP 13:** Explore our application! You have everything set up now. For future reference, if you exit Cloud9 and come back to the application, you will perform the following steps:

      1. Check the version of Node.js via the "node -v" command. If it is anything other than 8, use "nvm use 8" command.
      2. Make sure the MongoDB server is running. If it is not, type "./mongod" and it will start. If you are getting an error, "./mongod --repair" and then "./mongod" should do the trick.
      3. Run "node server.js" to start the server and then "Preview" --> "Preview Running Application."


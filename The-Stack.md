## FRONT-END: CSS3, HTML5 / Embedded JavaScript (EJS), & JavaScript

![](https://i.pinimg.com/originals/68/38/43/683843d451f6eabfa2eb14f6d50a9b7a.jpg)

We are using the industry standard of HTML / CSS / JavaScript. HTML is our skeleton, CSS is our skin, and JavaScript is our muscle. However, we technically don't use any file with a ".html" extension. Rather, we are using Embedded JavaScript (.ejs) which allows us to create dynamic HTML pages. In other words, we can implement JavaScript code into our HTML code. Here is a small example of what we can do:

![](https://github.com/AbhishekNose/images/blob/master/ETS/wiki/c001.PNG)

## FRONT-END: Bootstrap and jQuery

![](https://content-static.upwork.com/blog/uploads/sites/3/2016/07/18070451/bootstraplogo.png)

Bootstrap is our primary front-end framework. We utilize several built in features (such as navbar, carousel, and modal) to avoid reinventing the wheel and creating components from scratch.

![](https://logoeps.com/wp-content/uploads/2011/08/jquery-logo.jpg)

We are using jQuery to handle animations and click events so that we don't have to write so much JavaScript code.

## BACK-END: MongoDB, Express.js, Node.js (MEN Stack)

![](https://trainingprdcdnendpoint.azureedge.net/Images/nodejs-520.jpg)

MongoDB is our database. We chose it because it is typically used with Node.js and Express.js so we knew we would have plenty of tutorials to refer to. 

Node.js is our server technology that allows us to use JavaScript to write the back-end. We chose Node.js because most of the group was only familiar with 1 language and we wanted to limit the number of technologies that we had to learn. Since we are already using JavaScript for the front-end, why not also use it for the back-end? We figured that since HTML and CSS were so easy to learn that the only real challenge would be to learn JavaScript. 

Express.js is our framework. The best part (which is debatable) about Express.js is that it is a minimalist framework. It does virtually nothing for you (no hand-holding) so you are more likely to understand how your code is functioning under the hood. It is a great first framework for those trying to get into web development.

## IDE: Cloud9

![](https://static.c9.io/nc-3.1.3849-aadaa401-wf/static/plugins/c9.profile/static/images/cloud9-logo.svg)

Cloud9 is a cloud-based, Ubuntu-based integrated development environment. It was an integral part of our development process. All 5 of us were using different operating systems and we wanted consistency across all aspects of development. Plus, we didn't want to have to troubleshoot installations of the various technologies and versions on 5 different operating systems. We know that if something works on Josh's Cloud9 workspace, then it will work on Seamus' Cloud9 workspace. And if something is not working, Josh and Seamus can each invite Ab to their workspaces to troubleshoot the issue. 

# TOOLS: Nodemon, NPM, Bower

![](https://camo.githubusercontent.com/fd1ea21338ceeef34920e44e97d099f3c47a78c3/687474703a2f2f6e6f64656d6f6e2e696f2f6e6f64656d6f6e2e737667)

In order to run a Node.js application, we will typically type "node server.js" to start the server and then open up the application in a tab. However, let's say that we make a change to a file and we want to see the change in the browser. We would have to "ctrl+c" to exit the server and then restart the server via the "node server.js" command. When we are making frequent changes, we might have to do this step over a thousand times which wastes a lot of time. Nodemon helps save us time by automatically restarting the server for us every time we make a change to our file. It is watching for any changes we make in the project directory and as soon as we save a file, the server is restarted automatically.

![](https://dn-coding-net-production-pp.qbox.me/61c6a289-077f-4ebd-82b9-242bd6ae1a8c.jpg)

NPM stands for "Node Package Manager." Bower and NPM are both package managers. In order to download and install packages for our application, we use NPM and Bower. We used Bower to install Bootstrap and jQuery while NPM is used to install dependencies that our application needs in order to function. All packages installed through NPM can be examined in the package.json file.

## TOOLS: Gulp.js

![](https://raw.githubusercontent.com/gulpjs/artwork/master/gulp-2x.png)

Gulp can be used for a variety of tasks. For this project, we are using Gulp for the same reason that we are using Nodemon: to save time. Nodemon restarts our server so we don't have to manually restart it ourselves. As soon as Nodemon restarts the server, Gulp will auto-refresh the browser so that we don't have to do it manually. It is a highly convenient tool that allows us to see all of our changes live.



## VERSION CONTROL: Git & GitHub

![](https://i.ytimg.com/vi/FQsBmnZvBdc/maxresdefault.jpg)

We are using Git as our version control software and GitHub to host our repository and manage each other's code (e.g. resolving merge conflicts with a better  GUI).
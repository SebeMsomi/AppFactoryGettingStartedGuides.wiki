# Overview
An overview of what makes the Express web framework special. I'll outline the main features, and some of the main building blocks of an Express application.
# Introducing Node
## What is Node.js?
* Node.js is an open source server environment
* Node.js is free
* Node.js runs on various platforms (Windows, Linux, Unix, Mac OS X, etc.)
* Node.js uses JavaScript on the server
* Node.js can generate dynamic page content
* Node.js can create, open, read, write, delete, and close files on the server
* Node.js can collect form data
* Node.js can add, delete, modify data in your database
## Node.js Get Started
### Download Node.js
The official Node.js website has installation instructions for Node.js: https://nodejs.org
<br>

Create a Node.js file named "myfirst.js", and add the following code:<br>
`var http = require('http');<br>

http.createServer(function (req, res) {<br>
  res.writeHead(200, {'Content-Type': 'text/html'});<br>
  res.end('Hello World!');<br>
}).listen(8080);`
<br>

Save the file on your computer: C:\Users\Your Name\myfirst.js
### Command Line Interface
Node.js files must be initiated in the "Command Line Interface" program of your computer.<br>
Navigate to the folder that contains the file "myfirst.js", the command line interface window should look something like this:<br>
C:\Users\Your Name>_
Welcome to the I-2018 wiki!

![](https://github.com/nuvention-web/I-Front-2018/blob/master/src/assets/img/PerfArchi.003.png)

For a mobile application, describe the environment needed, e.g. a web browser supporting html 5; or that you are building a native objective C app for the iPhone; or in the web case which browsers frameworks like jQuery or AngularJS are being targeted
-> Angular2.


Will data be stored on the client? For example, in the mobile case, is data stored offline.   What format will it be stored in?
-> No. Since we are an web-app all data will be stored in the server side. The user would be able to access them through oAuth login.


What is the expectation around client/server communication? Is it simply http accessing server generated web pages?  Is it an AJAX style application where a more sophisticated protocol is used from JavaScript to the server, REST? 
-> The webpages will be served by Angular, powered by NodeJS. The data will be processed through another server powered by Flask. All communications will be made in RESTful style.


For the logic tier of your application, what language or framework is it using (e.g. JavaScript, PHP, Ruby on rails, Java, Python, ASP, Firebase)
-> Python


How is data being stored for your application? A relational database like MYSQL? The file system?   A “NOSQL” system like mongo dB or firebase?  Where are the files of your application stored/hosted if a web site?
-> The data are going to be stored in SQLite, an in-server file that serves as a database. The files will be hosted in AWS.

If you intend to integrate with Facebook, you will use the Facebook API set.   For maps you may use google or Microsoft maps.   If you have payments you may use the PayPal API’s, etc.   Are there particular web services you will need to integrate with?
-> Not in particular. Or at least not now.

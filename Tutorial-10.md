Name: Nageswara Rao Nandigam

Class ID- 61

Lab 9

Advance software Engineering

***
**Question 1: Create REST services for CRUD operation in MongoDB. Use this REST services and create Web Application which should have following features: 1) User can sign up or login 2) After signup/login, in next page display all the users and details of user 3) Provide options for update or delete user data.**

***
**Answer:**

** Registration Page where user can enter his/her first name, last name, email-ID, Password.**

***
**Registration Page**

![](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%2010/Documentation/reg.png)
***
**Filled Registration page where user has given his/her details.**

***
**Filled Details**

![](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%2010/Documentation/reg_entry.png)
***
**The details entered by user is reflected in MongoDB.**

***
**Entry in MongoDB**

![](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%2010/Documentation/mongo.PNG)
***
**Similarly, if user enters different details many times, MongoDB will appear like this:**

***
**MongoDB with details**

![](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%2010/Documentation/mul_entry.PNG)

***
**Login page:**

![](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%2010/Documentation/login.png)
***
**Login_validation: It will make validation against mongodb documents**

![](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%2010/Documentation/log_val.png)
***
**Now, if user clicks on Login, User will be navigated to the CRUD Page.**
***
**User can see his details which are getting from mongodb**

![](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%2010/Documentation/home.png)
***
**User can update the details **

![](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%2010/Documentation/update.png)
***
**Now, user will be able to see that entry updated from MongoDB. **

***
![](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%2010/Documentation/view.png)

![](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%2010/Documentation/update_mongo.PNG)
***
**Question 2: Deploy your application on to Amazon instance and share the URL.**

***
**AWS Result: Tomcat**

![](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%2010/Documentation/tomcat.png)
***
**Link:**

![](http://sample-env.gksq6ydtvi.us-west-2.elasticbeanstalk.com/signin.html)

**AWS Result:Node.js**

![](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%2010/Documentation/nodejs.png)
***
It is failed due to incompatibility version of AWS provided Node.JS version vs project built node.js version

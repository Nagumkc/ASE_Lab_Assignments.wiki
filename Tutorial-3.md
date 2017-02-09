Name: Nageswara Rao Nandigam

Class ID- 61

Lab 3

Advance software Engineering

***
Question 1: 	OAuth Login & Registration
Create Login to your application using Social login by using any of the OAuth 2.0 Service from Social Networking Service Providers like (Facebook, Google, LinkedIn, Yahoo, Twitter, Instagram, etc.)

***
**Answer:** Login with Google account oauth 2.0 or facebook oauth 2.0

**Login page:**
![Login](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/Login%20page.png)

***

**User didn't enter password**

_Login page with missing info_
![login_v1](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/Login%20v1.png)

***

_User entered wrong credentials_
![login_v2](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/login%20v2.png)

***

_Requesting to enter google account details_
![g_login](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/google%20login.png)

***

_Requesting for permission from user to login from Google account._
![google_allow](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/google_signin.png)

***

_Requesting to enter facebook account details_
![fb_login](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/facebook_login.png)

***

_Requesting for permission from user to login from facebook account._
![fb_allow](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/facebook_auth.png)

***
**Question2:** Client Side Mash Up
Create a Mashup application using at least Two Web Services (refer to the web services from the following link). One of them should be from the list of knowledge services.

***

**Answer:** 

1. User will enter keyword to search something like google search

2. Then it is call google knowledge graph API, if it is in database it will display basic information of this otherwise it will find closet keyword which matches with that search keyword and display that basic information

3. User can proceed to translate this detailed description using language translate from yandex API

4. User even can do text to speech of detailed description using ResponsiveVoice Text To Speech API

5. User still can proceed to determine the sentiment of that particular description using Alchemy API.

**Mash Up:** _Home page:_
![home](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/home.png)

***
-->After entering the text and clicking the search button,you will see basic info from google knowledge graph API.
![graph](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/know_1.png)

***
-->After clicking the language translate button,you will see translated info
![trans](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/lang_trans.png)

***
-->After clicking the play button it will speak out of above detailed description.Recorded the voice and attached in documentation folder 
![play](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/play.png)

***
-->After clicking the sentiment analysis ,we can see the sentiment score and type from alchemy API
![sent](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/sent.png)

***

**Question 3**: Application should have good UI/UX. Design a good UI using a wireframe tool.

***


**Answer:**
--> Wireframe images using Creatly.

**Login page:** _wireframe_
![wire1](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/wire_1.PNG)

***

**Home Page:**
**Google knowledge AP**I: _wireframe_
![wire2](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/wire2.PNG)

***

**Language Transalte API**:_wireframe_
![wire3](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/wire_3.PNG)

***

**Text to speech API**:_wireframe_
![wire4](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/wire4.PNG)

***
**Sentiment Analysis:**_wireframe_
![wire5](https://github.com/Nagumkc/ASE_Lab_Assignments/blob/master/Lab%203/Documentation/wire5.PNG)
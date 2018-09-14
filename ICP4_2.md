# **Translate App**

## **Objective : ** 
   To create an application where an user can login with his credentials and choose the language and the text he/she wants
and logout from application when desired.

**Platform**: Android
**Front End**: XML
**Back End**: JAVA
**API used**: translate.yandex.net/api/v1.5

Description:
   The APP consists of 2 Activities, i.e 1)LoginActivity and 2)TranslateActivity

1)LoginActivity:
![LoginActivity](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Output1.png)
 
User enters his/her credentials here using the text fields and logins into the application upon pressing the login button

2)TranslateActivity:
https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Output5.png

User enters the text that they want to translate in the text field, choose the language they desire from the scroll bar,
and then upon pressing the button Convert they will see the text translated into the language they have chosen.Then after pressing logout they will logout from the application.

**AndroidManifest**

![Manifest File](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Manifest.PNG)

This has the user permission set to use Internet, so we can make a call to API.It has label of the APP i.e Translate App.
Two activities LoginActivity and TranslateActivity and the Main Intent in LoginActivity tells us that this is the first activity that will be triggered when APP launches

**Code Structure**
![Code Structure](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Structure.PNG)
 
Code is structured as in above picture:
 Design logic lies in Layout files (xml files)i.e activity_login, activity_translate, content_login, content_translate and 
 samplelayout
 Back end logic lies in Java files i.e LoginActivity and TranslateActivity, these are responsible for all the actions 
 happening like button events and checkingCredentials.
 All the strings and string Arrays used are in Values folder Strings.xml

**Layout files:**
Activity Login
![Activity Login](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Activity_login.PNG)
![Content Login](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Content_login1.PNG)
![Content login2](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Content_login2.PNG)

These files have design logic for the LoginActivity like text fields for username, password, name of the APP, email at the bottom and Button for login. Relative Layout is used for this.

Activity Translate
![Activity Translate](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/activity_translate.PNG)
![Content Translate1](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Content_translate1.PNG)
![Content Translate2](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Content_translate2.PNG)
![Content Translate3](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Content_translate3.PNG)

These files have design logic for the TranslateActivity like text fields for search text, Spinner for the language to be chosen,Buttons for Convert and Logout. Relative and Linear Layout is used for this.

# **Translate App**

## Objective :  
   To create an application where an user can login with his credentials and choose the language and the text he/she wants
and logout from application when desired.

**Platform**: Android

**Front End**: XML

**Back End**: JAVA

**API URL**: "https://api.fullcontact.com/v2/person.json?"

Description:
   The APP consists of 2 Activities, i.e 1)LoginActivity and 2)TranslateActivity

1)LoginActivity:
![LoginActivity](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Output1.png)
 
User enters his/her credentials here using the text fields and logins into the application upon pressing the login button

2)TranslateActivity:
![TranslateActivity](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Output5.png)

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

**Java Files**
LoginActivity![Login Activity](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/LoginActivity.PNG)
This code is responsible for reading the user inputs of Username and Password.Upon pressing the login button it validates the user input by cross validating it with the information stored.If the credentials are right then user will prompted (Intent redirect happens) to TranslateActivity or else Error text is displayed. 

TranslateActivity
![Translate Java](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Translate_Java.PNG)
![Translate_JAVA1](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Translate_Java1.PNG)
This code is responsible for reading and storing the user input of text to search and the language that user needs to be
translated to.It then makes and call to API with these inputs.Here we have a try-catch mechanism where in try has logic where client is making a request, if the request fails we will see an error message.If the request is successful, the JSON result, the response given by server is stored,if action of reading JSON data fails, we have a catch mechanism which gives an error message.It also has logic for redirecting to LoginActivity, once the user presses logout button

## **Outputs**
![Output1](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Output1.png)
![Output2](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Output2.png)
![Output3](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Output3.png)
![Output4](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Output4.png)
![Output5](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Output5.png)
![Output6](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_4/Documentation/Output6.png)

**Differentiate –Linear, Framed, Relative & Constrained layouts:**
1)Linear Layout aligns the widgets or elements in a linear fashion. It has 2 orientations, Vertical and Horizontal
2)In Relative Layout widgets (such as Text Views, Buttons, etc.) are represented with respect to previous widget or parent View.
3)The Frame Layout is a placeholder on screen that you can use to display a single view.
4)Constraint Layout is a ViewGroup which allows you to position and size widgets in a flexible way

**Differentiate –implicit and explicit intent**
Explicit intent names the component whereas Implicit Intents have not specified a component.
E.g: The java class which should be called Implicit intent asked the system to perform a service without telling the system which java class should do this service.

**Do the android apps have main() –Justify your answer in either case**
In a core Java program JVM will search for the main() method in the class and start executing.
But in Android, the Dalvik Virtual Machine is designed to find a class which is a subclass of Activity and that is set as a LAUNCHER to start the execution of the application from its onCreate() method, so there is no need of a main() method.
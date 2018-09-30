# Objective: 
   The objective of this ICP is to create an Ionic application which has a Login Page with Username, Password, Login button and New User? button. Upon pressing the New User? button application has to navigate to Register Page which asks for Username, First name, Last name, Password, Confirm Password and button to Register.

**Ionic App Folder Structure**

![Structure](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_6/Documentation/Folder_Structure.PNG)

I have created 2 pages Login and SignUp page in Tabs format so i have a third tabs page.

**Root Page**
![root](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_6/Documentation/Root.PNG)

The code above has list of all the components used in this app. Root page is assigned to Tabs Page.This is the first page where the control begins.

**Login Page:**

![Login](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_6/Documentation/Login.PNG)

![Login1](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_6/Documentation/Login_html.PNG)

The code above has logic for front end view of the Login Page.It has Username and Password text field, buttons for Login and NewUSer?

![Login_Css](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_6/Documentation/Login_CSS.PNG)
The code above has Style logic for Login page, style for text fields, buttons and divS

![Login_Back](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_6/Documentation/Login_TS.PNG) 
The code above has behavioral logic after pressing New USer? Button, we are controlling navigation to Signup page, for this loginpage has to know existence of Signup page so we are importing it, and then in function we are making a push to register page.

**Register Page**

![Register](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_6/Documentation/Register.PNG)

![Register_Front](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_6/Documentation/Register_html.PNG)

The code above has front end logic for Register Page. It has title, Text fields for USername, First name, Last name, Password, Confirm Password and button for Register.

![Register_Css](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_6/Documentation/Register_CSS.PNG)

The code above has logic for Styling Register page.

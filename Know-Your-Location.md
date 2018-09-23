# **Objective**

   The objective of this ICP is to create an App that helps you in knowing your location.

![APP_Permissions](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_5/Documentation/APP_Permissions.PNG)
The code above has logic for all the permissions that we need in the device in which we are going to install this app.
We need Internet, Acsess Coarse and Fine Locations

![Manifest_Activities](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_5/Documentation/Activities.PNG)
The code above has logic for 2 activities, Main and Maps_Activity and also a main launcher

![Main_Activity](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_5/Documentation/Main_Activity.PNG)
This code is responsible for the look of Main Activity, it has a button for displaying location, an image view for the image.Relative layout is used for this.

![Main_Activity_Java](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_5/Documentation/Main_Java.PNG)
This code is responsible for Main layout to function, it has logic for button click of Display Location which will bring us to a new Intent and starts Maps_Activity.

![Maps_Activity](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_5/Documentation/Maps_Activity.PNG)
This code is responsible for Map layout, we are using fragment here instead of any layout, as it is suitable more here.

![OnCreate](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_5/Documentation/Maps_Java_Oncreate.PNG)
This code is responsible for what to display when Map activity is created, it is referencing fragment here which displays the map.Here the data is set to Async.We are also setting Request Permission for accessing location.Content View is also 
set to Map Layout.

![MapReady](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_5/Documentation/Maps_Java_OnMapReady.PNG)
In the code above location is set to Khammam, city in India by default.We are then calling location Manager to get service for knowing the location of person.If it is provided we are then making a function call to getLocation() or else we are calling buildALertmsgnoGps(), which pops up an alert if there is no gps enabled.

![Maps_Acitivity_Java](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_5/Documentation/Maps_Java_GetLocation.PNG)
Here the first check is made to allow permission of location to be enabled and then check is made to get the location updates and the last location that it has been set to to.The location is know taken from GPS and is saved to lattitude and
longitude variables.We are then returning to OnMapReady function.

![NoGps](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_5/Documentation/Maps_Java_nogps.PNG)
The code above is responsible for showing an Alert when there is no GPS.Alert enables us to say yes and then it brings the
setting page to enable GPS on saying no, you will see that a message is displayed saying Can't display your location

# Output:
![Output_1](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_5/Documentation/Screenshot_2018-09-23-12-28-21-822_com.example.rohithkumar.cameramapsapplication.png)

![Output_2](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_5/Documentation/Screenshot_2018-09-23-12-28-28-323_com.example.rohithkumar.cameramapsapplication.png)

![Output_3](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_5/Documentation/Screenshot_2018-09-23-12-28-35-648_com.example.rohithkumar.cameramapsapplication.png)

![Output_4](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_5/Documentation/Screenshot_2018-09-23-12-28-45-808_com.example.rohithkumar.cameramapsapplication.png)
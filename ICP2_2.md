### **Objective**:
    To create a website that takes State Code and City name as input from the user and fetch the details for weather and temperature for five hours.
    
### View 
![Front_View](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_2/Code/Front_End_view.PNG)

This code has logic for how we view the data, call to the controller 

### **Style**
![Style](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_2/Code/Style.PNG)

This code is responsible for styling the view of the web page.
### **Controller Logic**

![Controller logic](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_2/Code/Controller_logic.PNG)

This is responsible for reading the User input, in this case Statename and Cityname and perform a request to remove
server to fetch the weather information, log the data and store the information for viewer to display


### **$http service**
Used $http service **get** to fetch weather data of a city using the following api:

http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/statecode/cityname.json 

where statecode and cityname details are fed through text fields

![Code snippet for http service](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_2/Code/http_service.PNG)
This code is responsible for fetching the weather data of a particular city and State


### **Snapshots of some Test Results**
![Output1](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_2/Results/Output1.PNG)

![Output2](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_2/Results/Output2.PNG)

![Output3](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_2/Results/Output3.PNG)

![Output4](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_2/Results/Output4.PNG)

![Output5](https://github.com/shannu1221/CS5551_Team8_ICP2/blob/master/ICP2_2/Results/Output5.PNG)
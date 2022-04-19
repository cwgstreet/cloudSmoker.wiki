### 1.1	Process Flow


<img src="https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/CloudSmoker%20Process%20Diagram.jpg">  
 
The process flow has two distinct domains: 
1) Hardware based activities - primarily reading thermistor values, smoothing them, converting ADC voltage to temperature and uploading data periodically to the cloud, and device configuration (setup number entry) & display; and 
2) Cloud software based activities - graphical dashboard display, exception notifications and creation of historical logs.

As much as possible, I sought to minimise the work done on the ESP8266 and move processing onto the Cloud.  

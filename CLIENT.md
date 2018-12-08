## **WHAT DOES THIS DO?**
* drive the car and make this car's location
* send car's information to server  
* receive carInfo by server and print other car
***
## **REQUIRE FUNCTION OR CLASS**
* CLASS(Car)
* CLASS(Prevent)
***
## **SOCKET**
### **RECEIVE**  
========================================
  **ALL CARS INFO (0~7)**  
 >otherCar_number  
 >otherCar_location  
 >otherCar_speed, otherCar_direction   
 >(otherCar include other clientCar and serverCar)  


### **SEND**  
----------------------------------------
  **ONLY INDIVIDUAL**  
 >car_number(client_number)
 >car_location  
 >car_speed, car_direction  

ex)  
<img width="400" height="220" src="https://user-images.githubusercontent.com/44080708/49684121-a28e0680-fb12-11e8-955f-3c4a04ea9f82.png">


### **PROTOCOL**  
----------------------------------------------
 **1. Receive Enter allow string.**  
 `String.Equals(CanGoString, "Sorry")`  
  This means client can't enter.  
 `String.Equals(CanGoString, "Start")`  
  This means client can enter.  


 **2. Send individual car data.**   
  `sw.WriteLine(carStat.toString())`  
   Promise sequence is "car_number, car_location, car_rotation, speed"


 **3. Receive all car data from server**  
     ->Read server's cars first before read client's cars.  


 **4. If client enter end, receive "End" and read grade from server.**    
***
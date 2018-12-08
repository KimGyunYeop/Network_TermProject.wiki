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
**ALL CARS INFO (0~7)**  
car_location  
car_speed, car_direction  
car_number(client_number)  
otherCar_location  
otherCar_speed, otherCar_direction  
otherCar_number  
(otherCar include other clientCar and serverCar)  

### **SEND**
**ONLY INDIVIDUAL**
car_location  
car_speed, car_direction  
car_number(client_number)

ex)  
<img width="400" height="220" src="https://user-images.githubusercontent.com/44080708/49684121-a28e0680-fb12-11e8-955f-3c4a04ea9f82.png">
***
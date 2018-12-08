## **WHAT DOES THIS DO?**
* Receive to car information by each client
* Drive server car  
* Set each car's number
* Grading
***
## **REQUIRE FUNCTION OR CLASS**
* Moving serverCar  
* Change input data to struct of carInformation
* MultiThreading
* Syncronize carNumber
***
## **SOKET**
### **RECEIVE**  
  **EACH CLIENT'S DATA**  
 >car_location  
 >car_speed, car_direction   
 >car_number(client_number)  

### **SEND**
  **SERVER CAR DATA**
 >serverCar_location  
 >serverCar_speed, serverCar_direction  

  **ALL CLIENT'S CAR DATA**  
 >car_number(client_number)  
 >car_location  
 >car_speed, car_direction  

ex)  
<img width="450" height="300" src="https://user-images.githubusercontent.com/44080708/49684107-65297900-fb12-11e8-9511-415db6933e97.png">
***
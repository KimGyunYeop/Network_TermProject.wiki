## **What does this do?**
* receive to car information by each client
* drive server car  
* set each car's number
* grading

## **RECEIVE**
car_location  
car_speed, car_direction   
car_number(client_number)  

## **SEND**
car_location  
car_number(client_number)  
car_speed, car_direction  
serverCar_location  
serverCar_speed, serverCar_direction  

ex)  
<img width="450" height="300" src="https://user-images.githubusercontent.com/44078732/47728568-f438ab00-dca1-11e8-8c7a-53035a28c7bd.png">

## **REQUIRE FUNCTION OR CLASS**
* moving serverCar  
* change input data to struct of carInformation
* multiThreading
* syncronize carNumber
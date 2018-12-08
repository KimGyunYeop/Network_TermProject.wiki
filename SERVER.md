## **WHAT DOES THIS DO?**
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
<img width="450" height="300" src="https://user-images.githubusercontent.com/44080708/49684107-65297900-fb12-11e8-9511-415db6933e97.png">

## **REQUIRE FUNCTION OR CLASS**
* Get data of serverCar  
* Change input data to struct of carInformation
* MultiThreading
* Syncronize carNumber
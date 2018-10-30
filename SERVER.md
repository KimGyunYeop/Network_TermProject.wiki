## **What does this do?**
* receive to car information by each client
* send within 100m car information (because There can't be an accident with a car that's more than 100 meters) to client because if send all information is too heavy
* drive server car
## **RECEIVE**
car_location  
car_speed, car_direction  
car_redRange  
car_number(client_number)  

ex)  
<img width="400" height="220" src="https://user-images.githubusercontent.com/44080708/47727475-ca7e8480-dc9f-11e8-824a-e5e27264c051.png">

## **SEND**
car_location  
car_redRange  
car_number(client_number)  



## **REQUIRE FUNCTION OR CLASS**
* find within 100m car for each client
* CLASS(ServerCar)
## **What does this do?**
* receive to car information by each client
* send within 100m car information (because There can't be an accident with a car that's more than 100 meters) to client because if send all information is too heavy
* drive server car
## **RECEIVE**
car_location  
car_speed, car_direction  
car_redRange  
car_number(client_number)  

## **SEND**
car_location  
car_redRange  
car_number(client_number)  

## **REQUIRE FUNCTION OR CLASS**
* find within 100m car for each client
* CLASS(ServerCar)
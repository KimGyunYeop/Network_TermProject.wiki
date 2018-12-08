#### Move car and set location car Object
## **INSTANCE**
int car_number;  
double speed;//0\~60  
double car_direction; //0\~360  
double car_width, car_length;  
double car_location_x,car_location_y;  

## **FUNCTION**
* if client press up button than car speed is up
* if client press down or space button than car speed is down
* if client press left or right button than car can turn direction
* always changes car location by car direction and speed
* always uses CLASS(Prevent)'s function for preventing accident
* return current car's information to other class
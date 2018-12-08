## **INSTANCE**
int car_location_x, car_location_y;  
int car_speed;  
int car_direction;  
int redRange;//predict car location of braking distance(제동거리)   

## **FUNCTION**
* predict car location and make redRange in there  
* always check my car's redRange and other car's redRanges overlap  
* if redRange is contect wall or other car's redRange than press brake button and make can't use front button of CLASS(Car)

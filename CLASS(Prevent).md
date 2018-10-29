## **INSTANCE**
int car_location_x, car_location_y;  
int car_speed;  
int car_direction;
int[4] redRange;  
int[][4] other_car_redRange//receive by server;  

## **FUNCTION**
* make car's redRange and return to other class
* always check my car's redRange and other car's redRanges overlap used thread
* if car ranges are overlap than apply the brake
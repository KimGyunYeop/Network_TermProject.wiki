## **INSTANCE**
int car_location_x, car_location_y;  
int car_speed;  
int car_direction;  
int[5] redRange;//(x,y,Upper side,Lower side,Height)  
int[][5] other_car_redRange//receive by server;  

## **FUNCTION**
* make car's redRange and return to other class
* always check my car's redRange and other car's redRanges overlap Using Thread
* if car ranges are overlapped than use the brake function
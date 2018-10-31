## PREDICT CAR LOCATION ALGORITHM
1. Acquire the breaking distance of the car and calculate the car's position when the car is over the braking distance 
2. And calculate about difference in speed of surrounding car is +- 5 , +- 10 's range  
(in these cases , you must consider your car size)

## ACCIDENT PREVENT ALGORITHM
1. make red range of car's location of after x Second (x is calculated considering breaking distance) and take into account the error(like speed +-5 or direction +-10)  

2.  
![algorithm](https://user-images.githubusercontent.com/44078732/47772307-a10a3b00-dd29-11e8-9cec-66634d58b8a8.gif)  
    * if this red range overlap to other car's red range, than program make a car to use the brakes and make client can't press other key.  
    * if this red range overlap to wall location, than same action but in this case, the redRange are relaxed.

3. after apply the brakes, red ranges are not overlap than make user can press any button


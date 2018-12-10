## PREDICT CAR LOCATION ALGORITHM
1. Acquire the breaking distance of the car and calculate the car's position when the car is over the braking distance 
2. And calculate consider about some change car speed(ex)speed +-5)

![ezgif com-video-to-gif 2](https://user-images.githubusercontent.com/44078732/49735334-54236800-fcca-11e8-8e10-a5c0a506b1c7.gif)

## ACCIDENT PREVENT ALGORITHM
1. Make red range of car's location of after x Second (x is calculated considering breaking distance) and take into account the error(like speed +-5 or direction +-10)  

2.  
    * If this red range overlap to other car's redRange, than program make a car to use the brakes and make client can't press 'go front' key.  
    * If this red range overlap to wall location, than same action 
![ezgif com-video-to-gif 2](https://user-images.githubusercontent.com/44078732/47772586-7a003900-dd2a-11e8-8916-7ef9291690c0.gif)  

3. After apply the brakes, red ranges are not overlap than make user can press any button


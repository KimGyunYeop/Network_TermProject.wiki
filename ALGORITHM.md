## PREDICT CAR LOCATION ALGORITHM
차의 제동거리를 구하고, 그 제동거리를 넘어섯을때의 차의 위치와 그 주변 즉 차의 속도에 +-5라던지 차의 방향의 +-10이라던지의 차의 위치를 계산함 이때 차의 사이즈도 감안해서 위치 계산

## ACCIDENT PREVENT ALGORITHM
1. make red range of car's location of after x Second (x는 차의 제동거리를 감안하여 계산함) and take into account the error(like speed +-5 or direction +-10)  

2.
    * if this red range overlap to other car's red range, than program make a car to use the brakes and make client can't press other key.  
    * if this red range overlap to wall location, than same action but in this case, the redRange are relaxed.

3. after apply the brakes, red ranges are not overlap than make user can press any button


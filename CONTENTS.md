Simulation game of prevent car accident  

<p>Very easy game! Client has only aiming at the <strong>"goal point"</strong> in map. The fastest is winner. </p>



![main](https://user-images.githubusercontent.com/44078732/47738354-50a5c580-dcb6-11e8-946d-f1d969c29fb0.gif)
> ###### game outline image 

But there are many "constraints".  

***

### 1. We have **Three car**.  

<img width="40" alt="default" src="https://user-images.githubusercontent.com/44078732/49688605-143c7380-fb58-11e8-9ea7-9098dc447d1f.png">  

* ___Server car___ : It is operated by server. It acts like an obstacle, it keeps moving only in a fixed part.  

<img width="40" alt="default" src="https://user-images.githubusercontent.com/44078732/49686371-bcd9db80-fb36-11e8-800f-26f628f5102a.png">  

* ___Client car___ : It is operated by client. But the movement is free and can be a winner.    
 

<img width="40" alt="default" src="https://user-images.githubusercontent.com/44078732/49686360-9156f100-fb36-11e8-8fc3-56079344e21d.png">  

* ___Other client car___ : It is operated by another client. It acts like an obstacle, too. 
But the movement is hard to predict.

_If car expect that it **accident with other car, "it must stop".**_  
_(If you try to force it, the server will **block it.**)_  


### 2. About client  
- Each client car can only see a __partial map__ nearby itself, not to entire map.  
- Each client car can be speed controlled.  



##### So you want to win, you should go to the goal point in real-time grasp of the **situation around you**.








***
## PROCESS(How To Use)

1. Each users press the **START** if they want to play a game.

   If user want to know how to play game, press the **HOW TO PLAY**.

   <img width="600" alt="default" src="https://user-images.githubusercontent.com/34884287/49658063-74fa7c00-fa84-11e8-804a-d27e362fe1fc.PNG"> 

2. If user is **full** (max user=8). User can't access.

   <img width="600" alt="default" src="https://user-images.githubusercontent.com/34884287/49658831-4aa9be00-fa86-11e8-94e3-5c690328dcf6.PNG"> 

3. When users access to a game, user are given a random start position.

   Press **W** key to go front.

   Press **A** key to go left.

   Press **S** key to go back.

   Press **D** key to go right.

   Press **space** key to break.  

   **And**  
   Press **UpArrow** key to up speed.  
   Press **DownArrow** key to down speed.  

   <img width="600" alt="default" src="https://user-images.githubusercontent.com/34884287/49659065-bbe97100-fa86-11e8-821f-91ba0aeb2e19.PNG"> 

4. Users should quickly go to the **END** point.

   User can know the location of END point by looking at the mini-map.

   But, when driving, users car stops if its braking distance overlaps with a wall or another car.

   ![stop](https://user-images.githubusercontent.com/34884287/49660389-cf4a0b80-fa89-11e8-9293-b1b3bc7cd759.PNG)

   ![ezgif com-video-to-gif](https://user-images.githubusercontent.com/44078732/49686158-d299d180-fb33-11e8-85a5-e63b9054be08.gif)  


5. When user enter at END point, user can know user's rank.

   <img width="600" alt="default" src="https://user-images.githubusercontent.com/34884287/49660580-467f9f80-fa8a-11e8-87b0-75a7459b8276.PNG"> 


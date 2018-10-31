Simulation game of prevent car accident  
-------------

<p>Very easy game! Client has only aiming at the <strong>"goal point"</strong> in map. The fastest is winner. </p>


-------------

![main](https://user-images.githubusercontent.com/44078732/47738354-50a5c580-dcb6-11e8-946d-f1d969c29fb0.gif)
> ###### game outline image 

But there are many "constraints".  

***

### 1. We have **Two car**.  
* ___Server car___ : It is operated by server. It acts like an obstacle, it keeps moving only in a fixed part.  
* ___Client car___ : It is operated by client. It acts like an obstacle, too. But the movement is free and can be a winner.  


_If car expect that it **accident with other car, "it must stop".**_  
_(If you try to force it, the server will **block it.**)_  


### 2. About client  
- Each client car can only see a __partial map__ nearby itself, not to entire map.  
- Each client car can be speed controlled.  



##### So you want to win, you should go to the goal point in real-time grasp of the **situation around you**.
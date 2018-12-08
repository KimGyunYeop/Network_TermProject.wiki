
## **Main Camera Object**
<ul>
<li>Camera_</li>     
We set the camera to look only at the user's perimeter for realism.   
</ul>
<img width="500" alt="default" src="https://user-images.githubusercontent.com/44078732/49684581-ef74db80-fb18-11e8-8bac-09e6bb1e84ed.png">  


## **Canvas**
  <ol>
<li>Handle</li>       

The handle is GUI that allows the client to navigate confusingly.  

<ul>
<li>Image Script</li>  

![default](https://user-images.githubusercontent.com/44078732/49684902-9f4c4800-fb1d-11e8-8cc8-2845f49c8eca.gif)

<li>Handler Script</li> 

```        if (Input.GetKey(KeyCode.A))
        {
            if (transform.rotation.z < 0.90f)
            {
                this.transform.Rotate(0, 0, 1f); }
            //회전
        }
        else if (Input.GetKey(KeyCode.D))
        {
            if (transform.rotation.z >= -0.90f)
                transform.Rotate(0, 0, -1f);//회전
        }
        else
        {
            if (this.transform.rotation.z != 0)
            {
                if (this.transform.rotation.z > 0)
                    this.transform.Rotate(0, 0, -2.5f);
                else
                    this.transform.Rotate(0, 0, 2.5f);
            }
        }```

<img src="https://user-images.githubusercontent.com/36481781/49683560-89815780-fb0a-11e8-8e98-9a4d3a6ed3a1.png">
</ul>
</ol>

## **MiniMap**
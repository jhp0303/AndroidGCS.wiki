# This is where the order of development is.


### 2019 / 07 / 23  
```
· Connecting GPS to locate the current drone.  
· Arming(ARM/TAKE-OFF/LAND) Successful.
```

### 2019 / 07 / 24  
```
· Status bar display completed.  
```

### 2019 / 07 / 25  
```
· Make layout (Map scrollable status, Map type, cadastral map, clear) Button.
```

### 2019 / 07 / 26  
```
· Apply function to layout button.
```

### 2019 / 07 / 29  
```
· drawing & clear polyline, To modify according to marker yaw values(180+yaw value if the value is negative(360degree).  
· Use the GCS arm,take-off,land button to automatically launch drones from takeoff to landing.
```

### 2019 / 07 / 30  
```
· Make Status Bar Transparent.  
· Failed Pressing the ARM button to make the warning window open.
```

### 2019 / 07 / 31  
```
· When the window opens, the callback part becomes a problem, so the function is removed and called as a function name.  
· Change the strange yaw value to the correct yaw in markers setAngle.  
· Move the drone to the coordinates taken after converting to Guide Mode in Long Clicks.
```

### 2019 / 08 / 05  
```
· Create a take-off altitude button and set the take-off altitude (No experiment yet).  
· Add RecyclerView.
```

### 2019 / 08 / 06
```
· Send current event as message using recieclerview.
```

***
2019 / 08 / 07 ~ 2019 / 08 / 11  
Ultra Light Aircraft Instructor Course take an examination.
***

### 2019 / 08 / 13
```
· Delete one message every 5 seconds and Delete 4th or more message when the message in the recyclerview goes over three.  
· Set the take-off altitude button up and down.
```

### 2019 / 08 / 14
```
· Interval Watch Almost Complete.
```

***
2019 / 08 / 15  
National Liberation Day.
***

### 2019 / 08 / 19
```
Markers each of the four points of a rectangle.
```

***
### 2019 / 08 / 20 ~ 2019 / 08 / 21
I got food poisoning and took a rest.
***

### 2019 / 08 / 22
```
Divide altitude into relative and absolute altitudes. (Altitude.java, ArduPilot.java changes)
I tried to do something but failed.
```

### 2019 / 08 / 23
```
If clicked clear button, deletes markers, paths, and rectangles.
Draw a square(painted area) and draw a path in it.
```

### 2019 / 08 / 28
```
Set up the mission, add the mission, and change the MissionSent button to the MissionSent and perform the mission.
```
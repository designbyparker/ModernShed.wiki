## Landing Page Carousel 
<br/>
This feature requires two components, one for mobile & tablet and another for desktop. 
<br/>

### Desktop
<br/>

#### Props
<br/>
- sheds → featured shed data from the `https://modern-shed.com/services/home` service
 
#### useEffect
</br>
The use effect hook is used to find the offset width of the screen. The setBounds method is called and passed the offset value. 
<br/>

#### Methods
<br/>
setBounds
</br>
params:
<br/>
- offset
<br/>
This method takes the offset value of the screen width and sets state of the leftBound and rightBound hooks. 

<br/>
<br/>
handleMouseMove
<br/>
params:
<br/>
- event
<br/>
An event handler thats sets the state of the cursor hook to either left or right. 

<br/>
<br/>
handleClick
<br/>
params:
<br/>
- event
<br/>
checks the state of cursor, if it is right the carousel iterates ++, if it is left then it itereates --

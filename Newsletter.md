# Newsletter 

This is a global component used for all three view sizes. It uses superagent to make to POST user email and zipcode to `https://www.modern-shed.com/api/newsletter`
---

## Methods
### handleSummit 
<br/>
Params: 
* event

The input values are assigned to an object named payload, those values are then validated with regex. If they are both valid then the method callNewsletter is called with payload passed as an argument. If either or both are invalid then the method notAMatch is called. 

### callNewsletter
<br>
Params: 
* payload
<br/>
This method uses superagent to POST the payload object to `https://www.modern-shed.com/api/newsletter`  If the response returns with a 200 status code updateState is called, otherwise notAMatch is called. 

### updateState
<br/>
Params:
None
<br/>
Sets the button text to Thanks!

### NotAAMatch
<br/>
Sets an error message to the state of "error", which is displayed on the dom above the button. 
## Contact Form

### Hooks 
<br>

* interest → interest level user input
* connect → state that the condition of the when component evaluates, if the interest level is interested then it is set to true. 
* size → state of shed size
* time → state of time frame
* heard → state of heard about us
* name → state of first name 
* zip → state of zip
* email → state of email
* contactClass → Contact button class, enabled or disabled
* downloadClass → Download button class, enabled or disabled
* contactState → Value of the disabled attribute on the contact button
* ContactBtnText → State of the button text
* error → State of user input validation
* emailError → State of user input email error
* nameError → State of user input name error
* zipError → State of user input name error

<br/>
</br>

### Methods

* useEffect → page transition animation
* addBackgroundColor → event handler that updates the background color of the radio button that was clicked on. 
* handleInterestChange → event handler that updates the image of the checked radio button and sets the state of connect and interest. 
* handleSizeChange & handleTimeChange → updates state of size and time depending on which is called and calls addBackgroundColor to update the background color of the selected option. 
* handleHeard → Event handler that updates the state of heard
* handleSubmit → Event handler that first checks if the zip and email are valid inputs, then it sets the all the field values into an object called fields. If the zip and email are both valid then postContact is called else, an error class is set to the state error which updates the DOM. 
* postContact → Has one argument: the contact object it is POSTed to the `https://www.modern-shed.com/api/contact` service. If response returns a 200 status code, enableDownload is called else, and error is logged. 
* enableDownload → Updates the Contact button text and updates the state of downloadClass.

## Find A Dealer

### Hooks

* buttonText → State of the button text, it is updated when dealers are returned from the /dealer service.
* dealers → Dealers that are returned from the /dealer service call. 

### Methods

* useEffect → Used to set the page transition
* handleSubmit → onSubmit event handler, uses the ZipCode value and sets it as a query on the GET to the `https://modern-shed.com/api/dealer` service. The state of dealers is updated to the response body and buttonText is updated for optimized user feedback. 
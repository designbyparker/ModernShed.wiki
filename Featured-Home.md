## Featured Home
<br/>
The Featured Home component is used for all view sizes → featured-home.js
<br/>

### Props:
<br/>
- featured → Data that was returned from the `https://modern-shed.com/services/homefeatured` service
<br/>

### Hooks: 
<br/>
- modal → toggles from true to false or null to hide and show the modal using the wrapper component 'When' <br/>
- cnt → Index of images in the featured shed that is being iterated over <br/>
- ind → Index of which featured shed is being iterated over <br/>
<br/>

### Methods:
<br/>
handleModalOpen
<br/>
Params: 
<br/>
- event
<br/>
This method sets all three states. The first being the ind state to the attribute data-img value, this is the key of the featured shed which is set dynamically. Second it updates cnt to 0. Lastly, it sets the modal to true which displays it. 

<br/>
handleCloseModal 
<br/>
Closes the modal on click of the 'X' icon.
<br/>
<br/>
handleBackClick & handleNextClick
<br/>
params: 
<br/>
These methods are on the prev and next buttons and iterate the carousel ++ or -- depending on the button that was clicked. 


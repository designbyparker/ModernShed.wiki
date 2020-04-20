## Page Transition

### Props
<br/>
- show → Uses state to toggle the class of the parent element between show and hide. <br/>
- page → Sets the h1 to the name of the page. 

<br/><br/>

The component passing props has a state hook called transistionClass with a default value of show. It uses the useEffect hook to set a 2000ms timeout to update the state of transistionClass to hide. 
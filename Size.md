## Size Desktop/Mobile

This feature uses two components to handle view sizes. One is for desktop the other is for mobile/tablet. 

### Desktop Size Card

Props: 

* size → sets the size copy 
* uses → array of uses
* image → image src
* desc → description copy
* border_class → adds a class to the card to address border styling. 
* permitting → permitting copy (only used where needed)


Methods: 

* handleMouseOver → Event handler that updates the image src from a png to a gif.
* handlemouseLeave → Event handler that updates the iamge src from a gif to a png.


### Mobile Size Card

Props: 

* size → sets the size copy 
* mobile_uses → array of uses
* image → image src
* desc → description copy
* permitting → permitting copy (only used where needed)
Welcome to the iOSDynamicScrollView wiki!

This small project demonstrates how to create a dynamic Scroll View that can automatically scroll to the height of it's content. 

There are 2 tricks to understand here: 

1. Scroll View must have a sinlge View which acts as the sole content view containing all UI elements
    This is how the hierarchy looks: ViewController->View->Scroll View->View(content view)-> ALL UI elements

2. UIView (content view) will have a 'bottom' constraint that is linked to the LAST content items bottom layout. 
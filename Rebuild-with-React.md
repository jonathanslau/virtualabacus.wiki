### High level design
![image](https://user-images.githubusercontent.com/58671823/199998913-f434ca0b-099e-486c-a6ad-2e722c1a8a85.png)

### Tactical steps
* get index.css working for desktop/mobile
  * use root div to cover entire page (width/height settings include margin and/or padding, need to set those to 0)
  * abacus div cover bottom half, entire width
  * abacus div will contain column divs
  * column divs will contain bead components

* React component structure
  * root
    * app
      * display
      * abacus
        * columns
          * bead components

* React specific learnings
  * asynchronous this.setState() call
    * mouse move handler fires very frequently, and fires even more frequently with multiple touch points
    * finally figured out that setState was lagging behind, not making the necessary updates before instances of variables holding the updates were wiped
    * hacky solution: extra variable to hold a queue of changes (queued_dY), which was added to the temp arr for setState every time. only cleared when I was sure that setState actually fired (function to queued_dY = 0) within the setState function
    * replace with { useState }
  * assign id to child components
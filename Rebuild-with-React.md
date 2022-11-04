### High level design
![image](https://user-images.githubusercontent.com/58671823/199998913-f434ca0b-099e-486c-a6ad-2e722c1a8a85.png)

### Tactical steps
* get index.css working for desktop/mobile
  * use root div to cover entire page (width/height settings include margin and/or padding, need to set those to 0)
  * abacus div cover bottom half, entire width
  * abacus div will contain column divs
  * column divs will contain bead components

* react component structure
  * root
    * app
      * display
      * abacus
        * columns
          * bead components
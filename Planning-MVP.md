# MVP
## bottom half of the screen
* 4 column abacus, no decimals at the moment
* 1 row of top beads representing 5
* 4 beads on the bottom for 0-4
* beads are movable by mouse or touch
* current counter showing the number represented by the current state of the abacus
## top half of the screen
* simple arithmetic questions for practice
* modes: addition, addition with subtraction, multiplication, division
* integers only, so division questions will have to be generated backwards from two random integers
* ability to select difficulty: number of numbers to operate on and digits of numbers being adjustable (eg single, double, triple digits)
* keep score for current session

# Programming Chunks
## current state 2022/10/23
* single red block on 2d canvas that is movable by mouse or touch, movable on x and y
## to get to a functional virtual abacus 2022/10/27
* ~~change rectangle to a reddish/brown 2022/10/24~~
* ~~change rectangle shape to diamond to be "close enough" to abacus beads (for the moment) 2022/10/24~~
  * ~~achieve this by rotating the shape 45 degrees, but it requires first translating center point to the shape's center point~~
  * ~~the underlying "hitbox" for detecting movement will remain a square, but the image is rotated 45 degrees~~
  * ~~this means that there will be a small area that looks like it is part of the bead, but will not respond to movement, and vice versa~~
  * ~~probably ok for now~~ adjusted 2022/10/27
* investigate and adjust for touch offsets (to improve perceived lag?)
* ~~go back and use const/let instead of var for variable declarations 2022/10/25~~
* ~~adjust code to generate multiple canvas objects and keep their coordinates and sizes tracked in an array 2022/10/24~~
* ~~function to prevent collision (do not want overlapping beads) 2022/10/25~~
  * ~~however, if beads are up against each other, then the moving bead should also move the bead it is coming into contact with 2022/10/25~~
  * ~~will have to adjust top and bottom y boundaries due to the issue created by the rotations 2022/10/25~~
* ~~lock the available movement to only the y plane (up and down) 2022/10/25~~
* ~~investigate how to handle multi touch (need to at least handle 2 touches at the same time) 2022/10/26~~
  * long term: implement a better solution to handle input device type/display layouts
* ~~generate a static outline that confines the beads 2022/10/27~~
  * ~~Update collision detection to account for boundaries 2022/10/27~~
  * ~~figure out best way to incorporate the static boundary logic within existing functions 2022/10/27~~
* ~~generate 4 columns of objects, 5 each~~
  * ~~Include column, row field in existing context array 2022/10/27~~
  * ~~Adjust functions to use these new fields, only search against current column 2022/10/27~~
  * ~~Create loop function to populate array~~
  * Work on app layout
* ~~write a function that tracks current position of beads and passes an integer value 2022/10/27~~
  * each bead in the ctxs array has a predefined value that is counted if it is in the correct position
  * test whether it is in the right position by comparing its current y position to its min_y (max_y for first row of beads)
  * change bead colour when "active"
* ~~write a function that aggregates all individual integers from beads to arrive at a total for the abacus 2022/10/27~~
## to get to the path practice section 2022/10/28
* carve out enough space in the top part of the screen for a questions section

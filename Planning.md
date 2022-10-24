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
## current state
* single red block on 2d canvas that is movable by mouse or touch, movable on x and y
## next steps
* change rectangle to a reddish/brown
* change rectangle shape to diamond to be "close enough" to abacus beads (for the moment)
* adjust code to generate multiple canvas objects and keep their coordinates and sizes tracked in an array
* function to prevent collision (do not want overlapping beads
* lock the available movement to only the y plane (up and down)
* generate 4 columns of objects, 5 each
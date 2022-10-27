Initial load
* define all variables
* run draw_shapes() which draws all abacus beads, boundaries, and counter

On mouse event
* mouse down
  * mouse_down(), track mouse x, y, trigger test for if mouse originated inside a bead
    * is_mouse_in_shape(), test based on x, y coordinates
      * set is_dragging to true if true
  * move to mouse move event
* mouse move
  * mouse_move(), if dragging is not true, do nothing, if true, proceed
    * log current position of mouse, x, y
    * calculate difference in position from starting x, y
    * test for collision by calling is_shape_colliding()
      * if colliding, then work out which beads need to be moved 

* collision logic
  * are we going up or down?
    * up
      * test against shape above
      * if first bead, then test against upper boundary
      * 2nd bead: test against middle boundary
        * if touching middle boundary, then count val
        * need logic for beads 3-5 to count val
    * down
      * first bead: test against middle boundary
        * if touching middle boundary, then count val
      * test against shape below
      * if last bead, then test against lower boundary
    * while against boundary, stop or reverse all movement (dy)
# Blocks
**Add Static Joystick**<br/>
![addstatic](http://www.byrobingames.com/stencyl/joystick/blocks/addstatic.png)

This block adds a new joystick to the screen at the given coordinates (x, y). The joystick “id” is
an integer number you have to assign to this newly created joystick so that you can recognize it
among the other joysticks.<br/>
This block adds a “static” joystick. This type of joystick works only if you touch or click inside its
outer radius. Other touches or clicks outside its outer radius will be ignored by a “static” joystick.
Static doesn’t mean immovable: you can set a “static” joystick center using a “Set center for
joystick” block.

**Add Relative Joystick**<br/>
![addrelative](http://www.byrobingames.com/stencyl/joystick/blocks/addrelative.png)

This block adds a new joystick to the screen at the given coordinates (x, y). The joystick “id” is
an integer number you have to assign to this newly created joystick so that you can recognize it
among the other joysticks.<br/>
This block adds a “relative” joystick. This type of joystick is called “relative” because its center
position is relative to the coordinates of mouse or touch first press. A “relative” joystick works
only inside its own touch region.
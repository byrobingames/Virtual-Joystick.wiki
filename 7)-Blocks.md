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

**Remove Joystick**<br/>
![removejs](http://www.byrobingames.com/stencyl/joystick/blocks/removejs.png)

This block removes a joystick with a given id from the screen.

**Set Default Direction**<br/>
![setdefaultdirection](http://www.byrobingames.com/stencyl/joystick/blocks/setdefaultdirection.png)

This block sets the default joystick direction for a joystick with a given id. The direction of the
joystick will be set to the default value when the joystick is idle. Useful when you want an actor to
face towards a particular direction when the player doesn’t force it to face toward another
direction. You don’t have to continuously use this block, just once is enough!
Default value of default direction is 0.

**Set Center of a Joystick**<br/>
![setcenterjs](http://www.byrobingames.com/stencyl/joystick/blocks/setcenterjs.png)

This block sets the center position of a joystick with a given id.

**Set Radius of a Joystick**<br/>
![setradiusjs](http://www.byrobingames.com/stencyl/joystick/blocks/setradiusjs.png)

This block sets the inner or the outer radius to a given value for a joystick with a given id.<br/>
Default value of outer radius is half the width of the outer joystick.<br/>
Default value of inner radius is half the width of the inner joystick.<br/>

**Set Touch region of a relative Joystick**<br/>
![settouchregion](http://www.byrobingames.com/stencyl/joystick/blocks/settouchregion.png)

This block sets the x position, y position, the width and the height of the touch region of a joystick
with a given id. You can use this block to update the position or/and the size of a touch region of
an existing joystick.
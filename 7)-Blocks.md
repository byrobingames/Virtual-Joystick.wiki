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

**Set image to Joystick**<br/>
![setimageto](http://www.byrobingames.com/stencyl/joystick/blocks/setimageto.png)

This block sets the image of the outer/inner part of a joystick with a given id. Replace “text” with
your image name. Make sure you have a corresponding image inside the “extras” folder. For
more info read “How to add other joystick images to your game”. You don’t have to continuously
use this block, just once is enough!

**Set image transparency of Joystick**<br/>
![settransparency](http://www.byrobingames.com/stencyl/joystick/blocks/settransparency.png)

This block sets the joystick image transparency for a joystick with a given id. You don’t have to
continuously use this block, just once is enough!

**Always Hide**<br/>
![alwayshide](http://www.byrobingames.com/stencyl/joystick/blocks/alwayshide.png)

This block works only with relative joysticks. Since a relative joystick position is not so important,
using this block you can always hide a relative joystick with a given id when it is idle to save
some screen space). You don’t have to continuously use this block, just once is enough!

**If Joystick is pressed**<br/>
![ifjsispressed](http://www.byrobingames.com/stencyl/joystick/blocks/ifjsispressed.png)

This block returns TRUE if a joystick with a given id is being pressed, FALSE otherwise.

**Get distance of direction**<br/>
![getdirection](http://www.byrobingames.com/stencyl/joystick/blocks/getdirection.png)

This block returns the distance or the direction of a joystick with a given id.<br/>
Distance is always a float number between 0 and 1.<br/>
Direction is always a float number between 0 and 359.999…<br/>
Direction = 0 means that the joystick is facing towards right.<br/>
Direction = 90 means that the joystick is facing down.<br/>

**Get x of y coordinate**<br/>
![getxy](http://www.byrobingames.com/stencyl/joystick/blocks/getxy.png)

This block returns the x or the y coordinate of the center of a joystick with a given id.

**Get outer/inner radius**<br/>
![getradius](http://www.byrobingames.com/stencyl/joystick/blocks/getradius.png)

This block returns the outer/inner radius value for a joystick with a given id.

**Get touch region of a relative joystick**<br/>
![gettouchregion](http://www.byrobingames.com/stencyl/joystick/blocks/gettouchregion.png)

This block returns
- The x position of the touch region
- The y position of the touch region
- The width of the touch region
- The height of the touch region

For a relative joystick with a given id




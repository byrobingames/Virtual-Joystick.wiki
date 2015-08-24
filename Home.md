Virtual Joysticks Extension
Documentation
Table of Contents
0. Table of Contents
1. Requirements
2. Compatibility
3. Installation
4. Blocks
5. Possibilities
6. Future
Requirements
This extension requires Stencyl 3.x (3.0, 3.1, 3.2).
DISCLAIMER: no support is provided for legacy versions.
Compatibility
Flash: OK
iOS: OK
Android: OK
Windows: ?
Mac: ?
Notes: multitouch is supported on mobile only.
How to Install this Extension
1) Download the extension (do NOT unzip it!)
2) Inside Stencyl, open the game you want to apply the extension to.
3) Click “Settings” in the top toolbar.
4) Flip to the “Extension” page.
5) Click the green “Install Extension” button and select the zip file you have just downloaded.
How to Enable this extension
1) From the “Extension” page, click the green “Enable” button for the extension you have just
installed.
2) Close the “Settings” dialog.
3) Save your game.
4) Close and reopen the game. The will be now active.
How to add your joystick images to your game
1) Inside Stencyl, go to the “Welcome Center”.
2) Click the “View Games Folder” button in the bottom left corner.
3) Open the “games” folder.
4) Open the “name-­of-­your-­game” folder.
5) Create a new folder called “extras”. If you already have it, skip 5)
6) Add the following images to the folder:
inner-­joystick.png
inner-­joystick@1.5x.png
inner-­joystick@2x.png
inner-­joystick@4x.png
outer-­joystick.png
outer-­joystick@1.5x.png
outer-­joystick@2x.png
outer-­joystick@4x.png
7) Done!
IMPORTANT: As of now in order to use this extension, you have to add ALL the images listed
above. Also they MUST have the SAME names.
You can download an “extras” folder which contains simple joystick images from the forum
thread of this extension. You can copy and paste this folder inside your game’s folder instead of
going through steps 5) ~6) of “How to add your joystick images to your game”.
How to add other joystick images to your game
If you want to have more images (e.g. you want different images for left and right joysticks) you
can add as many as you want to the “extras” folder.
Remember to use this scheme:
name-­of-­the-­image.png
name-­of-­the-­image@1.5x.png
name-­of-­the-­image@2x.png
name-­of-­the-­image@4x.png
Do NOT create subfolders inside the “extras” folder!
Suggestion: for a game with a base resolution of 480x320 (or 320x480) it is recommended to
use these sizes for the joystick images:
inner-­joystick.png => 50x50 pixels
inner-­joystick@1.5x.png => 75x75 pixels
inner-­joystick@2x.png => 100x100 pixels
inner-­joystick@4x.png => 200x200 pixels
outer-­joystick.png => 100x100 pixels
outer-­joystick@1.5x.png => 150x150 pixels
outer-­joystick@2x.png => 200x200 pixels
outer-­joystick@4x.png => 400x400 pixels
Blocks
This block adds a new joystick to the screen at the given coordinates (x, y). The joystick “id” is
an integer number you have to assign to this newly created joystick so that you can recognize it
among the other joysticks.
This block adds a “static” joystick. This type of joystick works only if you touch or click inside its
outer radius. Other touches or clicks outside its outer radius will be ignored by a “static” joystick.
Static doesn’t mean immovable: you can set a “static” joystick center using a “Set center for
joystick” block.
This block adds a new joystick to the screen at the given coordinates (x, y). The joystick “id” is
an integer number you have to assign to this newly created joystick so that you can recognize it
among the other joysticks.
This block adds a “relative” joystick. This type of joystick is called “relative” because its center
position is relative to the coordinates of mouse or touch first press. A “relative” joystick works
only inside its own touch region.
This block removes a joystick with a given id from the screen.
This block sets the default joystick direction for a joystick with a given id. The direction of the
joystick will be set to the default value when the joystick is idle. Useful when you want an actor to
face towards a particular direction when the player doesn’t force it to face toward another
direction. You don’t have to continuously use this block, just once is enough!
Default value of default direction is 0.
This block sets the center position of a joystick with a given id.
This block sets the inner or the outer radius to a given value for a joystick with a given id.
Default value of outer radius is half the width of the outer joystick.
Default value of inner radius is half the width of the inner joystick.
This block sets the x position, y position, the width and the height of the touch region of a joystick
with a given id. You can use this block to update the position or/and the size of a touch region of
an existing joystick.
This block sets the image of the outer/inner part of a joystick with a given id. Replace “text” with
your image name. Make sure you have a corresponding image inside the “extras” folder. For
more info read “How to add other joystick images to your game”. You don’t have to continuously
use this block, just once is enough!
This block sets the joystick image transparency for a joystick with a given id. You don’t have to
continuously use this block, just once is enough!
This block works only with relative joysticks. Since a relative joystick position is not so important,
using this block you can always hide a relative joystick with a given id when it is idle to save
some screen space). You don’t have to continuously use this block, just once is enough!
This block returns TRUE if a joystick with a given id is being pressed, FALSE otherwise.
This block returns the distance or the direction of a joystick with a given id.
Distance is always a float number between 0 and 1.
Direction is always a float number between 0 and 359.999…
Direction = 0 means that the joystick is facing towards right.
Direction = 90 means that the joystick is facing down.
This block returns the x or the y coordinate of the center of a joystick with a given id.
This block returns the outer/inner radius value for a joystick with a given id.
This block returns
The x position of the touch region
The y position of the touch region
The width of the touch region
The height of the touch region
For a relative joystick with a given id
Feedback and Suggestions
Feel free to report any bug or suggest a feature you would like to have!
by Abliblablobla

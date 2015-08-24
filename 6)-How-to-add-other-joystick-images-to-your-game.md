**How to add other joystick images to your game**<br/>

If you want to have more images (e.g. you want different images for left and right joysticks) you
can add as many as you want to the “extras” folder.

Remember to use this scheme:
- name-­of-­the-­image.png
- name-­of-­the-­image@1.5x.png
- name-­of-­the-­image@2x.png
- name-­of-­the-­image@4x.png

**Suggestion:** for a game with a base resolution of 480x320 (or 320x480) it is recommended to
use these sizes for the joystick images:

- inner-­joystick.png => 50x50 pixels
- inner-­joystick@1.5x.png => 75x75 pixels
- inner-­joystick@2x.png => 100x100 pixels
- inner-­joystick@4x.png => 200x200 pixels
- outer-­joystick.png => 100x100 pixels
- outer-­joystick@1.5x.png => 150x150 pixels
- outer-­joystick@2x.png => 200x200 pixels
- outer-­joystick@4x.png => 400x400 pixels

**Setup code in a Scene behavior and Attach to scene, where the joystick must be added!!**<br/>
![staticJS](http://www.byrobingames.com/stencyl/joystick/setStaticJS.png)
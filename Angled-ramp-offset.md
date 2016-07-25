One flaw in the source engine that pertains to surf gameplay is non rotating, square player hulls. The [player collision hull](https://developer.valvesoftware.com/wiki/Player_Hull#Collision_Hull) is what source engine uses to detect collision with level geometry. The key points are the fact that it does not rotate with the player, and it is not a cylinder. This creates an inconsistency in gameplay with ramps that are not 90 degrees relative to the hammer grid. Ramps that are 45 degrees relative to the grid will require you to go further from the spine than ramps that are 90 degrees to the grid to land on the surfable face. 

Through [complex mathematics](http://i.imgur.com/yOBbgsh.png) we can find the distance from the player's view to the corner of the player hull is 22.6 units, and the distance to the nearest side is 16 units. This makes the difference 6.6 units, however, for whatever reason, offsetting ramps by only 6.6 units is not enough. After testing many different configurations, I found that offsetting a player clip brush identical to the ramp 9 units backwards from the ramp (and making the visual ramp non solid with func_brush) will give the closest feeling to 90 degree ramps. [Here is a screenshot of a "fixed" ramp in hammer](http://i.imgur.com/rxe3kbX.png)

To illustrate this, I lined up my player model so I was less than one unit from sliding down the ramp, and measured the distance between my crosshair and the spine. [View the images here.](http://i.imgur.com/vU4NdFg.jpg)

If you would like to see this fix in action, the 45 degree angle ramp in the final stage (s9) of surf_meme has a 9 unit offset (r_drawclipbrushes 1 in console to see the collision).

Offsetting the collision just 9 units may seem negligible, but the difference in surfing a ramp with the fix, and one without is quite surprising. If you try to land on the second ramp of s2 surf_666 smoothly as if it were 90 degrees to the grid, you will hit the spine every time. I urge all mappers to begin offsetting a separate collision of their 45 degree ramps 9 units backward to solve this issue, and make surfing their maps more intuitive.


_todo_
make chart with different offsets for different ramp angles
The game engine uses many classes. Many of them inherit from base classes that don't do anything on their own (they just make comparisons easier when coding).

# drawObject
This class is the base class for many other objects that represent things to draw. From circles to rectangles (those are all of its child classes right now), it contains properties that all of its children inherit and use.

Also, all children of drawObject have some method draw(). When called, the object will draw itself on the screen. drawObject itself does not have this method (since it lacks a shape).
* x - the x position on screen (typically top-left corner)
* y - the y position on screen 
* z - the depth on screen (used for rendering order)
* color - the fill color

## circle
This class inherits from drawObject. It has a few more properties to draw circles.
* r - the radius of the circle
* draw() - draws itself

## rect
This class inherits from drawObject. It also has a few more properties to draw rectangles.
* w - width of the rectangle
* h - height of the rectangle
* draw() draws itself

# sprite
This class has the basic methods and callbacks needed to render itself on-screen. Then again, it lacks an image or drawObject, so it lacks the draw() method to draw itself on screen.

Objects of the sprite class have several methods that are called at specific times in the game engine's loop.
* updateCallback - this function is called before being rendered.
* startCallback - this function is called as soon as the object is created.
* updateAfterFrame - this function is called _after_ being rendered on-screen.

## drawnSprite
This class inherits from sprite. It has a new property, shape, that stores the drawObject that it draws when it renders.
* shape - stores a drawObject.
* draw() - calls shape.draw()


# runArrayClass
This class has one instance that is used - runArray. It has one property, items. Items is an array that contains everything that is rendered.
* items - an array that contains **all** items rendered on-screen. Put sprites in items to use them in the game engine.
* sortItems() - this method sorts the things in this.items based on their z component. Negative values make objects get rendered last (closer to the camera).
* push(item) - is functionally the same as calling runArrayClass.items.push(item); however, also calls sortItems().

# mainLoop
This function is the main loop. It **MUST** be called at the end of the program to run. It needs to be called only once - it keeps running through setTimeout. Setting the FPS variable sets the FPS accordingly.

mainLoop first draws the background, then goes through runArray to render items. For everything in runArray, it first calls update(), then draw(), then afterFrame().
Essentially there is a single object used to draw in the PyRule module. It's name is "PyRule.Object" and it has the following methods: 

* PyRule.Object.size()
    * No Arguments given
    * Returns the current size of the object. 

* PyRule.Object.get(index)
    * Takes an number indicating the index of the desired surface.
    * Returns a three point tuple representing the surface: ((x1,y1,z1),(x2,y2,z2),(x3,y3,z3)).

* PyRule.Object.append(tuple1,tuple2,tuple3)
    * Appends surface to Object. Takes three tuples (x1,y1,z1),(x2,y2,z2),(x3,y3,z3).
    * Returns True if surface was appended, False otherwise.

* PyRule.Object.\_\_deepcopy\_\_("Object to Copy")
    * Used by deepcopy to create a copy of the PyRule Object.
    * No arguments are given.
    * Returns PyRule.Object object with identical properties to the current Object, except it is not set as having been shown even if the original object has been.

* PyRule.Object.show()
    * Adds PyRule Object to list to be drawn. If called multiple times with a changed object, the object to be drawn on screen will be replaced.
    * No Arguments are given.
    * Object will be drawn when script finishes. Returns True if method was successful, False otherwise.

* PyRule.Object.translate(x,y,z)
    * Translates the PyRule Object by the given amount.
    * Takes three floats corresponding to the desired translation in the x, y, and z directions.
    * Returns None

* PyRule.Object.scale(x,y,z)
    * Scales the PyRule Object by the given amount.
    * Takes three floats corresponding to the desired scale in the x, y, and z directions.
    * Returns None

* PyRule.Object.rotatex(angle)
    * Rotates the PyRule Object around the x axis by the given angle in radians.
    * Returns None

* PyRule.Object.rotatey(angle)
    * Rotates the PyRule Object around the y axis by the given angle in radians.
    * Returns None

* PyRule.Object.rotatez(angle)
    * Rotates the PyRule Object around the z axis by the given angle in radians.
    * Returns None

* PyRule.Object.color(red,green,blue)
    * Sets the color for the object. Any surfaces appended to the Object will have this color.
    * The rgb values as floats (between 0.0 and 1.0)
    * Returns None

* PyRule.Object.color_surface(index,red,green,blue)
    * Changes the color of the Object's surface stored at index.
    * The index and rgb color values as floats (between 0.0 and 1.0)
    * Returns None

* PyRule.Object.color_all_surfaces(red,green,blue)
    * Sets the color of all surfaces currently in Object
    * The rgb values as floats (between 0.0 and 1.0)
    * Returns None

* PyRule.Object.\_copy_values(PyRule.Object) 
    * Sets all values in this Object to the given Object
    * A Valid PyRule Object or child class
    * Returns None

* PyRule.Object.\_reset_show()
    * Resets the show value, essential making any previous call to show() permanent and any following call to show treated as if it was a different Object.
    * No arguments are given.
    * Returns None
The PyRuleSave module has three functions that provide the data stored in PyRule. An example of using these functions to save can be found in the stl.py file in SaveScripts directory of the git repository. 

* PyRuleSave.size()
    * The number of surfaces to be saved.
    * No arguments taken
    * Returns number of surfaces that can be retrieved with get.

* PyRuleSave.get(index)
    * Returns the information for the surface stored at index in a series of tuples
    * Index is the index of the surface to be retrieved.
    * Returns a five element tuple (1,2,3,4,5)
        1. Point 1 (x,y,z)
        2. Point 2 (x,y,z)
        3. Point 3 (x,y,z)
        4. Normal Vector (normal_x, normal_y, normal_z)
        5. Color value as float between 0.0 and 1.0 (red, green, blue)

* PyRuleSave.filename()
    * Retrieves the filename that was choosen by the user to save the current info.
    * Takes no arguments
    * Returns a Python String, or None on error.


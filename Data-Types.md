# Data Types
## Rect
Rect is a class to store a rectangle. A rectangle can either be point1 point2 (with a delta x and delta y) or a point with width and heigth.
### Initalise
To initalise it you can 
* Pass in a list with a tuple for point1 and two integers for width, heigt.
* A list of type [x1,y1,x2,y2]
* A list containing two points of type tuple
### Retrive Data
Use the  `getWidth`/`getHeight` functions to get the width/heigt
To get two tuples for the two corner points use `getCornerPoints`
Using `getDimensions` returns a tuple for point1 and two integers (widht, height)


## Window Parameter
To handle windows in windows windows uses window_handles.
Therefore the functions require the window handle, as these can be obtained by the window title.
You can also use the title of the window instead of the window handle.

The window handle is an integer, which can be obtaine from the win32api.

## Virtual Key
The virtual key is the concept windows uses to allow programs to create virtual key.
In our program they are abstraced away in the MouseButton class in windows_botify.mouse
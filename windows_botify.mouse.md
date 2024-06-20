With the mouse in windows_botify you can press a button, release a button and scroll.

* `getMousePos()`
Calling this function will give you the x and y coordinates of the mouse

* `ButtonDown(window,mouse_button, x = None, y = None, isRelativeToWindow = False, activationLevel = 1)`
window is the window handle or title as described [here](https://github.com/Cavecake/windows-botify/wiki/data-types#window-parameter)

if x and y is set, the press will be directed at x and y otherwise the current curser position is used.
The is relativeToWindow describes, if (0,0) is the window upper left corner or the upper left screen corner. If set to False, the upper left Screen corner will be choosen.

activationLevel is an argument required for the [enableInputFocus()](https://github.com/Cavecake/windows-botify/wiki/windows_botify.window_api#enableinputfocuswindow-unionstrint-activationlevel--0) function, which allows the window to process the input.

The button should be one of the buttons contained in the class `mouse.MouseButton``

* `ButtonUp(window,mouse_button, activationLevel = 1)`
window is the window handle or title as described [here](https://github.com/Cavecake/windows-botify/wiki/data-types#window-parameter)

The button should be one of the buttons contained in the class `mouse.MouseButton``

activationLevel is an argument required for the [enableInputFocus()](https://github.com/Cavecake/windows-botify/wiki/windows_botify.window_api#enableinputfocuswindow-unionstrint-activationlevel--0) function, which allows the window to process the input.

* `Scroll(window,delta, activationLevel = 1)`
window is the window handle or title as described [here](https://github.com/Cavecake/windows-botify/wiki/data-types#window-parameter)

delta is an integer desribing the amount of the scroll. Use negative numbers to scroll down.

activationLevel is an argument required for the [enableInputFocus()](https://github.com/Cavecake/windows-botify/wiki/windows_botify.window_api#enableinputfocuswindow-unionstrint-activationlevel--0) function, which allows the window to process the input.

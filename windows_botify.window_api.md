# `windows_botify.window_api`
The window_api is the sub module for handling all the window interactions.

## Setting the process 'priority'/'activation'
In windows all the windows have different state, for example being set to active, being in the background.
These states are important, because they allow the window to process input and some messages to get delivered to the windows.

This libary supports three modifcations of these states.
1. Activate a window using [`activateWindow`](#activatewindowwindow)
2. Move a window to the foreground using [`moveWindowToForeground`](#movewindowtoforegroundwindow)
3. Minimize a window using [`minimizeWindow`](#minimizewindowwindow)
4. A wrapper for these functions is [`enableInputFocus`](#enableFocus)

### `activateWindow(window: Union[str,int])` <a name="activatewindowwindow"></a>
This function takes in a window handle or title check out [Window Parameter](https://github.com/Cavecake/windows-botify/wiki/Data-Types#window-parameter) for more information.
The window is then activated. It returns the old active window, if there is one.

### `moveWindowToForeground(window: Union[str,int])` <a name="movewindowtoforegroundwindow"></a>
This function takes in a window handle or title check out [Window Parameter](https://github.com/Cavecake/windows-botify/wiki/Data-Types#window-parameter) for more information.
The window is then moved to the foreground. Moving a window to the foreground does not alway activate it.
It returns the old active window, if there is one.

### `minimizeWindow(window: Union[str,int])`<a name="minimizewindowwindow"></a>
This function takes in a window handle or title check out [Window Parameter](https://github.com/Cavecake/windows-botify/wiki/Data-Types#window-parameter) for more information.
The window is then minimized.

### `enableInputFocus(window: Union[str,int], activationLevel = 0)`<a name="enableFocus"></a>
This function is a wrapper for the [`activateWindow`](#activatewindowwindow) and [`moveWindowToForeground`](#movewindowtoforegroundwindow) functions.
The window is passed to the functions, while the activationLevel decides, which function to call.
The activation levels are described in `window_api.WindowActivationLevels`. 
The function returns the return from the [`activateWindow`](#activatewindowwindow) and [`moveWindowToForeground`](#movewindowtoforegroundwindow) functions.

## Screenshot Function
To get a screenshot call the `getWindowScreenshot(window: Union[str,int], Windows_PrintWindow_Flag = 3)`
This function takes in a window handle or title, check out [Window Parameter](https://github.com/Cavecake/windows-botify/wiki/Data-Types#window-parameter) for more information, as well as a flag for windows.
The flag works with three for me fine, but other users reported, that this is depending on your device.
**If the function does not work try changing Windows_PrintWindow_Flag**. 

## `getPixelColor(window, x, y, isRelativeToWindow = False, Windows_PrintWindow_Flag = 3)`
This function takes in a window handle or title, check out [Window Parameter](https://github.com/Cavecake/windows-botify/wiki/Data-Types#window-parameter) for more information,
the x and y position are the x and y position with (0,0) being the upper left corner.
The coordinates are relative to the window or the screen depending on the value of `isRelativeToWindow`.
The `Windows_PrintWindow_Flag` is a "magic constant" checkout the [Screenshot fucntion](#screenshot-function) for more informations.
This function calls the [Screenshot fucntion](#screenshot-function) and then retrievs the pixel at the position (x,y) after correcting x,y if they are not relative to the window

## UI Operations
To change the window location/size you can use the functions `scale_window(window: Union[str,int], width, height)` and `move_window(window: Union[str,int], x, y)` [Window Parameter](https://github.com/Cavecake/windows-botify/wiki/Data-Types#window-parameter) is either the title or the handle for the window. The window will move to the x, y position or scale to fit the new widht/height.

The `getWindowRect(window: Union[str,int])` returns the rectangle of the window as a [`Rect`](https://github.com/Cavecake/windows-botify/wiki/Data-Types#rect)

## Using a window handle
### Verify
To verify a handle call `isValidHandle(handle)` which will return True, if the handle is invalid.
### Finding a window
To find a window you can get a list of all window from `get_all_window_titles()`

To convert a window title to a handle use the `getWindowHandle(window_title: str)` function.

To check if a window is open use `isWindowOpen(window_title: str)` with the title of the window.
(A window handle is only valid for open windows, thereby a valid handle implicitly shows the window is open)
Welcome to the windows-botify wiki!

This module uses the windows API, (for python use import win32api/win32gui/win32con) to create an easy mouse and window manager.
1. [windows_botify.window_api]()
# Data Types

## Window Parameter
To handle windows in windows windows uses window_handles.
Therefore the functions require the window handle, as these can be obtained by the window title.
You can also use the title of the window instead of the window handle.

The window handle is an integer, which can be obtaine from the win32api.

## Virtual Key
The virtual key is the concept windows uses to allow programs to create virtual key.
In our program they are abstraced away in the MouseButton class in windows_botify.mouse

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

### `activateWindow(window: Union[str,int])`
This function takes in a window handle or title check out [Window Parameter](#window-parameter) for more information.
The window is then activated. It returns the old active window, if there is one.

### `moveWindowToForeground(window: Union[str,int])`
This function takes in a window handle or title check out [Window Parameter](#window-parameter) for more information.
The window is then moved to the foreground. Moving a window to the foreground does not alway activate it.
It returns the old active window, if there is one.

### `minimizeWindow(window: Union[str,int])`
This function takes in a window handle or title check out [Window Parameter](#window-parameter) for more information.
The window is then minimized.

### `enableInputFocus(window: Union[str,int], activationLevel = 0)`
This function is a wrapper for the [`activateWindow`](#activatewindowwindow) and [`moveWindowToForeground`](#movewindowtoforegroundwindow) functions.
The window is passed to the functions, while the activationLevel decides, which function to call.
The activation levels are described in `window_api.WindowActivationLevels`. 
The function returns the return from the [`activateWindow`](#activatewindowwindow) and [`moveWindowToForeground`](#movewindowtoforegroundwindow) functions.

## Screenshot Function
To get a screenshot call the `getWindowScreenshot(window: Union[str,int], Windows_PrintWindow_Flag = 3)`
This function takes in a window handle or title, check out [Window Parameter](#window-parameter) for more information, as well as a flag for windows.
The flag works with three for me fine, but other users reported, that this is depending on your device.
**If the function does not work try changing Windows_PrintWindow_Flag**. 

## `getPixelColor(window, x, y, isRelativeToWindow = False, Windows_PrintWindow_Flag = 3)`
This function takes in a window handle or title, check out [Window Parameter](#window-parameter) for more information,
the x and y position are the x and y position with (0,0) being the upper left corner.
The coordinates are relative to the window or the screen depending on the value of `isRelativeToWindow`.
The `Windows_PrintWindow_Flag` is a "magic constant" checkout the [Screenshot fucntion](#screenshot-function) for more informations.
This function calls the [Screenshot fucntion](#screenshot-function) and then retrievs the pixel at the position (x,y) after correcting x,y if they are not relative to the window



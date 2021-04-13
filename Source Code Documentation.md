## [_main.py_](/main.py)

Work as the main program, calling all other modules to work together.

#### Modules Utilized

##### External modules:
`os`, `sys`, `subprocess`, `re`, `time`, `random`,
`win32gui`, `win32api`, `win32con`, `pyautogui as pag`

##### Local modules:
`lib.logger`, `lib.VK_CODE`

#### Functions

### `CMDParam()`

**TODO:** Parse parameters directly from Command Line and read them as the local variable.

### `initializeProgram()`

Set the _global variable_ `PROGRAM` by constructing a [ProgramInfo](./main/ProgramInfo.py) object.

### `startScripts()`

Get the current game's run list and loop times from `PROGRAM` and call functions to start scripts.

## [_m.py_](/m.py)

Entirely the same as [_main.py_](/main.py). Is used to build and generate releases.

----

# ./lib/*

***Please check detailed specification in the original module file.***

## [_input.py_](/docs/source_code/lib/input.md)

A module that implements mouse and keyboard actions in _Windows System_.

#### Modules Utilized

##### External modules:
`os`, `sys`, `subprocess`, `re`, `time`, `random`,
`win32gui`, `win32api`, `win32con`, `pyautogui as pag`

##### Local modules:
`lib.logger`, `lib.VK_CODE`

## `key_input(key, t=0.05)`

Perform a key press down and press up action.

#### Parameter:
1. `key` - a key to be pressed.
2. `t` - time period in second between pressdown and pressup (default to 0.05).

#### Return:
- `1` - succeed in performing a key pressing process.
- `0` - failed to perform a key pressing process.

## `key_inputs(str_input='', t=0.05)`

Perform a serious of key pressdowns and pressups.

#### Parameter:
1. `str_input` - a string of keys to be pressed (default to '').
2. `t` - time period in second between each key to be pressed (default to 0.05).

## `key_enter(t=0.5)`

Perform a key action of ENTER.

#### Parameter:
1. `t` - time period in second between pressdown and pressup (default to 0.05).

## `key_space(t=0.5)`

Perform a key action of ENTER.

#### Parameter:
1. `t` - time period in second between pressdown and pressup (default to 0.05).

## `key_alt_tab(t=0.5)`

Perform a key action of ALT + TAB.

#### Parameter:
1. `t` - time period in second between pressdown and pressup (default to 0.05).

## `key_alt_f4()`

Perform a key action of ALT + TAB.

#### Parameter:
1. `t` - time period in second between pressdown and pressup (default to 0.05).

## `clickLeft(x, y, duration=0)`

Perform a mouse action of left clicking on screen position at (x, y).

#### Parameter:
1. `x` - horizontal position to be clicked.
2. `y` - vertical position to be clicked.

## `clickRight(x=0, y=0, duration=0)`

Perform a mouse action of right clicking on screen position at (x, y).

#### Parameter:
1. `x` - horizontal position to be clicked.
2. `y` - vertical position to be clicked.

## `move(start_x, start_y, dest_x, dest_y, duration=0)`

Perform a mouse action to move the mouse from `(start_x, start_y)` to `(dest_x, dest_y)` in duration time.

#### Parameter:
1. `start_x` - horizontal position to start
2. `start_y` - vertical position to start
3. `dest_x` - horizontal position to end
4. `dest_y` - vertical position to end
5. `duration` - action's duration in seconds

## `moveTo(dest_x, dest_y, duration=0)`

Perform a mouse action of clicking on screen position at (x, y).

#### Parameter:
1. `x` - horizontal position to be clicked.
2. `y` - vertical position to be clicked.

## `getMouse(t=0)`

Get the mouse position and print in the console

#### Parameter:
1. `t` - period to get the mouse position

#### Return:
- `(x, y)` - a tuple which x represent the x-position of the mouse and y represent the y-position of the mouse.

## [_keyboardUtils.py_](/docs/source_code/lib/keyboardUtils.md)

A module that implements common mouse and keyboard actions. It also contains methods to perform _normal Benchmarking_, _stressed Benchmarking_, and _random Character Controlling_.

#### Modules Utilized

##### External modules:
`os`, `sys`, `time`, `random`,
`win32api`

##### Local modules:
`lib.input`, `lib.logger`, `lib.VK_CODE`

## `normBenchmarking(duration)`

Perform a key press down and press up action.

#### Parameter:
1. `duration` - a key to be pressed.

#### Return:
- `1` - succeed in performing a key pressing process.
- `0` - failed to perform a key pressing process.

## `stressBenchmarking(duration)`

Perform a stressed Benchmarking. Randomly performing an ALT+TAB action.

#### Parameter:
1. `duration`: duration to perform the stressed benchmarking

## `randomCharacterControl(duration)`

Perform a random Character Control for games.

1. `duration`: duration to perform the random character control


## `randomTyping(duration)`

Perform a random Typing Words for Office.

#### Parameter:
1. `duration`: duration to perform the random typing

## `randomRotate(duration)`

Perform a random screen rotating

#### Parameter:
1. `duration`: duration to perform the random screen rotating

## `mouseCharacterControl(action, keyTime)`

A method called by randomCharacterControl() to perform mouse control for characters.

#### Parameter:
1. `action`: action to perform
2. `keyTime`: duration to perform the key time

## `keyCharacterControl(action, keyTime)`

A method called by randomCharacterControl() to perform keyboard control for characters.

#### Parameter:
1. `action`: action to perform
2. `keyTime`: duration to perform the key time

## `press_s()`

Execute s key, by calling the .exe file in "keyassist" folder made by tinytask

#### Return:
- `0` - failed
- `1` - succeed

## `press_alt_f4()`

Execute ALT+F4 key, by calling the .exe file in "keyassist" folder made by tinytask

#### Return:
- `0` - failed
- `1` - succeed

## `press_enter()`

Execute enter key, by calling the .exe file in "keyassist" folder made by tinytask

#### Return:
- `0` - failed
- `1` - succeed

## `press_r()`

Execute r key, by calling the .exe file in "keyassist" folder made by tinytask

#### Return:
- `0` - failed
- `1` - succeed

## `press_w()`

Execute w key, by calling the .exe file in "keyassist" folder made by tinytask

#### Return:
- `0` - failed
- `1` - succeed

## `press_moveUpWard()`

Upward move mouse, by calling the .exe file in "keyassist" folder made by tinytask

#### Return:
- `0` - failed
- `1` - succeed

## `press_moveDownWard()`

Downward move mouse, by calling the .exe file in "keyassist" folder made by tinytask

#### Return:
- `0` - failed
- `1` - succeed

## `press_moveLeftWard()`

Leftward move mouse, by calling the .exe file in "keyassist" folder made by tinytask

#### Return:
- `0` - failed
- `1` - succeed

## `press_moveRightWard()`

Rightward move mouse, by calling the .exe file in "keyassist" folder made by tinytask

#### Return:
- `0` - failed
- `1` - succeed

## `resetMouse()`

Reset the mouse position to top-left, by calling the .exe file in "keyassist" folder made by tinytask

#### Return:
- `0` - failed
- `1` - succeed

## [_logger.py_](/docs/source_code/lib/logger.md)

A module that construct and return a [_logging_](https://docs.python.org/3.5/library/logging.html) Object that can be used to debug and log information during runtime.

#### Modules Utilized

##### External modules:
`os`, `sys`, `logging`

## `logger(logName, dir='')`

Return a logger with name in format '%Y-%m-%d-%H.%M' under "./Logs/" folder

- format: `LogName.log`
- location: `./Logs/%Y-%m-%d-%H.%M`

- default Log output level: `WARNING`
- default Console output level: `WARNING`

#### Return:
- A logger for logging.
- `None` - EXCEPTION occurred.

## [_screen.py_](/docs/source_code/lib/screen.md)

A module that can take and save screenshots and also find whether a window is opened in _Windows System_.

#### Modules Utilized

##### External modules:
`os`, `sys`, `re`, `subprocess`, `time`, `random`,
`win32gui`, `win32api`, `win32con`, `PIL.ImageGrab`

##### Local modules:
`lib.logger`

## `makescreenshot()`

Make a screenshot of the current Windows screen.

#### Return:
- A ImageGrab Object representing the current Windows screenshot.
- `None` - EXCEPTION occurred.

## `savescreenshot(task, error='')`

Save a screenshot under "./errors." folder.

#### Parameter:
1. `task` - the current task that is running.
2. `error` - error message (default to '').

#### Return:
- A string representing the screenshot file name.
- `None` - EXCEPTION occurred.

## `findWindow(windowName)`

Find a displayed window in 15 second with 5 tries.

#### Parameter:
1. `windowName` - a windows to be found displayed.

#### Return:
- `non-Zero` - representing the window's HD.
- `0` - failed to find the window and will save a screenshot.
- `None` - EXCEPTION occurred.

## `changeDisplayDirection(deviceIndex, angle)`

Rotate the Display Screen's Direction

#### Parameter:
1. `deviceIndex` - display device index
2. `angle` - angle to be rotated

#### Return:
- `True` - succeed in rotating the screen.
- `False` - failed to rotate the screen.

## `hasDisplayDevice(deviceIndex)`

 Check whether the screen device represented by the index is connected

#### Parameter:
- `deviceIndex` - the index representing a screen monitor

#### Return:
- `True` - the index is valid the screen monitor exist
- `False`

## [_utils.py_](/docs/source_code/lib/utils.md)

A module that can read and write JSON files, search files, and force to kill a process in _Windows System_.

#### Modules Utilized

##### External modules:
`os`, `sys`, `re`, `subprocess`, `json`, `logging`

##### Local modules:
`lib.logger`

## `searchFile(pathname, filename)`

Return all matched files under a specific path.

#### Parameter:
1. `pathname` - a specific path to search for.
2. `filename` - a filename to search for (Regular Expression can be used).

#### Return:
- A list of sting representing all matched file names

## `killProgress(process)`

A function call a terminal and utilize CMD command to kill a progress.

#### Parameter:
1. `process` - a process to be forced to kill.

#### Return:
- `non-Zero` - succeed to call the terminal for killing the process.
- `0` - failed to open the terminal.
- `-1` - EXCEPTION occurred.

## `read_json(file)`

Read a .json file and return a json type.

#### Parameter:
1. `file` - a filename to be read as .json data.

#### Return:
- A Python's Data Object representing the data in the .json file.
- `None` - EXCEPTION occurred.

## `write_json(file, data, tar=None)`

Over-write the .json file with input data.

#### Parameter:
- `file` - a filename to be write.
- `data` - data to write in the .json file

#### Return:
- `1` - Succeed Over-Write
- `-1` - EXCEPTION occurred.

## `monitoring()`

**[NOT IN USED]** A small tool that can detect system RAM

## `printAll(data)`

Print everything in the data Object

## [_VK_CODE.py_](/docs/source_code/lib/VK_CODE.md)

A class having two dictionaries to represent VK_CODE. Mainly used for [_input.py_](/lib/input.py).

#### Modules Utilized

##### External modules:
`NewType`, `sys`, `time`, `random`,
`win32api`

## `VK_CODE()`

VK_CODE is a class having two dictionaries to represent VK_CODE

#### Fields:
- `_VK_CODE1` - a private fields representing the first set of VK codes
- `_VK_CODE2` - a private fields representing the second set of VK codes

#### `getVK_CODE1`

Return the first type of representation of VK_CODE

#### Return:
- The first type of representation of VK_CODE

#### `getVK_CODE2`

Return the second type of representation of VK_CODE

#### Return:
- The second type of representation of VK_CODE

----

# ./main/*

***Please check detailed specification in the original module file.***

## [_ProgramInfo.py_](/docs/source_code/main/ProgramInfo.md)

A class that shows this program interact-able screen and save all the user config settings.

## [scripts/*](/main/scripts/)

Individual automation scripts to be ran.

----

# ./resources/*

## [config_settings/*](/docs/source_code/main/config_settings.md)

Game's configuration files. Mainly used to change graphic and other in-game settings by directly calling the `.reg` registration files.

## [environments/*](/docs/source_code/main/environments.md)

Required system environments that should be installed.

## [keyassist/*](/docs/source_code/main/keyassist.md)

Executor Programs of assisting keyboard and mouse actions generated by [***TinyTask***](https://sites.google.com/view/tinytask/)

## [office/*](/docs/source_code/main/office.md)

Office documents to be open for Office Automation Testing

## [saves/*](/docs/source_code/main/saves.md)

Game's save files for Benchmarking or other purposes.

## [tl/*](/docs/source_code/main/tl.md)

JSON files for Localization

----

# Localization

## Chinese

[***programText_cn.json***](/resources/tl/programText_cn.json)

A JSON file that perform the Chinese language for the program interact-able screen.

## English

[***programText_en.json***](/resources/tl/programText_en.json)

A JSON file that perform the English language for the program interact-able screen.

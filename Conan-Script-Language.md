The game has its own script language for the game logic which:
* Displays the dialogs, items, background, etc...
* Loads maps, characters, etc...
* Controls the character movement
* Plays audio
* Has flow control elements like if-statements, jumps/jumping labels, parameters and waiting timer.
* And alot more...

## Dialog/Window Commands

Here are all the commands needed to create basic dialogs

***

**#WINDOW:**{Y-Position},{Window Type},{X-Position}

This command is used to create a new dialog window

There are 6 window types:
* 0 - Blue Selection Window
* 1 - Blue Selection Window
* 2 - Blue Dialog Window
* 3 - Red Selection Window
* 4 - Red Selection Window
* 5 - Green Selection Window
* 6 - Yellow Selection Window

There are 2 y-position values:
* 1 - Top
* 2 - Bottom

There are 2 x-position values:
* 1 - Left
* 2 - Right

_Example: #WINDOW:1,2,1_

***

**#WINDOW:**{Y-Position},{Window Type},{X-Position},{Y-Offset?},{X-Width},{Y-Height}

This command is used to create a new selection dialog window

There are 6 window types:
* 0 - Blue Selection Window
* 1 - Blue Selection Window
* 2 - Blue Dialog Window
* 3 - Red Selection Window
* 4 - Red Selection Window
* 5 - Green Selection Window
* 6 - Yellow Selection Window

There are 2 y-position values:
* 1 - Top
* 2 - Bottom

There are 2 x-position values:
* 1 - Left
* 2 - Right

y-offset values:
* 1 - 1 Line down
* 2 - 2 Lines down
* etc...

x-width values:
* 1 - 1 Character
* 2 - 2 Characters
* etc...

y-height values:
* 1 - 1 Line
* 2 - 2 Lines
* etc...

_Example: #WINDOW:0,5,1,2,15,6_

***

**#SPEECH:**{Window Index},{Tail Type}

This command is used to change/add the speech bubble tail to the dialog window

There are 3 window indices:
* 0 - Selection Window
* 1 - Top Window
* 2 - Bottom Window

There are 3 tail types:
* 1 - Speech tail (without outline) ![](https://github.com/derplayer/Conan-Explorer/blob/master/wiki/images/tail_1.png)
* 2 - Speech tail ![](https://github.com/derplayer/Conan-Explorer/blob/master/wiki/images/tail_2.png)
* 3 - Thinking tail ![](https://github.com/derplayer/Conan-Explorer/blob/master/wiki/images/tail_3.png)

_Example: #SPEECH:1,2_

***

**#REACT:**{Y-Position?},{X-Position},{Character Index},{Reaction Index}

This command is used to display a reaction face next to the window

There are ? character indices:
* 0 - Conan?
* 1 - ???

There are ? reaction indices:
* 0 - ???
* 1 - ???

There are 3 y-position values:
* 0 - ?
* 1 - Top
* 2 - Bottom

There are 2 x-position values:
* 1 - Left
* 2 - Right

_Example: #REACT:2,2,0,16_

***

**#MOUTH:**{Bool}

This command is used to set the mouth of the reaction

There are 2 possible values:
* ON - True for moving mouth
* OFF - False for not moving mouth

_Example: #MOUTH:ON_

***

**#MESSAGE:**{Window Index}

This command is used to start changing a dialog window's text with the given window index

There are 3 window indices:
* 0 - Selection Window
* 1 - Top Window
* 2 - Bottom Window

_Example: #MESSAGE:1_

***

**#CLEAR:**{Component Name}, ...

This command is used to clear the reactions and windows

There are 5 component names:
* WIN0 - Selection Window
* WIN1 - Top Window
* WIN2 - Bottom Window
* REACT1 - Top Reaction
* REACT2 - Bottom Reaction

_Example: #CLEAR:REACT1,WIN1_

## Message Sub-Commands

The **#MESSAGE:** command has multiple sub-commands to control how the text should be displayed or other things like playing a voice sample, changing the reaction, changing the mouth and the speech bubble tail.

***

**%VOICE(**{Sample Index}**):**

This command plays a voice sample

***

**%SPEECH(**{Window Tail}**):**

This command changes the windows speech bubble tail

***

**%REACT(**{Reaction Index}**):**

This command changes the reaction face

***

**%MOUTH(**{Bool}**):**

This command changes the mouth of the reaction

***

**%LF():**

This command does a line-feed operation, needs to be used at the end of the line

***

**%KW():**

This command is used at the end of a dialog message, it's use is not clear atm

***

**%CLR():**

This command is used to clear the dialog text

***

**%COL(**{Color Index}**):**

This command sets the text color for the text after this command

There are 15(+1) colors:
* 0 - Transparent
* 1 - White (255, 255, 255)
* 2 - Blue (0, 0, 248)
* 3 - Red (248, 0, 0)
* 4 - Cyan (0, 248, 248)
* 5 - Yellow (255, 255, 0)
* 6 - Green (0, 248, 0)
* 7 - Dark Blue (0, 0, 80)
* 8 - Dark Red (96, 0, 0)
* 9 - Grey (144, 144, 144)
* 10 - Light Dark Blue (0, 0, 160)
* 11 - Dirty Yellow (192, 168, 0)
* 12 - Light Dark Cyan (0, 176, 192)
* 13 - Light Dark Yellow (192, 192, 0)
* 14 - Light Dark Green (0, 160, 0)
* 15 - Light Dark Red (192, 0, 0)

_Example: %COL(1):_

***

**%SEL():**

This command is used to start a selection list

***

**Selection List Entry**


An entry for the selection list looks like this:
{Condition},{Jump Label},{Display Text}

If the condition is "ON" the selection entry will always be shown:

_Example 1: ON,C101_01,バカ_

Another condition value could be a parameter, if it is 1 it will be shown:

_Example 2: F102_001,C106_024,早紀について_

You can also use basic operators like >, <, <=, >=

_Example 3: F106_006>=1,C106_028,父親について_

***

**%END():**

This command is used to end a selection list

***

**%ME():**

This command is used to end the **#MESSAGE:** command

## Flow Control

The game uses jump labels, if statements to jump to those jump labels, and parameters to save the decisions

***

**#LABEL:**{Label Name}

This command creates a new jump label where you can jump to

_Example: #LABEL:C106_024_

***

**#PARA:**{Parameter Name}={Parameter Value}

This command sets an already existing parameters value or creates a new parameter with that value

_Example: #PARA:F106_004=1_

***

**#WAIT:**{Time in seconds}

This command is used to create for waiting a certain amount of seconds

_Example: #WAIT:30_

***

**#IF:**{Condition},{Jump Label}

This command is used to check for a condition and if the condition is true it will jump to the given jump label

_Example: #IF:F101_002>=1,C101_011C_

***

**#JUMP:**{Jump Label}

This command straight up just jumps to the given jump label

_Example: #JUMP:C101_01_
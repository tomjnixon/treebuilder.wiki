**If you know what this is about and just want to start playing, please read [the rules](https://github.com/tomjnixon/treebuilder/wiki/Getting-Started#the-rules) first!**

The tree is programmable; you can use the web interface to write code that controls it.

Going to the treebuilder home page will show a list of all the sketches people have written so far. The tree cycles through all the enabled sketches, showing the output of each for 1 minute.

Clicking 'show on tree' will cause the tree to switch to that sketch.

## Creating a new Sketch

From the home page, press 'new'; this will take you to the sketch editor, where you can write code to run on the tree.

![Edit Page](https://raw.githubusercontent.com/tomjnixon/treebuilder/master/docs/edit_screenshot.png)

The left pane shows a preview of what this sketch will look like when it's running on the tree; you can drag this to rotate, and use the scroll wheel to zoom in and out.

The right pane contains the code. Try editing something (change the speed variable, for example), and press 'preview' to see what effect it had. If you make a mistake, a list of errors will be shown; an error message starting with something like `/tmp/PD1YaR.cpp:22:11: error...` means the error is on line 22.

When you're done, press 'save' to save it, then 'enable' to put it in the list of sketches being shown on the tree; a sketch can only be enabled if the saved version has no errors.

## The Code

The code is very similar to an arduino sketch; use their [reference](https://www.arduino.cc/en/Reference/HomePage) as a guide.

A sketch consists of at least two functions, `setup`, and `loop`. `setup` is called whenever the sketch starts, and `loop` is called repeatedly until it's time for the next sketch.

The setup function should initialise any global variables to be used by `loop`.

Loop should read the current time using the [`millis`](https://www.arduino.cc/en/Reference/Millis) function, and update the color of each of the LEDs by calling the [`setPixel`](https://github.com/tomjnixon/treebuilder/blob/master/apps/treebuilder/priv/compile/pattern.h#L8-L9) function for each LED. There are [`num_leds`](https://github.com/tomjnixon/treebuilder/blob/master/apps/treebuilder/priv/compile/leds.h#L13) LEDs to update. To update the tree with the new colors, `show()` must be called. See the [API](https://github.com/tomjnixon/treebuilder/wiki/API) page for details.

Sketches are straight C++ code, so unlike arduino functions must be defined before they can be used.

To access math functions, you add `#include <math.h>` to the top of the file. To access `rand` and friends, add `#include <stdlib.h>`. This is unfortunate and will be fixed 'soon'.

## The Rules

1. The tree can be seen by a lot of people; if you're going to leave a sketch enabled while you're not looking at it, it should probably be "gently pulsating" rather than "hardcore disco".
2. Put your name in a comment at the top of the sketch, and give it descriptive, imaginative, or at least unique name.
3. Infinite loops and busy waiting do not work; it will probably crash your web browser and will not work properly on the tree (however this can easily be fixed!).
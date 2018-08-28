# PySimpleGUI Wiki

If you're looking for the latest documentation:

[Tutorial](https://pysimplegui.readthedocs.io/en/latest/tutorial/)

[Cookbook](https://pysimplegui.readthedocs.io/en/latest/cookbook/)

[Full Documentation](https://pysimplegui.readthedocs.io/en/latest/)

# Master Branch - Recent Changes

Last Master Branch merge - Aug 28

To get the latest, just download the single file: `PySimpleGUI.py `from the Master branch and include it with your project files.

## Canvas Element
This Element is the first that openly exposes tkinter internals.  Now you can get a Canvas Element, used tkinter to draw on the canvas and show it in your form.  This Element was used to create the Matplotlib demos.

## Frame Element
Like the Canvas Element this element exposes the a tkinter widget.  In this case it's a Frame widget.  Use it however you want using tkinter calls and then refresh your form to have it displayed.

## Padding Added to All Elements
It's possible to change the padding around elements at the pixel level.  Each element has a parameter `pad` that represents the padding that will be used around the element.  Now it's possible to perfectly line up elements.

## Files Browse Button
If you want to open multiple files using a Browse button you can do so using the `FilesBrowse` button call instead of calling`FileBrowse`.  The list of files that is filled into the 'target' InputText element is a string of the selected files separated by ;'s.   This mechanism may change in the future, but for now that's how it work.

## More Button Settings

Buttons now have their own default size.  Previously Button Elements defaulted to the default Element size which is generally (40, 1), a value way too big for buttons.  The result is that the caller almost always ended up specifying a size on their buttons.  

Changing the default Button Element size can be done in 2 places. Call `SetOptions` with the parameter `button_element_size`.  To set the default size for buttons at the form level, specify `default_button_element_size` in the call to `FlexForm`, when the form is created.

As previously mentioned, the default button color is no longer white on blue.  It's whatever the system setting is.


## Fixes For Mac
The Mac struggles with button colors!  Needed to set the default button color to be the system default color for buttons.  Windows and Linux machines don't seem to have this problem.  The net effect is one some people have been asking for.... Button colors now default to the system color scheme.  You can always call `SetOptions` or `ChangeLookAndFeel` at the top of your script if you're not happy with the new gray buttons.

## Listbox Select Capture

This turned out to be a **really cool** feature!  It is used in the Demo_Matplotlib_Multiple.
![matplotlib](https://user-images.githubusercontent.com/13696193/44751763-09009300-aae7-11e8-91dc-76a01b5fbaa1.jpg)

The way it works is that as soon as the user clicks on one of the items in the Listbox on the left, the form returns immediately.  When the form returns, you simply handle it just like a button was pressed.  The value of the Listbox can be read from the return values.

Enabling the Listbox immediate return feature is done in the Listbox Element itself.  The parameter `select_submits` indicates that anytime an item is chosen from the list, then the form 'submits' or returns to the caller. 

Reading the value of the Listbox is done in exactly the same was as if a button was clicked.  The value will be returned in the list or dictionary of return values along with a button value of '' (an empty string).

## Matplotlib Integration & Demos
This is another fun one!  You'll need to add a little bit of "helper" code to your Matplotlab or Pyplot code in order to hook it up to PySimpleGUI.  Check out the file `Demo_Matplotlab_Multiple.py` or `Demo_Matplotlib.py` for a demonstration on how to wire it all up.

There is also an animated demo called `Demo_Matplotlib_Animated.py`.

![matplotlib animated](https://user-images.githubusercontent.com/13696193/44752177-49acdc00-aae8-11e8-9f38-499664f51abc.jpg)


## Spiffy demo of a PDF viewer
Thanks to Jorj McKie for creating a PDF viewer based on PySimpleGUI.  It takes advantage of these new keyboard features, the `InputText.Update` and the `Image.Update`

## MIDI Playback Demo
Added a new Demo Application -  MIDI file player using the `mido`  MIDI package.


![midi player with progress](https://user-images.githubusercontent.com/13696193/44592440-957d1f80-a78e-11e8-998a-620066c25625.jpg)



## PNG File View Demo
Added a new Demo Application - PNG File Viewer

## Chatterbot GUI Front End
GUI for both the training and the chat operations for the [Chatterbot Machine Learning program](https://github.com/gunthercox/ChatterBot).

![chatterbot training](https://user-images.githubusercontent.com/13696193/44613284-883c5100-a7df-11e8-9836-324a4b869d6a.jpg)


![chatterbot chat window 3](https://user-images.githubusercontent.com/13696193/44613285-883c5100-a7df-11e8-86bb-d605c9c9e9c8.jpg)



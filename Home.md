# PySimpleGUI Wiki

If you're looking for the latest documentation:

[Tutorial](https://pysimplegui.readthedocs.io/en/latest/tutorial/)

[Cookbook](https://pysimplegui.readthedocs.io/en/latest/cookbook/)

[Full Documentation](https://pysimplegui.readthedocs.io/en/latest/)

# Master Branch - Recent Changes

Last Master Branch merge - Aug 27

To get the latest, just download the single file: `PySimpleGUI.py `from the Master branch and include it with your project files.


## Keyboard capture
In addition to button presses, forms can return individual key presses.  It can be used, for example, to detect the page-up and page-down keys for a PDF viewer.  To use this feature, there's a boolean setting in the FlexForm call return_keyboard_events that is set to True in order to get keys returned along with buttons.


    import PySimpleGUI as sg  
      
    # Recipe for getting keys, one at a time as they are released  
    # If want to use the space bar, then be sure and disable the "default focus"  
      
    with sg.FlexForm("Keyboard Test", return_keyboard_events=True, use_default_focus=False) as form:  
        text_elem = sg.Text("", size=(18,1))  
        layout = [[sg.Text("Press a key or scroll mouse")],  
                  [text_elem],  
                  [sg.SimpleButton("OK")]]  
      
        form.Layout(layout)  
        # ---===--- Loop taking in user input --- #  
      while True:  
            button, value = form.ReadNonBlocking()  
      
            if button == "OK"  or (button is None and value is None):  
                print(button, "exiting")  
                break  
            if button is not None:  
                text_elem.Update(button)

You want to turn off the default focus so that there no buttons that will be selected should you press the spacebar.  

### Realtime Keyboard Capture
Use realtime keyboard capture by calling 

    import PySimpleGUI as sg  
      
    with sg.FlexForm("Realtime Keyboard Test", return_keyboard_events=True, use_default_focus=False) as form:  
        layout = [[sg.Text("Hold down a key")],  
                  [sg.SimpleButton("OK")]]  
      
        form.Layout(layout)  
      
        while True:  
            button, value = form.ReadNonBlocking()  
      
            if button == "OK":  
                print(button, value, "exiting")  
                break  
		    if button is not None:  
                print(button)  
            elif value is None:  
                break

### Default Focus Control
Normally PySimpleGUI will set the focus for you.  In some forms you don't want any buttons to have focus.  To turn off the automatic focus feature, set` use_default_focus=false` in the call to `FlexForm`.

## InputText Element Update Method
New `Update `method for the `InputText` element.  Use it to "refresh" a persistent form (one that stays open).  The value in the input field will change to the value in the call to `Update`.

## Mouse Scroll Wheel
When keyboard key events are turned on, so is the mouse scrollwheel.  The scrollwheel is returned through the `button` return code.  The two values returned are: `MouseWheel:Up` and `MouseWheel:Down`

## Image Update Method
Can change the image in a form that remains open after a button click.  An example application is an image viewer.  If you want to change the image being displayed, use `.Update` to change the image.  Also can make a new `PhotoImage` if the type passed in is `bytes`.

## Persistent form bug fix
There was a bug where no return values were being sent when a form remained open.

## Spiffy demo of a PDF viewer
Thanks to Jorj McKie for creating a PDF viewer based on PySimpleGUI.  It takes advantage of these new keyboard features, the `InputText.Update` and the `Image.Update`

## Text Justification Setting in FlexForm

It's now possible to control the justification setting for text elements at the form level. 

    form = sg.FlexForm('Title',text_justification='right')


There is a hierarchy in terms of which setting will get used.  If the Text Element has a justification setting, then that will be used.  If not, then if the form level justification is set that will be used.  And finally, if not that, then the package-level justification is used (set using the `ChangeLookAndFeel`)

## SaveAs Button and Button Type

    FileSaveAs()
    SaveAs()

Use the element `FileSaveAs` or `SaveAs` to get this pre-defined button. It operates in the same way as the `FileBrowse` element.

## More Shortcuts
More shortcut buttons:

    Exit()
    Save()

## Scrollbar on Listbox
Finally have working scrollbars on Listbox Elements and fixed the sizing problem on Output elements.

## Listbox, Text, Button Elements - Update method
Can now update these Elements on the fly using the Update call.

## Text wrapping changes
Text wrapping, particularly in MsgBoxes has been a little off.  The size of the Window tended to be larger than needed.

Made changes that should tighten up all forms with Text that is determining the size of the form.

## MIDI Playback Demo
Added a new Demo Application -  MIDI file player using the `mido`  MIDI package.


![midi player with progress](https://user-images.githubusercontent.com/13696193/44592440-957d1f80-a78e-11e8-998a-620066c25625.jpg)



## Get Methods
Added a Get method to Checkbox, TextInput, Multiline Elements so that fields can be polled without reading the entire form.

## PNG File View Demo
Added a new Demo Application - PNG File Viewer

## Chatterbot GUI Front End
GUI for both the training and the chat operations for the [Chatterbot Machine Learning program](https://github.com/gunthercox/ChatterBot).

![chatterbot training](https://user-images.githubusercontent.com/13696193/44613284-883c5100-a7df-11e8-9836-324a4b869d6a.jpg)


![chatterbot chat window 3](https://user-images.githubusercontent.com/13696193/44613285-883c5100-a7df-11e8-86bb-d605c9c9e9c8.jpg)

## Progress Bar Update Method

Can now update the **range** for a Progress Bar element.  Specify the new range in the same call that's use to Update the counter.  This is handy for creating a progress bar when you don't yet have all of the data to set it up correctly (i.e. the max value).


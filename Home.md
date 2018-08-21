# PySimpleGUI Wiki

If you're looking for the latest documentation:

[Tutorial](https://pysimplegui.readthedocs.io/en/latest/tutorial/)

[Cookbook](https://pysimplegui.readthedocs.io/en/latest/cookbook/)

[Full Documentation](https://pysimplegui.readthedocs.io/en/latest/)

## Dev-Lastest Contents

New developments that you'll find in the Dev-Lastest branch!
To get them, just download the single file: `PySimpleGUI.py `from this branch and include it with your project files.


### Keyboard capture
In addition to button presses, forms can return individual key presses.  It can be used, for example, to detect the page-up and page-down keys for a PDF viewer.  To use this feature, there's a boolean setting in the FlexForm call return_keyboard_events that is set to True in order to get keys returned along with buttons.

`import PySimpleGUI as sg`

`# Recipe for getting keys, one at a time as they are released`
`# If want to use the space bar, then be sure and disable the "default focus"`

`with sg.FlexForm('Keyboard Test', return_keyboard_events=True, use_default_focus=False) as form:`
    `text_elem = sg.Text('', size=(12,1))`
    `layout = [[sg.Text('Press a key')],`
              `[text_elem],`
              `[sg.SimpleButton('OK')]]`

    `form.Layout(layout)`
    `# ---===--- Loop taking in user input --- #`
    `while True:`
        `button, value = form.Read()`

        `if button == 'OK':`
            `print(button, 'exiting')`
            `break`
        `if button is not None:`
            `text_elem.Update(button)`
        `else:`
            `break`

You want to turn off the default focus so that there no buttons that will be selected should you press the spacebar.  

### Realtime Keyboard Capture
Use realtime keyboard capture by calling 

`import PySimpleGUI as sg`

`with sg.FlexForm("Realtime Keyboard Test", return_keyboard_events=True, use_default_focus=False) as form:`
    `layout = [[sg.Text("Hold down a key")],`
              `[sg.SimpleButton("OK")]]`

    `form.Layout(layout)`

    `while True:`
        `button, value = form.ReadNonBlocking()`

        `if button == "OK":`
            `print(button, value, "exiting")`
            `break`
        `if button is not None:`
            `print(button)`
        `elif value is None:`
            `break`

### Default Focus Control
Normally PySimpleGUI will set the focus for you.  In some forms you don't want any buttons to have focus.  To turn off the automatic focus feature, set` use_default_focus=false` in the call to `FlexForm`.

### InputText Element Update Method
New `Update `method for the `InputText` element.  Use it to "refresh" a persistent form (one that stays open).  The value in the input field will change to the value in the call to `Update`.

### Mouse Scroll Wheel
When keyboard key events are turned on, so is the mouse scrollwheel.  The scrollwheel is returned through the `button` return code.  The two values returned are: `MouseWheel:Up` and `MouseWheel:Down`

## Persistent form bug fix
There was a bug where no return values were being sent when a form remained open.

## Spiffy demo of a PDF viewer
Thanks to Jorj McKie for creating a PDF viewer based on PySimpleGUI.  It takes advantage of these new keyboard features and the InputText.Update

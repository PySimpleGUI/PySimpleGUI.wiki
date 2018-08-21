# PySimpleGUI Wiki

New developments that you'll find in the Dev-Lastest branch!
To get them, just download the single file: `PySimpleGUI.py `from this branch and include it with your project files.

## Dev-Lastest Contents

### Keyboard capture
In addition to button presses, forms can return individual key presses.  It can be used, for example, to detect the page-up and page-down keys for a PDF viewer.  To use this feature, there's a boolean setting in the FlexForm call return_keyboard_events that is set to True in order to get keys returned along with buttons.

`import PySimpleGUI as sg`

`# Recipe for getting keys, one at a time as they are released`
`# If want to use the space bar, then be sure and disable the "default focus"`

`with sg.FlexForm('Realtime Keyboard Test', return_keyboard_events=True, use_default_focus=False) as form:`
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

You want to turn off the default focus when using keys or else the space bar can act as a button press.

### Turn off default focus
As mentioned above, it's a parameter to the FlexForm call.
Normally PySimpleGUI will automatically choose a 'focus' for you if you failed to set one. It's usually the first button.  Sometimes you don't want a focus at all and this parameter enables that.

### Realtime keyboard capture
Same settings to create one of these forms as the blocking example.  The difference is in how you call to display and get your values. Because you want a non-stop stream of values, `ReadNonBlocking` is called instead of `Read`.


`import PySimpleGUI as sg`

`# Recipe for getting a continuous stream of keys when using a non-blocking form`
`# If want to use the space bar, then be sure and disable the "default focus"`

`with sg.FlexForm('Realtime Keyboard Test', return_keyboard_events=True, use_default_focus=False) as form:`
    `layout = [[sg.Text('Hold down a key')],`
              `[sg.SimpleButton('OK')]]`

    `form.Layout(layout)`
    `# ---===--- Loop taking in user input --- #`
    `while True:`
        `button, value = form.ReadNonBlocking()`

        `if button == 'OK':`
            `print(button, value, 'exiting')`
            `break`
        `if button is not None:`
            `print(button)`
        `elif value is None:`
            `break`








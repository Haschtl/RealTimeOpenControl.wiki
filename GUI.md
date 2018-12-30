![overview2](https://github.com/Haschtl/RealTimeOpenControl/blob/master/screenshots/overview2.png)

**TITLEBAR**

- *Delete data*: Deletes all existing data.
- Open new plot window
- System bar:
  - File:
    - Load, save session
    - Import, export data
    - Activate/deactivate Minimize to SystemTray
    - Exit
  - Devices:
    - Add/remove device : Download device-plugins from the RTOC-Repository
  - Network:
    - TCP-Server : Start TCP-Server, quit and set password
    - HTML server : Start and stop HTML server (running on port 5006)
    - Telegram-Bot : Activate telegram bot and enter token
  - Subwindows: Show/Hide Dock-windows
  - Language: Language selection
  - Help: Info and Help

**RED**: Device overview (list of all plug-ins).

- Every plugin can be started and stopped with one click. 
- If the device has a GUI, this can be found either in the plugin docking window, on the arrow of the plugin button, or in a separate window.

**Dark BLUE**: Plugin dock-window

**GREEN**: Overview of received signals

- Clicking sets whether signal is plotted (green) or hidden (red).
- To the right of the signal button is the most current value. Becomes orange, if no value came for 2 seconds (config.json)
- Using the drop-down menu the plot can be moved, scaled, deleted, renamed, paused and styles applied.
- The ToolTip for MouseOver shows the recording duration, the estimated total duration and the number of measured values.

**LILA**: Plot view (plot is zoomable and scalable)

- Mouse click on plot lines shows signal name
- Rectangle: Creates an interactive rectangle measurement tool in the plot.
- Crosshair*: Displays values at mouse position
- Cut Tool: Two moveable vertical lines to define an area that then serves as an intersection for signals.
- view button
- Pause plot*: Pauses the plot.

**YELLOW**: Script area for editing and executing scripts

- Load script button to open a script file
- Save a script (Ctrl+S) to save a script
- Help button with overview of available functions, signals, plugins (click on elements to insert them in the script input area)
- Once-start button to execute the script once only
- Start/Stop button for starting and stopping scripts
  - The trigger mode can be changed in the drop-down menu (see below).
- Below the script input area
- In the lower bar, a new document can be opened with "+" (right click: close).

**LIGHT BLUE**: Event area

- Events of all signals are displayed here
- Filter function to filter by text or by event priority (message, warning, error)

### Trigger menu

![scriptWidget](https://github.com/Haschtl/RealTimeOpenControl/blob/master/screenshots/scriptWidget.png)

**Samplerate-Triggered**: Script is executed in specified frequency

**Signal Triggered**: Script is executed when a new value is added to a signal that can be selected in the list (from PlugIns/Devices).

### Signal menu

![signalWidget](https://github.com/Haschtl/RealTimeOpenControl/blob/master/screenshots/signalWidget.png)

- Delete signal
- Pause plot: Pauses only this signal, no new values of the signal are displayed.
- export as CSV: export this signal as CSV file
- Trim Signal: Create a trimmed copy of the signal (works only with Tools->Cut-Tool enabled)
- Duplicate Signal
- Show/Hide Signal Events
- Show/Hide Label: Show/hide the label to the right of the plot line.
- Time signal: Enabled, is subtracted from each X value when plotting time.time()
- Modification area:
  - X,Y Offset and scaling
  - Swap X-Y values
  - Rename Signal
  - Changes are not applied until "Apply" is pressed.

### Modify plot

![plotView](https://github.com/Haschtl/RealTimeOpenControl/blob/master/screenshots/plotView.png)

- Customize Grid
- Invert plot display
- Show/hide legend
- Show/hide flashing indicators for new signal values next to the signal buttons
- Show/hide signal labels to the right of the plot line
- Timeline: Changes the label of the X-axis from seconds, minutes to decimal.
- Time signal: Enabled, is subtracted from each X value when plotting time.time() (can also be changed individually for signals)
- Global X-Offset: Global X-offset (e.g.: for old measurement series)
- Plot Rate: Update rate of the plot window (decisive performance factor)



### Modify plotstyles

![plotStyleEdit](https://github.com/Haschtl/RealTimeOpenControl/blob/master/screenshots/plotStyleEdit.png)
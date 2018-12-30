## General information

Own scripts can be used during the runtime:

- modify the measurement data
- Adjusting plugin parameters and calling functions
- Create new signals
- manual and automatic controlling, ...

In general, you write a Python script like any other, you can import libraries, etc. However, you should pay attention to performance.

[RTOC provides an own library for scripts.](ScriptLibrary)

#### Trigger

Scripts are executed in two different ways (can be selected from the drop-down menu of the "Start" button):

- Samplerate-Triggered: script is executed in Samplerate
- Signal-Triggered: Script is executed when a new measured value is received for a selected signal. In this case, the measured values of triggered signals can still be modified.



| Default-functions                                            |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `stream(y=[0], sname=["noName"], dname=self.devicename, unit=[""], x=[time.time()])` | Callback function that passes data to the logger. This function streams data, so it has to be executed more often to get a curve. <br /> y = [0,1, ...], each element of the list corresponds to its own signal <br /> `sname` = [' Signal0 ',' Signal1 ', ...], name for each signal <br /> `dname` = device name (default:` self.devicename`) <br /> `unit` = unit of signals: [' V ' , 'mA', ...] <br /> `x` = X data, if these are not to be generated automatically by the logger. If `x = None`, the logger will set X time` time.time() `. <br /> **Important: y, dname, unit, and x must be the same length when these arguments are set** |
| `plot(x=[],y=[], sname="noName", dname="noDevice", unit="", hold="off", autoResize = False)` | `x`= X-Values. If `x=None`, the indices of the Y-values serve as X-values<br />**Important: y and x must have the same length**. <br /> `hold='off'`: 'off' to override exiting signal, 'on' to append to existing signal, 'mergeX' to merge all x-values, 'mergeY' to merge all y-values<br />`autoResize=False`: Dis/Enable automatic resizing of recording length.|
| `print("Text")`                                              | Outputs "Text" in the console                                |
| `event(text="", sname="noName", dname = "noDevice", x=clock, priority=0)` | Creates an event at the specified time. With the optional parameter x a manual time can be set. Priority indicates the importance (0-2) |
| `trig CONDITION:`<br />         print("Triggered")           | Use, like `if CONDITION, only that the code is only executed when changing from False to True and not every time True. |
| `global VARNAME = 0`                                         | Initializes a global variable that is only initialized at the first call and is then available with `global.VARNAME` in the script. |
| `clearData()`                                                | Deletes all data                                             |
| `exportData(Filetype="json",filename=AUTO)`                  | Exports the current data                                     |

| Referencing signals            |                                                              |
| ------------------------------ | ------------------------------------------------------------ |
| `[x],[y] = Device.Signalname`  | Corresponds to the signal, i.e. [x],[y]<br /> (can be read and written!) |
| `[x] = Device.Signalname.x`    | Corresponds to the X-values of the signal.                   |
| `[y] = Device.Signalname.y`    | Corresponds to the Y-values of the signal                    |
| `c = Device.Signalname.latest` | Corresponds to the latest Y-value of the signal.             |
| `Device.FUNCTION()`            | Corresponds to a function defined in the PlugIn              |
| `Device.PARAMETER`             | Corresponds to a parameter of the PlugIn                     |

| Default-Streams |               |
| --------------- | ------------- |
| `clock`         | = time.Time() |
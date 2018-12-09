In the script area, the RTOC library is imported by default and can be used.

All return-values of type list are Numpy arrays.

`import RTOC.data.scriptLibrary as rtoc` 

| RTOC Library                                                 |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `[x],[y] = rtoc.resample([x],[y], n=maxLength)`              | Resamples a signal to the specified length                   |
| `[x],[y] = rtoc.resampleFourier([x],[y], n=maxLength)`       | Resamples a signal to the specified length with Fourier transformation |
| `[x],[y] = rtoc.runningMean([x],[y], n=40)`                  | Create a running mean of signal                              |
| `y = rtoc.mean([x],[y], n=5)`                                | Calculates the mean value of the signal Y values             |
| `[x],[[y1,y2,...] = rtoc.combine([[x1],[y1],[x2],[y2],...], n=maxLength)` | Brings multiple signals to the same sample rate and with the same start and end times (cropped). <br /> **Extremely useful if you want to make calculations with several signals with different length** |
| `dy = d(x,y)`                                                | Returns the current derivative of a signal.                  |
| `[x],[y] = rtoc.diff(x,y)`                                   | Returns the derivative of an entire signal.                  |
| `[x],[y] = rtoc.norm([x],[y],max=1, min=0, oldMin=None, oldMax=None)` | Scales a signal to a defined range from min=0 to max=1. oldMin and oldMax can be used to define the original range that is to be scaled to the new range. |
| `yset, (newI) = PID(x,y, des, kp=1, ki=0, kd=0, initI=None)` | Returns the controlled variable. <br />`(x,y)` corresponds to the measurement signal <br />`des` corresponds to the setpoint value <br />`kp, ki, kd` the control parameters are <br />special case ki: <br />initI must correspond to the previous I value (integrator). To do this, the KI value is returned as (newI). This must be stored in a global variable |
| `[x],[y],[params] = rtoc.lsfit(x,y, FUNCTION, x0=None,N=None)` | Fitting with the method of least squares<br/>FUNCTION is a function. 
`x0` corresponds to the initial parameters for the fitting 
`n` corresponds to the number of data points of the returned signal
`[params]` are the determined optimized parameters for the given function

Predefined functions with FUNCTION =`'linear'` or `'quad'` for linear or square fitting |
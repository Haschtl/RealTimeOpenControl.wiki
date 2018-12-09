Im Skriptbereich wird standartmäßig die RTOC-Library importiert und kann verwendet werden.

Alle Rückgaben als Liste werden als Numpy-Array zurückgegeben.

`import data.scriptLibrary as rtoc` 

| RTOC Library                                                 |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `[x],[y] = rtoc.resample([x],[y], n=maxLength)`              | Resamplet ein Signal auf die angegebene Länge                |
| `[x],[y] = rtoc.resampleFourier([x],[y], n=maxLength)`       | Resamplet ein Signal auf die angegebene Länge mit Fourier-Transformation |
| `[x],[y] = rtoc.runningMean([x],[y], n=40)`                  | Erzeuge ein laufendes Mittel des Signals                     |
| `y = rtoc.mean([x],[y], n=5)`                                | Berechnet den Mittelwert der Signal-Y-Werte                  |
| `[x],[[y1,y2,...] = rtoc.combine([[x1],[y1],[x2],[y2],...], n=maxLength)` | Bringe mehrere Signale auf die gleiche Samplerate und mit gleichen Start- und Endzeiten (werden zugeschnitten). <br />**Äußerst nützlich, wenn man mehrere Signale miteinander verrechnen möchte** |
| `dy = d(x,y)`                                                | Gibt die aktuelle Ableitung eines Signals zurück             |
| `[x],[y] = rtoc.diff(x,y)`                                   | Gibt die Ableitung eines ganzen Signals zurück               |
| `[x],[y] = rtoc.norm([x],[y],max=1, min=0, oldMin=None, oldMax=None)` | Normiert ein Signal auf festgelegten Bereich von min=0 bis max=1. Mit oldMin und oldMax kann der ursprüngliche Bereich festgelegt werden, der in den neuen Bereich normiert werden soll. |
| `yset, (newI) = PID(x,y, des, kp=1, ki=0, kd=0, initI=None)` | Gibt die Regelgröße zurück. <br />`(x,y)` entspricht dem Messsignal<br />`des` entspricht dem Sollwert<br />`kp, ki, kd` sind die Regelparameter<br />Spezialfall ki: <br />initI muss dem vorherigen I-Wert entsprechen (Integrator). Dazu wird der KI wert als (newI) zurückgegeben. Dieser muss in einer globale Variable gespeichert werden |
| `[x],[y],[params] = rtoc.lsfit(x,y, FUNCTION, x0=None,N=None)` | Fitting mit der Methode der kleinsten Quadrate<br/>FUNCTION ist eine Funktion. <br/>`x0` entspricht den Inititalparametern für das Fitting <br/>`n` entspricht der Anzahl Datenpunkte des zurückgegebenen Signals<br/>`[params]` sind die ermittelten optimierten Parameter für die angegebene Funktion<br/><br/>Vordefinierte Funktionen mit FUNCTION =`'linear'` oder `'quad'`  für lineares bzw. quadratisches Fitting |
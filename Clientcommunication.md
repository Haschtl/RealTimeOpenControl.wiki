# Communication with TCP

## TCP Port: 5050 (by default)

The TCP connection can be encrypted with AES password. The JSON-Dict to be sent and received will be end-to-end-encrypted. This is integrated in the Python example below.

The communication has following format:

```
b'<Length(JSON)>,<Length(TAG)>,<Length(Nonce)>\n'
b'<AES-Tag><AES-Nonce><JSON>'
```

Before sending the content, the content-length is sent in one line. This includes the JSON-size, Tag-size and Nonce-size. The length is the length of bytes of each part, where TAG and Nonce are only used in AES-encrypted-communication.

A simple example for non-encrypted-communication is this:

```
b'21,0,0\n'
b'{getSignalList: True}'
```



The content is formatted as a JSON file (Python: dict) with the following keys (all optional):

| `plot = False`                                               | `True`: x and y data are plotted as one signal<br />`False`: x and y data are signals in pairs |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `x = [0,1,2,3,4,5]`                                          | X data to be sent. If x is not set and plot = False time.time() is set as x-value. If plot = True, the indices of the y data are used. |
| `y = [1,2,3,4,5,6]`                                          | Y-data to be sent.                                           |
| `sname = ["signalname"]`                                     | List of signal names with plot = False, only one element with plot = True |
| `dname = "devicename"`                                       | Device name to be transmitted.                               |
| `unit = "unit"`                                              | signal unit                                                  |
|                                                              |                                                              |
| `event = {text = "", dname='', sname='', x=clock, priority=0}` | Create an event. (see plugin)                                |
|                                                              |                                                              |
| `getLatest= True`                                            | If `getLatest=True`, RTOC returns a Dict of the most current measured values. The signal names are the keys. |
| `getSignalList = True`                                       | If `getSignalList=True`, RTOC returns a list of signal names. |
| `getEventList = True`                                        | If `getEventList=True`, RTOC returns a list of all events.   |
| `getPluginList = True`                                       | If `getPluginList =True`, RTOC returns a Dict of the plugins containing the plugin functions, parameters and the status of the plugin. |
| `getEvent = ['Device.Signal',...]`                           | Server request for the events of a signal                    |
| `getSignal = ['Device.Signal',...]`                          | Server request for signal data.                              |
|                                                              |                                                              |

| `plugin = {'Device1': {'start':True, 'get': ['PARAMETER', ...], 'FUNCTION()': [PARAMETERS], 'PARAMETER': VALUE}}` | TCP access to plugins with Dict. <br/>Top Dict-layer: Keys correspond to plugin names
Devie Dict-layer: All keys are optional. 
'start': Start and exit the plugin (True/False)
'get': Read current parameter values for parameters in list.
All other keys are device parameters or functions. Functions must end with '()'. For functions, the function parameters are specified in a list. If a function does not receive any function, it must end with '()'. If a function does not receive any function in a list, it must end with '()'. |
|                                                              |                                                              |
| `logger = {'clear': 'all', 'resize': 5000, 'export':['filename','filetype'], 'info'=True}` | RTOC default functions<br/>'clear': Delete signals. 'all' = All signals, ['Signal1',...] deletes selected signals
'resize': Change recording duration. (INT)
'export': Export current record
'info': Get info from RTOC |

As response RTOC delivers a JSON with the following keys:

| `error = False`   | If True, an error has occurred in the transmission        |
| ----------------- | --------------------------------------------------------- |
| `sent = False`    | Is True if data (x,y) has been transmitted to the server. |
| `signalList = []` | Contains list of devices, at getSignalList-Request        |
| `pluginList= {}`  | Dict with plugins, with getPluginList-Request             |
| `signals = {}`    | Dict with signals, with getSignal-Request                 |
| `events = {}`     | Dict with events, at getEvent-Request                     |
| `latest = {}`     | Dict with latest measured values, at getLatest-Request    |

## Python example (just with jsonsocket.py)

This example uses the file jsonsocket.py.

```python
import jsonsocket

data = {'x':[0,1,2,3],'y':[1,2,3,4],'dname':'Test','sname':['T1,T2,T3,T4']}
sock = jsonsocket.Client()
sock.connect('127.0.0.1', 5050)
sock.send(data)
response = self.sock.recv()
self.sock.close()

print(response)
# {'error':False, 'sent':True}
```

## Python example with LoggerPlugin.py

The following functions simplify access via TCP and are included in LoggerPlugin.py

This is stronly recommended for your project!

```
import jsonsocket

class RtocClient():
    def __init__(self, address="localhost", password=None):
        self.tcpaddress = address
        self.sock = jsonsocket.Client()
        self.tcppassword = password
        if password != None:
            self.sock.setKeyword(password)

    def sendTCP(self, *args, **kwargs):
        dataY = kwargs.get('y', None)
        datanames = kwargs.get('sname', None)
        devicename = kwargs.get('dname', self.devicename)
        dataunits = kwargs.get('unit', None)
        dataX = kwargs.get('x', None)
        signals = kwargs.get('getSignal', None)
        latest = kwargs.get('getLatest', None)
        events = kwargs.get('getEvent', None)
        signallist = kwargs.get('getSignalList', False)
        eventlist = kwargs.get('getEventList', False)
        pluginlist = kwargs.get('getPluginList', False)
        plot = kwargs.get('plot', False)
        event = kwargs.get('event', None)
        remove = kwargs.get('remove', None)
        plugin = kwargs.get('plugin', None)
        logger = kwargs.get('logger', None)

        for idx, arg in enumerate(args):
            if idx == 0:
                dataY = arg
            if idx == 1:
                datanames = arg
            if idx == 2:
                devicename = arg
            if idx == 3:
                dataunits = arg
            if idx == 4:
                dataX = arg

        if dataX is None and dataY is not None and not plot:
            dataX = [time.time()]*len(dataY)
        dicti = {}
        if dataY is not None:
            dicti['plot'] = plot
            dicti['y'] = dataY
            dicti['x'] = dataX
            dicti['sname'] = datanames
            dicti['dname'] = devicename
            dicti['unit'] = dataunits
        if signallist:
            dicti['getSignalList'] = True
        if eventlist:
            dicti['getEventList'] = True
        if event is not None:
            dicti['event'] = event
        if events is not None:
            dicti['getEvent'] = events
        if signals is not None:
            dicti['getSignal'] = signals
        if latest is not None:
            dicti['getLatest'] = latest
        if remove is not None:
            dicti['remove'] = remove
        if plugin is not None:
            dicti['plugin'] = plugin
        if logger is not None:
            dicti['logger'] = logger
        if pluginlist:
            dicti['getPluginList'] = True
        #if self.tcppassword != '' and self.tcppassword != None:
            #hash_object = hashlib.sha256(self.tcppassword.encode('utf-8'))
            #hex_dig = hash_object.hexdigest()
            #dicti['password'] = hex_dig
        if self.sock:
            try:
                self.sock.connect(self.tcpaddress, 5050, self.tcppassword)
                self.sock.send(dicti)
                response = self.sock.recv()
                self.sock.close()
                if response == None:
                #if 'password' in response.keys():
                    print('passwordprotected')
                    return None
                else:
                    return response
            except ConnectionRefusedError:
                print('TCP Connection refused')
                try:
                    self.sock.close()
                except:
                    pass
                return False
            except:
                tb = traceback.format_exc()
                print(tb)
                print("Error sending over TCP")
                try:
                    self.sock.close()
                except:
                    pass
                self.sock = jsonsocket.Client()
                return False
        else:
            print("Please createTCPClient first")
            self.createTCPClient()
            return False

```
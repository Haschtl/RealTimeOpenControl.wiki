[THIS WIKI IS AVAILABLE IN GERMAN HERE]((GERMAN)-RealTime-OpenControl-(RTOC))

RealTime OpenControl (RTOC) is a free software for recording measurement data of various measuring instruments. It offers the following possibilities: 

- Embed Python script in real-time (numpy, scipy, math and RTOC library automatically imported)
- Receive data from other processes or over the network using TCP
- Control the RTOC instance over the network with the "NetWoRTOC" plug-in.
- Control RTOC Instance with Telegram Bot
- Adjust device parameters in real time.
- Create new signals in real time (with scripts)
- Plot events (text and vertical line)
- Save, load data
- Customize plot styles
- ...

Python scripts offer a flexible way with innumerable possibilities of control. This makes it possible, for example, to realize home automation.

Written in Python3 with an interface of PyQT5 and PyQtGraph, the program provides a universal interface to connect devices with sample rates that are not too high.

# FAQ

- [How can I get plugins from the community?](RTOC-Repo)
- [How do I import new data from CSV, Wave, Excel, ODF, Matlab?](RTOC_Import)
- [How do I connect a new device?](PlugIns)
  - How do I create a sub-GUI for a device?
- [How do I create my first script?](Skripte)
  - What does the trigger mean?
  - Which functions are available?
  - [RTOC library and default functions for scripts](ScriptLibrary)
- [Can I access the data from any device?](Remote)
- [How do I use the graphical user interface?](Gui)
- [How do I send measurement data from another process/ via the network?](ClientCommunication)
- [How do I create a telegram bot?](telegram)
- [How do I control an RTOC server via TCP in the network?](networtoc)
- [Where can I find examples for plugins, TCP and scripts?](examples)
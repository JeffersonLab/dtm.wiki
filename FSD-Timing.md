# Overview
Here are some thoughts on event ordering and first fault finding in the JLab Fast ShutDown (FSD) system.

The primary purpose of the fast shutdown system is to cut off beam before it can burn a hole in the beam line.  This happens when a positive voltage is dropped from a device in a special dedicated/separate FSD network of hierarchical nodes is detected at the root.

A second purpose is to determine WHICH device faulted and WHEN.  A second control system network (EPICS), is used to monitor and report which node dropped the voltage and when.  FSD devices are tied to IOCs which report when they notice a connected device faulted.   An EPICS client registered EPICS CA monitors to be notified from IOCs about faults.  

As with any loosely synchronized distributed system there are two timestamps in play for a given message: the time the EPICS CA Client received a message and the timestamp bundled inside the message provided by the remote IOC indicating the time it sent the message.  In this base case, there are also two different clocks: the EPICS CA Client clock, and the remote IOC clock.   Since we're dealing with a distributed system there are actually many different IOCs, each with their own clock.  The clocks are loosely synchronized using NTP.




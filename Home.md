Welcome to the ROME wiki!

This project aims to simulate the readout architecture of synchronous detector chips. It is configured via an XML file containing
* the detector's buffer structure
* the detector's pixel geometries and their arrangement
* optionally the detector's state machine
* parameters for the event generator

## Analysis Scripts
As the simulation framework is built to be versatile, analysis scripts are to be written by the user. 
For this, the Hit class can be reused: It has a constructor with a string as a parameter. This string is one line from the output files of the simulation. This way, the data can be accessed easier when using C++ analysis scripts as in the ROOT data analysis framework.
Additionally, the evaluation class implements some basic analysis methods useful for data analysis. It is written to be used in the ROOT data analysis framwork using graph and histogram classes of it.

## The XML configuration file
The contents of the XML configuration file is described in the configuration page.
In general, the XML tree consists of two parts: The detector description and the Simulation/Event Generation description.
Additionally, a log file and standard pixel sizes can be specified.
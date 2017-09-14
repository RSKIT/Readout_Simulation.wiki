![ROME Logo](https://github.com/RSKIT/Readout_Simulation/blob/master/Logo_6.png)

Welcome to the ROME wiki!

The name is short for "ReadOut Modelling Environment". The colloseum was chosen as it both is a sight in Rome and resembles a barrel tracker with the arches corresponding the detector modules.

The project aims to simulate the readout architecture of synchronous detector chips. It is configured via an XML file containing
* the detector's buffer structure
* the detector's pixel geometries and their arrangement
* optionally the detector's state machine
* parameters for the event generator

The simulation framework is being developed at Karlsruhe Institute of Technology (KIT) by Rudolf Schimassek and Felix Ehrler in the ASIC and Detector Laboratory (ADL).
It originated in an idea of how to improve a detector's performance without adding more output lines, but by changing the conceptual design. This concept was implemented in a sensor and while testing the produced sensor, some design aspects turned out to be suboptimal. To improve this concept - and to unleash the creativity of other sensor designers - this simulation framework was initiated.
At last - for the readers not familiar with developments at the ADL: The idea was the PPtB readout (Parallel Pixel to Buffer).

## Analysis Scripts
As the simulation framework is built to be versatile, analysis scripts are to be written by the user. 
For this, the Hit class can be reused: It has a constructor with a string as a parameter. This string is one line from the output files of the simulation. This way, the data can be accessed easier when using C++ analysis scripts as in the ROOT data analysis framework.
Additionally, the evaluation class implements some basic analysis methods useful for data analysis. It is written to be used in the ROOT data analysis framwork using graph and histogram classes of it.

## The XML configuration file
The contents of the XML configuration file is described in the [configuration page](https://github.com/RSKIT/Readout_Simulation/wiki/The-Configuration-File).
In general, the XML tree consists of three parts: The detector description, the Simulation/Event Generation description and the stopping conditions.
Additionally, a log file and standard pixel sizes can be specified.

Example files are provided alongside with the source code as several XML files in the folder "examplefiles".

## Batch Processing
To simulate a detector, the program is called with the configuration file as a parameter:
```
./build/rome 'mysimulation.xml'
```
This call assumes, that the call is executed from the source directory.
For batch processing, all files are daisy-chained as parameters in the call of the simulation program.
The files can also be provided using pipelining of the bash console: The names of the files to simulate are piped to the simulation program:

`ls simulation*.xml | ./build/rome`

When using both command line arguments and pipelined arguments, the command line arguments are applied while the pipelined arguments are skipped.

The files are loaded just in time, i.e. when two files are passed to the simulation at once, the second file is loaded when the first simulation finished.
Also for parameter scans, the input file is loaded again for every parameter set.
Changes in the configuration file made during the simulation execution are therefore included from the next simulation started after the file change.
The configuration file output in the archive is not corrupted by changes on input files during the simulation.

## Installation
Since commit [5f546ee905cb2a43d40107901e8b5526496fbbc0](https://github.com/RSKIT/Readout_Simulation/commit/5f546ee905cb2a43d40107901e8b5526496fbbc0), the simulation is linked against CERN's data analysis framework [ROOT](https://root.cern.ch) version 5.34/36. Therefore, it has to be installed following the instructions on the website: [Building ROOT](https://root.cern.ch/building-root). The latest release of ROOT 5 is [ROOT 5.34/36](https://root.cern.ch/content/release-53436). Whether the versions in the Ubuntu/Debian package repositories ("root-system") are sufficient was not tested by now. For the compilation of ROOT, including the C++11 flag can be useful (cmake flag `-Dcxx11=ON`) in order to use C++11 standard in ROOT scripts.

This simulation is build using SCONS to ease the building process. Therefore, it has to be installed or the compilation has to be done by hand. At least for Ubuntu, SCONS is in the standard repositories (and pre-installed) and can be installed typing:
```
sudo apt-get install scons
``` 
Now, SCONS can be called from the directory containing the source documents. Maybe the user has to create a new folder `build`. This is done by simply calling
```
mkdir build
scons
```
Then the system is ready for use. For more information about starting simulations, see [Batch Processing](#BatchProcessing)
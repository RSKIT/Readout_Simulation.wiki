# The Configuration File

The root node of the tree is the "Simulation" node containing all information about one simulation. To start several simulations at once, a separate XML file has to be created for each of them. For more information see [Home/Batch Processing](https://github.com/RSKIT/Readout_Simulation/wiki/Home).

## The Log File
To write some information about the simulation to a file, a child node is added to the Simulation node.
This node has the name "Logging" and the parameter "filename" specified the name of the file to write the log to.
When including several of those nodes in a single file, only the last occurrence is used.

## Ending conditions
The end conditions for the simulation are set with the "SimulationEnd" node included as a direct child node of the Simulation node.
The parameter "t" sets the maximum number of clock cycles for the simulation. A number of "-1" sets this number to unlimited.
The other parameter is "stopdelay". It is only active if "t" is missing or set to -1. In this case, the simulation stops after the number of cycles written in this parameter if no more events are pending to be inserted and no hits are inside the detector.

## The Standard Pixel
To reduce the lines necessary for the description of the detector, a standard pixel size can be specified. For this, a node labeled "Standardpixel" has to be inserted as a direct child of the Simulation node.
Its parameters "x","y" and "z" are the dimensions of the pixel if no special pixel size is provided.
This pixel size is used for all pixels **after** its occurrence and **before** the next "Standardpixel" node.
When implementing several detectors, the standard pixel size can be changed between the detectors.

## The Detector
The detector 

### The Readout Cell

### The Pixel

### The Multiplication Node

## The State Machine
...

## The Event Generator
...
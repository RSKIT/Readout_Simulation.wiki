The root node of the tree is the `<Simulation/>` node containing all information about one simulation. To start several simulations at once, a separate XML file has to be created for each of them. For more information see [Home/Batch Processing](https://github.com/RSKIT/Readout_Simulation/wiki/Home).

## The Log File
To write some information about the simulation to a file, a child node is added to the Simulation node.
This node has the name `<Logging/>` and the parameter `"filename"` specified the name of the file to write the log to.
When including several of those nodes in a single file, only the last occurrence is used.
The attribute `"printdetectors"` adds the description text for the detectors to the log file.

## Ending conditions
The end conditions for the simulation are set with the `<SimulationEnd/>` node included as a direct child node of the Simulation node.
The parameter `"t"` sets the maximum number of clock cycles for the simulation. A number of "-1" sets this number to unlimited.
The other parameter is `"stopdelay"`. It is only active if `"t"` is missing or set to -1. In this case, the simulation stops after the number of cycles written in this parameter if no more events are pending to be inserted and no hits are inside the detector.

## The Standard Pixel
To reduce the lines necessary for the description of the detector, a standard pixel size can be specified. For this, a node labeled `<Standardpixel/>` has to be inserted as a direct child of the Simulation node.
Its parameters `"x"`, `"y"` and `"z"` are the dimensions of the pixel if no special pixel size is provided.
This pixel size is used for all pixels **after** its occurrence and **before** the next `<Standardpixel/>` node.
When implementing several detectors, the standard pixel size can be changed between the detectors.

## The Detector
The detector is the structure representing the physical chip. It is included as `<Detector/>` node. But instead of writing out data via data lines, the data is written to files if the file names are provided. If they are not, the information will be lost.
The successfully read out hits are written to the file specified by the parameter `"outputfile"` and the lost hits are written to the file specified by `"losthitfile"`.
In order to have several detectors in one simulation, the detector has an address which is used in combination with an address name. The address name is set via the parameter `"addrname"` and the address is set by the parameter `"addr"`.

Each data output line is represented by a Readout Cell.

The detector node can contain readout cells and a state machine. If several state machines are provided, only the last one will be considered.

### The Readout Cell
The Readout Cell is represented by the `<ROC/>` node. It represents any buffer structure on the real chip. To cope with the different use cases, the readout cell has to be configured:
* The address is completed with the address name of the readout cell. The corresponding parameters are `"addr"` and `"addrname"`. While the address is a number, the address name is a text string which is supposed to identify the role of the readout cell as e.g. in "EndOfColumn".
* optionally, the default address name for subordinate readout cells can be specified. The attribute for this is `"childaddrname"`. It is used if the subordinate readout cell does not specify its own address name. The default value of this parameter is the own address name with a leading letter "c": `"c" + addrname`.
* To implement identical buffers connected to a structure in parallel, only one is written with the parameter `"queuelength"` giving the number of buffers in parallel.
* For the readout of pixels, the parameter `"pptb"` can be set as a boolean parameter. At the moment, this is the only option as for e.g. Column-Drain Readout only one pixel is inside a readout cell and the OR-function between the pixels does not have any effect.
* For the readout of subordinate readout cells, zero suppression can be turned on and off. The default value is on. The boolean parameter is `"zerosuppression"`.
* For buffers in parallel (`queuelength > 1`), the readout scheme of the buffers can differ. At the moment, two options are implemented: The FIFO buffer and the priority buffer. In the first case, the hits are read out in the order as they arrive in the buffer structure. In the second case, the hits are placed in the first empty buffer and when reading, the first occupied buffer is read out.
The parameter for this is `"buffertype"`. The default value is the FIFO buffer and the options are "PrioBuffer" and "FIFOBuffer". An incorrect value will be interpreted as "FIFOBuffer".
* When reading from subordinate readout cells, there are several possibilities how it is done. This behaviour can be changed via the parameter `"readoutmechanism"`:
    - The first option is to not read when no buffer is empty. This behaviour is called "NoReadOnFull" and is the default value.
    - The second option is "NoOverWrite" where the hits are always read and deleted from the subordinate structure but only written in the own buffer if there is space available. If there is no space, the hits are lost and their loss is logged in the "losthitfile" of the detector.
    - The third option is "OverWrite" where the oldest hit in the own buffer structure is replaced by the new one.
    - The fourth option is "OneByOne" which is used to connect buffers of the same "queuelength" in parallel. The simulation will abort when those lengths do not match or several subordinate readout cells exist. A use case of this is that two consecutive flags exist in a buffer which is implemented several times in parallel on the detector. In this case, the buffer index is not saved a second time as it is the same as for the subordinate buffer.
* To include delays in a readout buffer or a triggered readout, a delay can be added via the parameter `"ReadoutDelay"`. With a value larger than zero, the hit occupies the buffer, but a read attempt will return an invalid hit. Only after the specified delay the hit can be read out again. The standard value is "0", but if the hit is to be read out in the same clock cycle as it is shifted in the readout cell, this value has to be set to "-1".
* Triggered readout can also be implemented where a trigger signal has to be present at the time at which the hit would become readable in its current buffer. The boolean parameter for this is `"Triggered"`. Its default value is false.

The readout cell node can contain subordinate readout cell nodes, pixel nodes and multiplication nodes.
Additionally, it can contain a Combinatory Logic node: `<PixelLogic/>`. Its purpose is to implement logic structures to determine whether the cluster will generate a hit or not.
This `<PixelLogic/>` node has a parameter `"operator"` which provides the logic operation between the signals inside of it. The options are "Or", "And", "Xor", "Nor", "Nand", "Xnor" and "Not". They apply between all objects inside this node (except for the not which takes into account only the first object).
Inside the node, `<Pixel/>` nodes and subordinate `<PixelLogic/>` nodes are allowed.
The `<Pixel/>` node differs slightly from the one outside the `<PixelLogic/>` node as it only provides the address (parameter `"addr"`) and the ownership of the pixel (boolean parameter `"own"`). These "pixels" are only addresses of pixels which have to be defined in the readoutcell containing this `<PixelLogic/>` node.
The default value for `"own"` is false. Only pixels with `own="1"` contribute to the resulting group address pattern. The other pixels are for reference. One use case is to use pixels of neighbouring groups to determine where the hit is to be saved. In this case the neighbouring pixels will be defined a second time as a reference pixel in the other group with `own="0"`. For ownership, it is sufficient to write `own="1"` only at one occurrence of a pixel. To state the non-ownership, `own="1"` needs to be removed everywhere.

### The Pixel
The `<Pixel/>` node describes one pixel with its properties.
Those properties are the address `"addr"` and the address name `"addrname"` providing the reference to the specific pixel object in the readout data. For some architectures it can be more convenient to name the readout cell containing the pixel objet "Pixel" and the pixel object for example "PixelDiode". the default value is "pix".
The other properties are provided as subordinate nodes:
* The origin of the active pixel volume -- i.e. the depleted region -- is provided by the node `<Position/>` where the parameters `"x"`, `"y"` and `"z"` are the coordinates. The origin of the volume is located at the edge with the smaller coordinates (not absolute).
* The size of the pixel is specified by the `<Size/>` node again with the dimensions `"x"`, `"y"` and `"z"`. If a standard pixel size has been defined, this node can be omitted.
* The `<Threshold/>` node defines the minimum amount of charge that has to be generated inside the pixel for a signal to be generated. The value has to be provided as the parameter `"thr"`.
* The efficiency of the pixel can also be changed via the `<Efficiency/>` node where the parameter `"n"` provides the value. The default value is "1".

### The Multiplication Node
To reduce the amount of text necessary for the description of the whole detector, structures of readout cells and pixels can be multiplied and shifted. For this an `<NTimes/>` node is written around the structure to multiply.
Its parameter `n` provides the number of instances of the structure are to generate and the parameters `"x"`, `"y"` and `"z"` provide the shift between two neighbouring structures.
The address of the top structure(s) are incremented for each copy starting at the provided value.

The multiplication node can also directly contain itself to rapidly generate for example subcolumns:
```
<NTimes n="2" x="120" y="0" z="0">
    <NTimes n="100" x="0" y="40" z="0">
        <Pixel>
            ...
        </Pixel>
    </NTimes>
</NTimes>
```
This example generates 100 pixels with a pitch of 40 µm and then copies the 100 pixels to form an arrangement of 2 times 100 pixels.

## The State Machine
The state machine is defined in the `<StateMachine/>` node. It consists of an arbitrary number of states. The transitions belong to the states and are therefore not included directly in the state machine but in the states.
The states are executed on the rising edge of the clock driving the state machine.
On every execution step, the state transitions are checked and if no transition fits an error is thrown and the simulation is aborted.

### State Machine States
A state machine state consists of commands to execute and state transitions indicating the next state to go to. It is described as a `<State/>` node with the `"name"` parameter specifying its name. The name is used as a reference for the state, therefore it has to be provided.

There are only two name restrictions: The state name "synchronisation" is executed on every falling edge of the clock driving the state machine without respect to the state transitions. It can be used as a normal state machine state with state transitions, but when it is not used as a normal state the state transitions can be omitted.
Additionally, the names are required to be unique, or else only the first state with the given name will be used.

The state has two sorts of commands to execute:
1. commands to execute in the state
2. commands in the state transition. These are defined inside the state transition and are only executed when the condition for the state transition is fulfilled.

The order of the state transitions is important, as they are tested in the order they are written in the configuration file enabling the user to reduce the amount of typing needed for the later state transitions.

### Commands
Commands are specified by the `<Action/>` node. They can trigger loading of buffers (detector control), change registers or print information to the command line. The command is specified as the `"what"` parameter of the `<Action/>` node. The other parameters are the `"parameter"` text parameter specifying the command and the floating point parameter `"value"`. Their effects differ on the commands and will be explained at the specific paragraph.

#### Custom Registers
The user can specify an arbitrary number of own registers containing a floating point number each. They are added to a number of predefined registers generated by the simulation using the detector structure. All registers can be accessed and changed using setter increment and decrement methods. The registers are not declared but are created on first use when they are initialised with zero before executing the command.
The commands to change them are:
* `setcounter` sets the value of the register given by `"parameter"` to the value provided in `"value"`. It the register did not exist by now, it is created and its value is set to `"value"`'s value.
* `incrementcounter` increases the value of the register given by `"parameter"` by the value provided in `"value"`. The default increment value is 1.
* `decrementcounter` decreases the value of the register given by `"parameter"` by the value provided in `"value"`. The default increment value is 1.

#### Detector Controls
The detector control commands are:
* `loadpixel`: This command transfers pixel hits form the pixels to their parent readout cell in all detectors. The other parameters are not used. If a hit was transferred from a pixel the register "loadpixel" is set to 1. If no hit was loaded, this register is set to 0.
* `loadcell`: This command transfers hits from readoutcells to their parent readout cell. The address name of the parent is given in `"parameter"`. `"value"` is not used here. If at least one hit was transferred to a readout cell with the address name given in `parameter`, the register `"loadcell_" + parameter` will be set to 1. Without a hit transferred, it will be 0.
* `readcell`: Loads one hit from the top readout cell in the detectrs and saves it to the file containing the successfully read out hits. The other parameters are not used. If at least one hit was read, the register "readcell" is set to 1. If no hit was read, it is set to 0.

#### Output Commands
To give the user an insight into what is going on inside the simulated detector, also some commands to write to the command line are provided:
* `cout` will write the text in `"parameter"` to the command line. For `"value"` not zero an end line character will be added
* `printhitsavailable` counts the hits in a specific kind of buffer given by the address name in `"parameter"`. If `"parameter"` equals the empty string "", all hits inside the detector are counted. `"value"` again determines whether an end line character is added (not zero) or not (zero).
* `printcounter` writes the value of the counter specified in `"parameter"` to the command line. If the counter does not exist, zero will be returned. `"value"` determines the adding of the end line character (add for not zero)

### State Transitions
State transitions define the transitions of the state machine including the conditions under which the transition happens. It is necessary that for any case a state transition is defined or the simulation will abort with a state machine error.
A state transition is defined using the `<StateTransition/>` node. Its parameters are `"nextstate"`, a text parameter for the name of the next state, and `delay` specifying a number of clock cycles in which the state machine does nothing. If the name in `"nextstate"` does not name a different state, the state machine will abort the simulation.

Inside the state transition, there are one condition for the transition to the next state and commands to execute if the condition is evaluated to be true. The position of the condition among the commands is irrelevant. The order of the commands however is important, as they are executed in the order as written in the file.
The state transition has only one condition. If several conditions are provided only the last one will be used.

#### Conditions
The `<Condition/>` defines conditional statements for the state transitions. The relation operator is provided via the parameter `"relation"`. For this parameter several options exist:
* "Smaller"
* "SmallerEqual"
* "Larger"
* "LargerEqual"
* "Equal"
* "NotEqual"
* "Or"
* "And"
* "Xor"
Any other text string in `"relation"` parameter will be casted as an invalid relation and the comparison will always return false. During loading of the simulation the text string "Error: Missing relation" will be printed to the console.
The Condition is binary. It has a left value and a right value with are compared using the operator specified in `"relation"`. The left value is defined in the `<Lvalue/>` node and the right value is defined in the `<Rvalue/>` node.
Those values can originate from three sources:
* a constant number can specified as `"value"` parameter of `<Lvalue/>` or `<Rvalue/>`
* a subordinate command node where only two text strings are allowed:
    * `getcountervalue`: puts the value of the counter specified in `"parameter"` in the comparison.
    * `hitsavailable`: puts the number of hits in a specific kind of buffer in the comparison. The kind of buffer is specified in `"parameter"` where an address name or an empty string for all buffers is to be put.
* a nested comparison node. To enable complex logic, the comparison structure is build recursive
```
<Comparison relation="And">
    <Lvalue>
        <Comparison relation="Smaller">
            <Lvalue>
                <Action what="getcountervalue" parameter="delay"/>
            </Lvalue>
            <Rvalue value="42"/>
        </Comparison>
    </Lvalue>
    <Rvalue>
        <Comparison relation="Equal">
            <Lvalue value="42"/>
            <Rvalue>
                <Action what="hitsavailable" parameter=""/>
            </Rvalue>
        </Comparison>
    </Rvalue>
</Comparison>
```
The order of `<Lvalue/>` and `<Rvalue/>` does not matter.

## The Event Generator
The Event Generator has several configuration parameters affecting different aspects of the simulation. All of those parameters are written in subordinate nodes described in the following paragraphs.

### Particle Track Settings
Events are generated from a line in 3D space from which a Gaussian charge distribution is originating in radial direction.
* The width of the charge distribution is adjusted using the `<ClusterSize/>` node. Its parameter `"sigma"` is the sigma parameter of the Gaussian distribution in micrometers.
* The inclination angle distribution can be changed using the `<InclinationSigma/>` node. The parameter is `"sigma"` which is the sigma of a Gaussian distribution of the inclination angle measured in radians.
* The time between the events can be changed using the `<EventRate/>` node. It sets the decay constant for an exponential decay forming the distribution of the time differences between events. The parameter `"f"` is the average number of events per time stamp. Whether this value is the absolute value for the whole detector or only a value per square micrometer depends on the boolean parameter `"absolute"`: For `absolute="0"` the value is interpreted as rate per area and for "1" it is used as absolute rate which is the default setting.
* The event generation depends on random numbers. For those, a seed value can be specified in the `<Seed/>` node. Its parameter `"x0"` sets the seed if its value is not equal to zero. For a value of "0", the seed is taken from the current time.
* The earliest time at which the first event can occur is set using the `<EventStart/>` node and its parameter `"t"` provided in timestamps.
* The total number of events is specified in the `<NumEvents/>` node and its parameter `"n"`.
* In addition to the newly generated tracks, pre-generated hits can be loaded from files. This is done using the `<InputFile/>` node. It has three parameters of which two are optional. The file to load from is specified by the parameter `"filename"`. The optional parameters are `"timeshift"` which denotes the time to add to the event timestamps from the file and the boolean parameter `"sort"` which will trigger sorting of the whole event queue after the loading of the file. Its default value is true. However, the new events are generated after loading the XML file and therefore the new events are not sorted with the loaded hits.

### Triggered Signal Generation
For simulations with triggered readout cells, also trigger information can be generated for the events. This is done using three nodes:
* The `<TriggerProbability/>` node sets the probability for the generation of a trigger signal per event. Its parameter `"p"` is the normalised probability.
* The `<TriggerDelay/>` node sets the time shift of the trigger signal start compared to the event time stamp. The delay is set via the `"delay"` parameter. The unit is timestamps.
* The length of the trigger signal is set via the `<TriggerLength/>` node and its parameter `"length"`. Its unit is again timestamps.

### Evaluation Settings for the Particle Tracks
For the evaluation of the events also several parameters exist which for example control the duration of the calculation:
* The `<CutOffFactor/>` node defines the number of sigmas after which the charge distribution is set to zero to save computation effort. This number is passed via the parameter `"numsigmas"`.
* The `<ChargeScale/>` node scales the charge generated by the track to be in appropriate units or to calibrate the simulation. This factor is written in the parameter `"scale"`.
* The precision of the calculation can be adjusted using the `<MinSize/>` node. Its parameter `"diagonal"` specified the maximum length of the space diagonal for a volume element in which the charge distribution is assumed to be constant. The parameter is given in micrometers.
* To speed up the process, the event generation is running in parallel on several cores. The number of threads used for the calculations can be changed using the `<Threads/>` node. The parameter `"n"` sets the number of threads to use. Putting zero will result in the use of as many threads as the hardware supports (hardware concurrency) which is also the default setting.
* The dead time of the pixel is 20 timestamps by default and independent from the amount of charge in the pixel. This can be changed providing a dead time curve in a `<DeadTimeCurve/>` node. The curve is described using a number of set points for a q-spline (at least 3 points necessary, or it is ignored). The node has two optional parameters `"filename"` and `"resolution"` which when provided are used to write the resulting spline function to the file specified in `"filename"` with the resolution provided in `"resolution"`. The default value for `"resolution"` is 0.1.
The points are inserted as `<Point/>` nodes where the amount of charge is provided as parameter `"charge"` and the dead time as parameter `"time"` in charge units as set in `<ChargeScale/>` and in timestamps.
* Time walk is described in the same way as the dead time with a q-spline. Without a spline defined, the time walk is not considered in the simulation. But it can be defined in the `<TimeWalkCurve/>` node. It contains `<Point/>` nodes with parameters `"charge"` for the charge and `"time"` for the detection delay. The `<TimeWalkCurve/>` node itself has two optional parameters: `"filename"` and `"resolution"`. If a filename is provided, the resulting spline function is sampled with the resolution passed (or the default value 0.1) to the file. Without a file name, no output of the spline function is generated
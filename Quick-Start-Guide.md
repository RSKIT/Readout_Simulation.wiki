## Installation and Setup
At first the source data has to be downloaded either as an archive which has to be decompressed afterwards or using git.
When using git, the content is downloaded into a new repository. In a terminal, the folder of choice is selected using ` cd` and then the repository is set up:
```
git init
git clone https://github.com/RSKIT/Readout_Simulation
```
The next step is to compile the program. To keep the source code clean, the build files are saved in a nested folder "build". Afterwards the compilation is started using the program scons:
```
mkdir build
scons
```
If no errors are reported, the installation is done.

## Setting up the first simulation
The simulation is set up using a single XML file. It includes the detector structure (buffers, pixel geometries, state machine), the events to simulate and some characteristics of the detector.
Many parts of the configuration are optional and can be left out for later runs.
The basic structure is defined by the XML standard:
```
<?xml version="1.0" encoding="UTF-8"?>
<Simulation>
    ... [contents go here] ...
</Simulation>
```
Before setting up the detector, the stopping condition of the simulation is defined: For a fixed number of iterations, the parameter "t" is used. If the number of iterations shall adapt to the events it is set to "-1". The parameter "stopdelay" adds a fixed number of timestamps after all events have been inserted and none are inside the detector's buffers. This is the case as pixels do not count as buffers and hits inside them are therefore ignored.
The XML file looks now like this:
```
<?xml version="1.0" encoding="UTF-8"?>
<Simulation>
    <SimulationEnd t="-1" stopdelay="20"/>
    ... [contents go here] ...
</Simulation>
```
### The Detector
The Detector needs output files to store the results and can have an address ("addr") in order to use several detectors in one simulation:
```
<Detector addr="0" outputfile="goodhits.txt" losthitfile="losthits.txt">
    ... [buffers and pixels go here] ...
</Detector>
```
For easier understanding of the structure, we will create the structure from bottom to top - i.e. starting with the pixels:
A pixel has no own buffer but can have an address ("addr") and an address name ("addrname"). Other necessary options are the position, size and threshold. Position and size are vectors provided in micrometres and the threshold in the units used by the events used (e.g. arbitary units for the default generator). The code for a single pixel can look like this:
```
<Pixel addrname="PixelDiode" addr="1">
    <Position x="0" y="0" z="0"/>
    <Size x="120" y="40" z="50"/>
    <Threshold thr="1"/>
</Pixel>
```
This pixel needs some storage space for hits generated inside it. Therefore it is encapsulated in a readout cell:
```
<ROC addrname="PixelCell">
    <Pixel...> ... </Pixel>
</ROC>
```
To have several pixels in the detector, one can either copy this structure and change the pixel coordinates, or --as the more elegant way -- use a multiplication node. It specifies the shift -- not the space between -- of the whole structure inside of it and the number of times it is to be copied:
```
<NTimes n="50" x="0" y="42">
    <ROC...> ... </ROC>
</NTimes>
```
This generates 50 pixels stacked along the y axis with a pitch of 42 µm leaving 2 µm spacing between the pixels. The shift in z direction is missing on purpose to show that any coordinate x,y,z can be left out if it is zero. The pixel could have had the position `<Position/>` instead of `<Position x="0" y="0" z="0"/>`. However, this notation can confuse the reader which is the reason for the complete notation at the beginning.

The Column again is defined as a readout cell but this time with the address name "Column". Actually, the address name only has to be different from the other address names. The used name is arbitrary with the constraint that the same one has to be used in the state machine.
```
<ROC addrname="Column">
    <NTimes...> ... </NTimes>
</ROC>
```
In order to get a matrix, the column is again multiplied with a second multiplication node:
```
<NTimes n="28" x="125">
    <ROC addrname="Column"> ... </ROC>
</NTimes>
```
To model the writing out of the chip with only one set of data lines, this structure is put into another readout cell. In this case for convenience, the readout is changed to save complexity in the state machine. By setting the readout delay to "-1", the hit can be read out in the same clock cycle as it is written into the buffer. Normally, this value is "0" meaning the hit can be read out in the clock cycle after it was written into the buffer:
```
<ROC addrname="ControlUnit" ReadoutDelay="-1">
    <NTimes n="28"...> ... </NTimes>
</ROC>
```
This complete structure is written inside the detector and therefore the configuration file should look like this:
```
<?xml version="1.0" encoding="UTF-8"?>
<Simulation>
    <SimulationEnd t="-1" stopdelay="20"/>
    <Detector addr="0" outputfile="readouthits.dat" losthitfile="losthits.dat">
        <ROC addrname="ControlUnit" ReadoutDelay="-1">
            <NTimes n="28" x="125" >
                <ROC addrname="Column">
                    <NTimes n="50" x="0" y="42" >
                        <ROC addrname="PixelCell">
                            <Pixel addrname="PixelDiode" addr="1">
				<Position x="120" y="40" z="50"/>
				<Threshold thr="1"/>
			    </Pixel>
			</ROC>	
		    </NTimes>
		</ROC>
	    </NTimes>
	</ROC>
    </Detector>
</Simulation>
```

### The State Machine
The state machine is a part of the detector, but due to its complexity, it is described in a separate paragraph.
It is defines inside the detector node where the order with reference to the pixel geometries does not matter:
```
<Detector addr="0"...>
    <ROC addrname="ControlUnit"...> ... </ROC>
    <StateMachine>
        ... [the content goes here] ...
    </StateMachine>
</Detector>
```
A state is defined as a node with a name ("name") including commands to execute and state transitions. The first (two) node(s) are important for the state machine as they define the starting state.
In case the first state has the name "synchronisation" the second state is the starting state. If it is not, the first state is the starting state. For a description of the "synchronisation" state, see [The Configuration File](https://github.com/RSKIT/Readout_Simulation/wiki/The-Configuration-File) page. It is a special state which will not be used in this example.

The first state is the "PullDown" state. It is an idle state which does not do any work. However it is needed in the implementation of the chip to keep the state machine running:
```
<State name="PullDown">
    <StateTransition nextstate="LoadColumn" delay="1">
        <Condition relation="Equal">
            <Lvalue value="1"/>
            <Rvalue value="1"/>
        </Condition>
    </StateTransition>
</State>
```
The state transition has the name of the state to go to in case the condition is fulfilled and a delay in clock cycles which simplifies the definition for separation states between the working ones.
The condition is defined using a relation like the "Equal" for equality of the two sides ("Lvalue" and "Rvalue") of the comparison. In this case 2 constant numbers are compared as the implementation does not support state transitions without a condition.
To speed up this guide, the other states are just printed here to copy to the new file. However, it is strongly advised to have a look at the structure to copy:
```
<State name="LoadColumn">
	<Action what="loadcell" parameter="Column"/>
	<StateTransition nextstate="LoadColumn" delay="0">
		<Condition relation="Smaller">
			<Lvalue>
				<Action what="getcountervalue" parameter="LdColrounds"/>
			</Lvalue>
			<Rvalue value="4"/>
		</Condition>
		<Action what="incrementcounter" parameter="LdColrounds" value="1"/>
	</StateTransition>
	<StateTransition nextstate="LoadPixel" delay="1">
		<Action what="setcounter" parameter="LdColrounds" value="0"/>
		<Condition relation="LargerEqual">
			<Lvalue>
				<Action what="getcountervalue" parameter="LdColrounds"/>
			</Lvalue>
			<Rvalue value="4"/>
		</Condition>
	</StateTransition>
</State>
<State name="LoadPixel">
	<Action what ="loadpixel"/>
	<StateTransition nextstate="LoadPixel" delay="0">
		<Action what="incrementcounter" parameter="LdPixrounds" value="1"/>
		<Condition relation="And">
			<Lvalue>
				<Condition relation="Smaller">
					<Lvalue>
						<Action what="getcountervalue" parameter="LdPixrounds"/>
					</Lvalue>
					<Rvalue value="2"/> <!-- maximum: 63 -->
				</Condition>
			</Lvalue>
			<Rvalue>
				<Condition relation="Equal">
					<Lvalue>
						<Action what="hitsavailable" parameter="Column"/>
					</Lvalue>
					<Rvalue value="0"/>
				</Condition>
			</Rvalue>
		</Condition>
	</StateTransition>
	<StateTransition nextstate="PullDown" delay="1">
		<Action what="setcounter" parameter="LdPixrounds" value="0"/>
		<Condition relation="Equal">
			<Lvalue>
				<Action what="hitsavailable" parameter="Column"/>
			</Lvalue>
			<Rvalue value="0"/>
		</Condition>
	</StateTransition>
	<StateTransition nextstate="ReadColumn" delay="1">
		<Action what="setcounter" parameter="LdPixrounds" value="0"/>
		<Condition relation="Larger">
			<Lvalue>
				<Action what="hitsavailable" parameter="Column"/>
			</Lvalue>
			<Rvalue value="0"/>
		</Condition>
	</StateTransition>
</State>
<State name="ReadColumn">
	<Action what="loadcell" parameter="ControlUnit"/>
	<Action what="readcell"/>
	<StateTransition nextstate="ReadColumn" delay="1">
		<Condition relation="And">
			<Lvalue>
				<Condition relation="Larger">
					<Lvalue>
						<Action what="hitsavailable" parameter="Column"/>
					</Lvalue>
					<Rvalue value="0"/>
				</Condition>
			</Lvalue>
			<Rvalue>
				<Condition relation="Smaller">
					<Lvalue>
						<Action what="getcountervalue" parameter="RdColrounds"/>
					</Lvalue>
					<Rvalue value="28"/> <!-- maximum: 63 -->
				</Condition>
			</Rvalue>
		</Condition>
		<Action what="incrementcounter" parameter="RdColrounds" value="1"/>
	</StateTransition>
	<StateTransition nextstate="PullDown" delay="1">
		<Condition relation="Or">
			<Lvalue>
				<Condition relation="Equal">
					<Lvalue>
						<Action what="hitsavailable" parameter="Column"/>
					</Lvalue>
					<Rvalue value="0"/>
				</Condition>
			</Lvalue>
			<Rvalue>
				<Condition relation="LargerEqual">
					<Lvalue>
						<Action what="getcountervalue" parameter="RdColrounds"/>
					</Lvalue>
					<Rvalue value="18"/>
				</Condition>
			</Rvalue>
		</Condition>
		<Action what="setcounter" parameter="RdColrounds" value="0"/>
	</StateTransition>
</State>
```
Commands are defined using the `<Action/>` node and can be placed in the state to be executed in the state or inside a state transition to be executed on the state transition. For a complete list of commands refer again to [The Configuration File](https://github.com/RSKIT/Readout_Simulation/wiki/The-Configuration-File) page.

### The Event Generator
The simple event generator (which will be replaced by an event generator using actual physics simulations) is used to supply the events to test the architecture.
```
<Simulation>
    ...
    <Detector ...> ... </Detector>
    <EventGenerator>
        ... [the event generator parameters go here] ...
    </EventGenerator>
</Simulation>
```
It has an output file for the generated events, some parameters for them and computational parameters.
The computational parameters are:
```
<Seed x0="0"/>
<Output filename="generatedevents.txt"/>
<Threads n="0"/>
<EventStart t="0"/>
<NumEvents n="50"/>
```
A seed not equal to 0 will be taken as supplied. For a seed of 0 however, the seed will be generated from the system random generator. The number of threads used for the evaluation of the events is provided in `<Threads/>` where a number of 0 results in the use of as many threads as the hardware concurrency is.
The number of events and the earliest time possible for the first event are provided in the respective nodes.

The event parameters determine the rate ("EventRate"), the size of the charge distribution ("ClusterSize") the cut off of the charge distribution for saving computation time ("CutOffFactor"), the inclination angle distribution with ("InclinationSigma"), the scaling of the charge to get reasonable units ("ChargeScale") and the minimum size to use for the evaluation of the charge distributions ("MinSize"). For precise information see [The Configuration File](https://github.com/RSKIT/Readout_Simulation/wiki/The-Configuration-File):
```
<EventRate f="3e-9" absolute="0"/>
<ClusterSize sigma ="20."/>
<CutOffFactor numsigmas ="5"/>
<InclinationSigma sigma="0.15"/>
<ChargeScale scale="2"/>
<MinSize diagonal="2."/>
```
The event rate can be provided as absolute number if events per time stamp for `absolute="1"` or as rate per area in events per time stamp and square micrometer for `absolute="0"`.

The complete event generation configuration should look like this:
```
<EventGenerator>
	<Seed x0="0"/>
	<Output filename ="generatedevents.dat"/>
	<EventRate f="3e-9" absolute="0"/>
	<ClusterSize sigma ="20."/>
	<CutOffFactor numsigmas ="5"/>
	<InclinationSigma sigma="0.15"/>
	<ChargeScale scale="2"/>
	<MinSize diagonal="2."/>
	<NumEvents n="50"/>
	<EventStart t="0"/>
	<Threads n="0"/>
</EventGenerator>
```
### Chip Characteristics
In principle, the simulation can now be started. However, the chip's characteristics can be added. Here, this is done for the dead time. The characteristic curve is supplied as a cubic spline in the event generator:
```
<EventGenerator>
        ... [other configuration parameters mentioned before] ...
	<DeadTimeCurve filename="DeadTimeCurve.log" resolution="0.1">
		<Point charge="0" time="0"/>
		<Point charge="5" time="0"/>
		<Point charge="13" time="0"/>
		<Point charge="17.82" time="8"/>
		<Point charge="20" time="16"/>
		<Point charge="40" time="54"/>
		<Point charge="60" time="80"/>
		<Point charge="80" time="101"/>
		<Point charge="100" time="121"/>
		<Point charge="120" time="136"/>
		<Point charge="140" time="152"/>
	</DeadTimeCurve>
</EventGenerator>
```
The charge numbers have to match the units resulting from the charge scaling.
The parameters "filename" and "resolution" describe the writing out of the resulting spline function. They can be left out to avoid generating this output file. The resolution gives the granularity of the points written out to the file.

## Running the Simulation
After saving the configuration file the simulation can be run. This is done by calling the program with the configuration file(s) as parameters. The output files will be created relative to the folder from which the program is called for relative paths, or in the folder selected for absolute paths:
```
./[path to ROME directory]/rome [configuration file]
```

The output data can be found as the simulation finishes in the files with the supplied filenames. In this case they are: "generatedevents.txt", "goodhits.txt" and "losthits.txt"

The data format is explained in [File Format](https://github.com/RSKIT/Readout_Simulation/wiki/File-Format).
In case the provided features for readout cell are not sufficient, new implementations can be added.
But in this case, program code has to be written.
The necessary steps are explained here:

1. Add the implementation of the feature in `readoutcell_functions.h/.cpp` as an inheriting class of `ROCBuffer` for buffer implementations, `ROCReadout` for readout implementations or `PixelReadout` for pixel readout implementations.
Stick to the interface provided by these classes.
2. Add a flag for the new readout cell feature in the "config" enum in `readoutcell.h`.
3. Add the new class as a `friend class` to ReadoutCell in the first part of the class definition in `readoutcell.h`
4. Update the `SetConfiguration()` method in `readoutcell.cpp` to instantiate the new readout cell feature on the flag created in (2).
5. In `simulator.cpp`, update the `LoadROC()` method adding another `else if()` statement setting the flag created in (2) on a new identifier string to be chosen there.

Now the new feature is included in the simulation.
Run `scons` to compile the project (from the source directory) and start your simulations!
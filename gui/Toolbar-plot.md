#### Jet Colors

This option changes the plot colours in tab View Output→ Surface plots from Matplotlib "viridis" to "jet"

![Jet](images/Jet.png)

    Upper plot: Viridis, lower plot: Jet

#### y/x-axis in nm/time

These options are on by default. The surface plot function is processing whatever size file it is given, as long as it has two dimensions. If you plot the "Particle.nc" NetCDF file, we know what the time is (in seconds) and the horizontal axis will by default show the time in seconds. For other files, such as measurements "sumfiles" we assume that the first column is time but we don't know what the unit is. Similarily, we assume that the size is in meters (and corresponds to diameter).

If these options are turned of, the size and time values are not used but instead their index in the corresponding row or column, first size bin would be 0, second 1 and so on, likewise for time.

The changes to these options will come to effect when you load the particle file the next time.

#### Assume lognormal input

The plots are lognormalized using

![ql_718f5835f84785a4ab7e87b37f945226_l3](images/ql_718f5835f84785a4ab7e87b37f945226_l3.png)

The simulated particles are saved in "Particle.nc" file, but also in two text files particle_conc.sum and particle_conc.dat. The Particle.nc and particle_conc.sum have the particles already in lognormalized concentration, .dat file have the actual bin concentrations ("linear"). The assumption on when data is linear or when it is normalized is based on file structure and works well when files from ARCA are plotted. So it doesn't matter which file you plot, they all will look similar in the plot. However, you might want to inspect other files that are lognormalized but the plotting code thinks they are not, leading to double conversion and wrong plotted concentrations. Choosing this option will plot any data "as is".

#### Plot changes from current dir

This option has meaning only when simulation is run with Precision optimized time step. If the current case has been simulated, there will be a file called "optimChanges.txt", which has collected the relative changes during the run, saved with the interval defined in Save every x sec. The command plots the changes and saves the plot as a png) file in the simulation directory.

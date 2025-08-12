
#### Print input headers with column numbers

This little tool is practical when you are working in the tab "Time dependent input" and assigning the input file columns to corresponding variables. This is only possible when the file has a commented header (exactly one line of comment, starting with #).

![PrintHeaders](images/PrintHeaders.png)

    The two files that can contain time dependent input to ARCA are defined in ENV and MCM input, shown in red circle. Here the ENV file was written with comment header, the MCM file did not.


#### Print custom commands cheat sheet

This command prints the available extra options and their default values. The options can be used in Run ARCA→Custom model options by inserting to the form together with the option:

![Custom](images/Custom.png)

The custom options are "deep" options for the model which usually can stay at their default values. They are explained here.

#### Create Vapour and elemental composition file

This tool lets you write the all-essential file that contains the saturation vapour pressure information of all the vapours that are considered in condensation. The tool is explained in detail here.

![VapTool](images/VapTool.png)

    Here a vapour file MyVapours.dat was created, along with elements_MyVapours.dat.


#### Create chemistry scheme

This tool lets you create the definition files for KPP, to get the source code for a chemistry scheme. The tool is explained in detail here.

#### Variations

This tool lets you vary the concentrations of the time dependent variables. The tool is explained in detail here.

#### Recompile

This command has the same option as the "Recompile" button in the lower right corner. It is the same as typing "make" in the terminal, so only the files that have changed since last compiling will be recompiled. If you want to force recompiling (like if you do "make clean"), go to tab Chemistry→Switch chemistry scheme (you can leave the current chemistry scheme on) → Clean everything before compilation and press Recompile. Note that selecting Clean everything before compilation will not remove the compiled objects of other chemistry schemes, only the one which is selected in the Available schemes menu.

#### Stop current model and save output

Sends a stop command to the program (via file called ENDNOW.INIT) so it finalizes all output files. The command is only checked upon screen print times, so if the program is very busy, it might take some time to take effect but you have valid NetCDF output files.

#### Open output dir with file browser

Does exactly that.

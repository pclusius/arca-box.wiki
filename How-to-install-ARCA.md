You will need C and Fortran compilers (gcc, gfortran, iFortran and/or similar) to compile the model.
Model relies on NetCDF4 to save files, so you'll need that too. The user interface is written in
Python 3 (originally tested on 3.8, but seems to work ok up to on 3.13).

## Install Fortran and Python

### Linux Mint / Ubuntu
[Video tutorial on how to install on Linux Mint / Ubuntu](https://www.helsinki.fi/en/unitube/video/80d7a662-f60d-4cd1-b648-31dd0cbe9bd2)


### Windows 10

The shortest way to install the necessary packages is with Cygwin. [See this tutorial video](https://www2.helsinki.fi/en/unitube/video/7419bbe3-3fc8-493a-b076-7307d2e8191c).
To use the graphical user interface, you need Python 3. We recommend to use the Cygwin & native Python on Windows
instead of Windows Subsystem for Linux, unless you already have WSL working (in which case the Linux instructions should apply).

### MacOS

Most Macs resemble Linux and the same basic logic applies here. However the commands are a bit different, and especially with the Catalina one can expect to encounter problems getting the NetCDF to work. We will provide more instructions here when we manage to find a smooth procedure.

First, see this page for orientation:

https://thiagodossantos.com/post/1-mac-science-software/

**In essence, you need to have MacPorts on your machine:**

https://www.macports.org/install.php

You can do this either by installing *xcode* (in the link above, the "Quickstart") or directly MacPorts (in the link above, the "Installing MacPorts").

After you have installed MacPorts, start a new terminal, and install gcc and netcdf. Run these commands:

> sudo port install gcc9

> sudo port select --set gcc mp-gcc9

> sudo port install netcdf +gcc9 +dap +netcdf4 +hdf4

> sudo port install netcdf-fortran +gcc9

After this, you should be able to proceed to installing Python 3 (if necessary):

> sudo port install python3

From here on the procedure of installation and using the model should be similar as in Linux or Windows.



## For all systems, after Fortran NetCDF4 and Python 3 is available

After Python 3 is available, there is a script to set up the model. In terminal (cygwin or native), go to directory install/
and run setup.py (for example, if you call Python 3 with python3, the command is "python3 setup.py"). The setup will ask you
to install the necessary Python Modules, if they are not available. If you want to use some other installation procedure for them,
or you know already that you have the necessary modules, just answer "n" for the prompt.

The necessary Python modules are:

* numpy
* scipy
* PyQt5
* pyqtgraph
* netCDF4 (optional, but highly recommended)
* matplotlib (also optional, but recommended)

The setup.py script tries to install these using command [python3] -m pip install \--user [module], where [python3]
is the call for the user's Python 3.


NOTE: since (at least Linux) Python 3.12=> it seems that just calling pip to install packages user or systemwide is not anymore
accepted. You have to either have virtualenv/venv in use, or add --break-package-system in the 'pip install' command,
which is not advisable. Third option, if you want to have the python modules installed system-wide in the proper way,
 is to use system package manager to install the python pachages, e.g. 'sudo apt install python-numpy' etc.. Your mileage may
vary, but matplotib, numpy, scipy are good to have and extensively used in scientific python so why not have them systemwide
(ok, there are reasons, but then you know your situation better)? In short, it is quite ok to use apt python-\<package name\> to
install all the necessary packages here. Or, use virtualenv/venv.



Some helper tools in the GUI have other dependencies which currently come with Python but might not be in the future, let us know if something is missing.

Next you will be asked if the Fortran model should be compiled. If this is succesful (if not, see below), a script file is written in the root folder, and the GUI can be started from there by calling "sh run_arca.sh"

* If the compiling failed, it might because the netCDF4 libs were not properly configured in the makefile. These would vary from one system to another, and therefore we cannot guarantee that the makefile currently is able to find them. In this case open the makefile, and comment the line which starts "NETLIBS" and uncomment the next line. Also if you are using some other Fortran compiler than gfortran, you need to define this in the beginning of the makefile (F90 = gfortran).

## Usefull (but optional) software

### Kinetic PreProcessor (KPP)

You will need the [Kinetic PreProcessor (KPP)](https://kpp.readthedocs.io/en/stable/) to [create your own chemistry systems](Create-chemistry-scheme). ARCA currenty works with code produced with KPP 3.xx. However, you can use ARCAs Create chemistry scheme tool even without KPP, you will get the definition file for KPP, but you will not be able to take the final step of putting the new scheme to use in ARCA.

Installing KPP is straightforward if you follow the instructions on their site. Installation on Windows can be done using Cygwin terminal or WSL.


### UManSysProp

You can clone the UManSysProp repository [https://github.com/loftytopping/UManSysProp_public](https://github.com/loftytopping/UManSysProp_public) in your chosen location - it does not need to be in the ARCA directory. The [Create saturation vapour pressure file tool](https://github.com/pclusius/arca-box/wiki/Define-which-gases-contribute-to-SOA-formation) needs to know the location of the installation, and is defined in the tool manually upon first use.


## How to use ARCA box?

[Learn more of using ARCA from this video.](https://wiki.helsinki.fi/xwiki/bin/view/arca/ARCA%20online%20manual/Quick%20start%20of%20ARCA/)

Note that the program is constantly developed and the look and functionality minstallationay differ from this video.


### Installation troubleshooting

If you get errors when installing the Python modules, try upgrading pip:

python3 -m pip install --upgrade pip

and then run the setup.py again.

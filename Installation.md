# Basic Installation
The basic installation of the add-on is very simple. Download the repository as a
`.zip` file using the **Download ZIP** button at the top right of the repository
[main page](https://github.com/zanoni-mbdyn/blendyn/). 

> NOTE: please check that the current active branch is "master", unless you are
> an MBDyn developer or, in general, have access to the bleeding edge MBDyn's 
> repository.

In [Blender](http://www.blender.org/), go to `File -> User Preferences -> Add-ons`
and then click on the `Install from File...` button and locate the `.zip` file
that you have downloaded. The add-on will be shown under the `Animation`
category. You will have to activate it in the usual way, by clicking on the
checkbox on the right.

> If, upon the activation of the add-on, complaints that the `numpy` package
> is not installed, please follow the instructions below to install `pip`, if
> it is not already present in your system, and then install `numpy` with
>
> `# pip install numpy`
>
> or
>
> `# pip3 install numpy`

---
![User preferences panel of Blender --- Add-ons tab](images/blender_user_pref_1.png)
---

Additionally, for some elements (like beams, for example) to be 
visualized correctly, you need to activate the `Auto Run Python Script` 
option in the `File` tab of the Blender User Preferences, as shown in 
the picture below.

---
![User preferences panel of Blender -- File tab](images/blender_user_pref_2.png)
---

# Optional Packages 
A few optional packages are needed to enable importing
[MBDyn](https://www.mdbyn.org/) results in
[NetCDF](http://www.unidata.ucar.edu/software/netcdf/) format, which in turn is
needed to enable the plotting of [MBDyn](https://www.mbdyn.org/) from the 
[Blender](https://www.blender.org) interface.

**Important note:** some bugs have been reported using the latest version of Blendyn
with Blender 2.76 under Ubuntu. Apparently, the bug is related to Blender code and 
not Blendyn code, since it doesn't appear in other versions of Blender and neither in
the same version on a different platform (our test case was Blender 2.76 on Mac OsX). 
In this cases, a possible solution is to install a different version of Blender using 
precompiled binaries available on the [Blender website](https://www.blender.org). 
To use the system standard Python intallation with a Blender pre-compiled binary, 
you can follow [these instructions](https://docs.blender.org/api/current/info_tips_and_tricks.html#bundled-python-extensions). Be sure to download a version of Blender that is designed to use the
same Python version that is available on your system.

## GNU/Linux
### Fedora
Just install Blender from the repos (This is **important**, as the Blender
version from the repos will work with the *system* version of Python, and does
not come with a bundled python distribution) and install the python packages needed to
support the additional features.
You can do it with [pip](https://pypi.python.org/pypi/pip), that in turn you can install with 
- - - 
`# dnf install python3-pip`
- - - 
For NetCDF support:
- - -
`# pip install netCDF4 `
- - - 
for plotting support: 
- - -
`# pip install pygal cairosvg tinycss lxml cssselect`
- - - 
Notice that NetCDF support is currently required to enable plotting.
Other system packages might be required by `pip` during the installation, for example
`hdf5-devel`, `python3-cffi`, `libffi-devel`, `netcdf4-python3`. Pay attention
to the error messages, as you should always do :)

### Ubuntu and OpenSuse
The procedure is similar to the Fedora one. Again, this assumes that you have
installed Blender *from the distribution repos*. Install
[pip](https://pypi.python.org/pypi/pip) if it is not installed yet
- - - 
`# apt-get install python3-pip`
- - - 
then install the python packages. For `NetCDF` support
- - -
`# pip3 install netCDF4`
- - -
You might be warned by `pip3` that some required libraries are not installed in
your system (quite probably at least `libhdf5-dev`). You can do it in the usual 
way with `apt-get` or `aptitude`.

For plotting
- - -
`# pip3 install pygal cairosvg tinycss lxml cssselect`
- - -
Again, NetCDF support is required to enable plotting.
Pip might tell you that some dependencies are not met. For example, it might ask
you to install also `libffi`. If that is your case, you can do it in the usual
way with
- - - 
`# apt-get install libffi-dev`
- - -
Please be aware that I'm not totally sure that the development package is needed
here: `pip` might be happy with just the regular `libffi` package.
In OpenSuse, the NetCDF packages required to enable NetCDF support to both MBDyn and Blendyn can be installed with<sup>[1](#thankspitton)</sup>
```
# apt-get install libnetcdf_c++-devel
# apt-get install netcdf-devel
```

### MacOSX
This is were things get interesting. I'll just give my experience with `OsX
10.9.5`, `Blender 2.76b` and `MacPorts`. Be aware that YMMV, greatly, if you
try other combinations.

First install the python34 port and the related pip port:
- - -
`# port install python34 +readline`

`# port install py34-pip`
- - -
the `+readline` variant is useful if you plan to also use this python version
interactively from command line, otherwise it can be dropped.
Now you can install the python packages with pip
- - - 
`# pip3.4 install netCDF4 (for NetCDF support)`

`# pip3.4 install pygal cairosvg tinycss lxml cssselect`
- - -
Again, the second row is useful only if you want to enable plotting.
Now you have installed everything you need. You need now to make sure that
Blender bundled python distribution can see the packages. 
The simplest way is to make a simlink of the `site-packages` MacPorts folder to
the one in the Blender application folder:
- - -
`$ cd /Applications/blender-2.76b-OSX_10.6-x86_64/blender.app/Contents/Resources/2.76/python/lib/python3.4 `

`# ln -s /opt/local/Library/Frameworks/Python.framework/Versions/3.4/lib/python3.4/site-packages site-packages`
- - - 

### Windows
The following guide<sup>[2](#thankssurra)</sup> will provide help in the installation of 
both [MBDyn](https://www.mdbyn.org/) and Blendyn in Windows 10 operating system, using
the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/about)
feature. It assumes that WSL is installed, so please refer to the linked page on the
Microsoft documentation to get started from scratch. This guide also assumes that
the distribution installed in the WSL is Ubuntu, so the part related to the  
[MBDyn](https://www.mdbyn.org/) installation can be used also as a reference for a
_Blendyn-friendly_ MBDyn installation.

Open WSL and install the required (first `apt install` line) and additional 
(second `apt install` line) packages for MBDyn:
```
# apt update
# apt install make gcc g++ gfortran
# apt install liblapack-dev libnetcdf-dev libnetcdf-cxx-legacy-dev
```
<a name="thankspitton">1</a>: Thanks to Stefano Francesco Pitton for the tip.
<a name="thankspitton">1</a>: Kindly sponsored by Jacopo Surra.

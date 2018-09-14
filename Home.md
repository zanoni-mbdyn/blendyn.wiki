Welcome to the **Blendyn** wiki!  

![Blendyn Logo](https://github.com/zanoni-mbdyn/blendyn/wiki/images/blendyn_logo_subtitle_big.png)

**Blendyn** is a postprocessing tool that helps creating 3D animations from 
multibody simulation result files.

**Blendyn** was formely known as **mbdyn-blender**: what would have been 
version 1.5.0 of **mbdyn-blender** was renamed **Blendyn**.

**Blendyn** is a [Blender][1] add-on, written in
Python, that allows to import the output of the
[free](http://www.gnu.org/philosophy/free-sw.html), general purpose multibody solver
[MBDyn][2] developed at the [Department of Aerospace Science and Technology](http://www.aero.polimi.it/) of [Politecnico di Milano
University](http://www.polimi.it/). [MBDyn][2] does not
come with a built-in graphical pre- or post-processor, as it is able to process
text-only input files and generates either text or binary (in
[NetCDF](http://www.unidata.ucar.edu/software/netcdf/) format) output. The
purpose of the **Blendyn** add-on is to exploit the numerous features of
the 3D graphics software [Blender][1] to post-process
[MBDyn][2] output data. The add-on is, therefore, strictly
a post-processor, but the goal is to make it as useful as possible also during
the model definition phase.

Viewed from the perspective of the [Blender][1] user, **Blendyn** is an add-on
that provides the ability to animate a 3D model in a totally physics-based way,
provided one has a strong motivation in learning how to build an [MBDyn][2]
model for this purpose :)

Please note that in the current state, the add-on is not complete,
especially regarding the visualization of [MBDyn][2]
*elements*, i.e. algebraic joint, deformable components,
aerodynamic/hydraulic/electrical systems, and so on. Any feedback, help, feature
request is welcomed but please be aware that the project is currently maintained
mostly by a single developer (yes, that would be me). So...

---
> *Patience is the calm acceptance that things can happen in a different order
> than the one you have in mind.*
>
>                                                            David G. Allen
---


  [1]: https://www.blender.org/
  [2]: https://www.mbdyn.org/
  [logo]: images/blendyn_logo_subtitle_big.png "Blendyn: power MBDyn with blender graphics; power blender with MBDyn physics!"

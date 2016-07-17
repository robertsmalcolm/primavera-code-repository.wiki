Welcome to the primavera-code-repository wiki!
This repository is used to hold open source code relating to the EU Horizon 2020 project PRIMAVERA.

The code in the python/gridsmoother directory is being used in a manuscript ready for submission, Roberts et al 2016: Impact of ocean resolution on coupled air-sea fluxes and large-scale climate.
This code uses other python packages, specifically the Iris and related packages
http://scitools.org.uk/iris/docs/latest/index.html
which details the method for installation and dependencies required.

The gridsmoother algorithm is a box-car spatial filter. This is a low pass filter which calculates the average value from points within the box definition to produce a smoothed field removing the higher frequency values. It has been modified from the classical definition in order that it can be applied to global data on a sphere - as the poles are approached the box reduces its meridional extent.


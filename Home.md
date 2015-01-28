# Welcome to the MatlabSPRTSim wiki!

This was the simulation code used for my [thesis](https://rucore.libraries.rutgers.edu/rutgers-lib/42459/) and this [paper](http://ieeexplore.ieee.org/xpl/abstractAuthors.jsp?reload=true&arnumber=6956849).

The gist of the simulation is to run the prioritization algorithm described in the aforementioned papers on an increasing set of channels. For performance the code is separated into two portions, the simulation portion and the plot generation portion. The simulation portion was written to take advantage of the parallel processing capabilities for the Linux platform. That said there was no attempt made to be memory efficient.  There are various helper tools littered about the directories. Most of them are self documented. 

As with most grad student thesis code I'm betting there are some pitfalls in here, so buyer beware. Feel free to contact me if you have questions. 
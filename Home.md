# Welcome to the MatlabSPRTSim wiki!

This was the simulation code used for my [thesis](https://rucore.libraries.rutgers.edu/rutgers-lib/42459/) and this [paper](http://ieeexplore.ieee.org/xpl/abstractAuthors.jsp?reload=true&arnumber=6956849).

The gist of the simulation is to run the prioritization algorithm described in the aforementioned papers on an increasing set of channels. For performance the code is separated into two portions, the simulation portion and the plot generation portion. The simulation portion was written to take advantage of the parallel processing capabilities for the Linux platform. That said there was no attempt made to be memory efficient.  There are various helper tools littered about the directories. Most of them are self documented. 

As with most grad student thesis code I'm betting there are some pitfalls in here, so buyer beware. Feel free to contact me if you have questions. 



Standard GPL disclaimer. 

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License
    along with this program.  If not, see <http://www.gnu.org/licenses/>.
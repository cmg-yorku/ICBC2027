# Supporting page for ICBC 2027 demo submission \#99: *"Separating simulation infrastructure from consensus protocol logic in the CNSim framework"*

## Overview
The tools and scripts are currently maintained separately in three different repositories.

- [CNSim-engine](https://github.com/cmg-york/cnsim-engine/) contains the simulation infrastructure in the form of an object-oriented framework.
- [CNSim-bitcoin](https://github.com/cmg-york/cnsim-bitcoin/) contains the CNSim-engine-based Nakamoto consensus implementation and attack.
- [CNSim-tools](https://github.com/cmg-york/cnsim-tools/) contains an R library for analyzing and visualizing data CNS.

## To Run Simulations
- Clone [CNSim-engine](https://github.com/cmg-york/cnsim-engine/) and [CNSim-bitcoin](https://github.com/cmg-york/cnsim-bitcoin/) under the same directory (so that they are sibling directories).
- Compile and install `cns-engine` in your local maven repository. Precise directions can be found in the corresponding [README](https://github.com/cmg-york/cnsim-engine/)
- Compile `cns-bitcoin` and run tests. Custom simulations can be developed and run according to the corresponding [README](https://github.com/cmg-york/cnsim-bitcoin/)

## Demo plan
For live demonstration at the conference, depending on format and allotted time, we propose to go over our Nakamoto implementation and show: (a) key implementation details (how the engine is instantiated for a concrete protocol), (b) configuring and executing simulation runs, (c) output analysis and visualization. An exploration of Nakamoto consensus behavior under different block sizes is proposed as an accessible example for demonstrating the above.



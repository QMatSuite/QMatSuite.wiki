Welcome to the quantumVITAS wiki!

_**Require:**_
Java Runtime Environment (JRE) 1.8: https://java.com/en/download/
Supported operating systems:
* Windows
* Linux (Ubuntu 19 and 20 tested)
* Mac OS (only partially, some functions like running calculations are not implemented)

_**Quick start:**_
For the choice of download file, installation and program usage, please refer to the [official website page](https://www.quantumvitas.org/quick-start/) as well as in [YouTube channel](https://www.youtube.com/channel/UCgQPek4ZSo_yL7wEjIhxvfA). A tutorial can be found [here](https://www.youtube.com/watch?v=Y_tDGL3TBbc). For first time user, please download the large compressed file according to your operating system. Later to update QuantumVITAS to newer version, please only download the core program (.exe for Windows or .jar for Linux) which is within a few megabytes and replace the old core program.

_**Useful hacks:**_
* For deleting or duplicating calculations/projects, please close the program and do it manually from your operating system, and then run the program again. It will recognize the changes. You can also rename them in this way, although now you can do that by right clicking on the left treeview in the program.
* For converting .cif file or VASP POSCAR to Quantum ESPRESSO input (to paste into QuantumVITAS), please check [this online tool](https://www.materialscloud.org/work/tools/qeinputgenerator).
* If you generated atomic positions list by hand (with this format "Co 0.0 0.0 1.0"), you can add one line "ATOMIC_POSITIONS (crystal)" in front (without quotation marks. Change the unit if not in crystal unit) and paste into QuantumVITAS. This additional line is necessary to trigger the reading of positions by QuantumVITAS. For kpoints, the additional line would be "K_POINTS (crystal)".
* For choosing the k-path for band structure calculation, please check [this online tool](https://www.materialscloud.org/work/tools/seekpath).
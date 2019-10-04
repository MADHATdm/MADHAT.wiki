## Required Libraries 

MADHAT is dependent on [Boost](https://www.boost.org/) libaries. 

[Documentation for Boost version 1_70_0](https://www.boost.org/doc/libs/1_70_0/)

#### Boost Installation Instructions:

Brief instructions for Linux, Mac OS, and Windows are below, and full installation instructions for Boost can be found [here](https://www.boost.org/doc/libs/1_70_0/more/getting_started/index.html).

Once the installation is complete, you must edit line 5 of the MADHAT `Makefile` so that it specifies the correct path and version for your Boost installation, eg.
```
BOOST = [Path to Boost]/boost_1_70_0
``` 

**Windows:** Download [boost_1_70_0.zip](https://www.boost.org/users/history/version_1_70_0.html) or [boost_1_70_0.zip](https://www.boost.org/users/history/version_1_70_0.html) and unpack it to install a complete Boost distribution

**Linux and Mac OS:** Download [boost_1_70_0.tar.bz2](https://www.boost.org/users/history/version_1_70_0.html)
In the directory where you want to put the Boost installation, execute
```
tar --bzip2 -xf /path/to/boost_1_70_0.tar.bz2
```
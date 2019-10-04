## Make Instructions

If Boost libraries are not already installed, start [here](https://github.com/MADHATdm/MADHAT/wiki/Required-Libraries).

Note: you must edit line 5 of the MADHAT `Makefile` so that it specifies the correct path and version for your Boost installation, eg.
```
BOOST = [Path to Boost]/boost_1.70.0
``` 

**To make the MADHAT executable, run the command `make` in the main MADHAT directory.**\

To remove old files, run the command `make clean` in the main MADHAT directory.


## Verifying Your Installation

The input
```
./madhat Set1.dat 0.95 dmtest.in
```
should produce an output file `Output/dmtest_Set1_0.9500.out` that contains the following output:
```

```
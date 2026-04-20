You've decided you want to search for new physics! Great!

Let's start by getting things set up. You'll first need to get working versions of c++, ROOT and CMake (see README for versions). If you're running this on your own machine then a package manager like anaconda is good for getting ROOT working easily, if you're on a Fermilab uBooNE machine, then run the following:

General uboone setup:

1) `source /cvmfs/uboone.opensciencegrid.org/bin/shell_apptainer.sh`
2) `source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh`
3) `setup uboonecode v10_04_07_20 -q e26:prof`
4) `setup cmake v3_27_4`
5) `cd /exp/uboone/app/users/<username>`

Get and build minimal uscope

6) `mkdir uSCOPE_tutorial`
7) `cd uSCOPE_tutorial`
8) `git clone https://github.com/magnushandley/MicroSCOPE.git --branch minimal_uscope`
9) `cd MicroSCOPE`
10) `mkdir build`
11) `cd build`
12) `cmake ..`
13) `make`

Which hopefully builds the repository for you!


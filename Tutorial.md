You've decided you want to search for new physics! Great!

Let's start by getting things set up. You'll first need to get working versions of c++, ROOT and CMake (see README for versions). If you're running this on your own machine then a package manager like anaconda is good for getting ROOT working easily, if you're on a Fermilab uBooNE machine, then run the following:

1) `source /cvmfs/uboone.opensciencegrid.org/bin/shell_apptainer.sh`
2) `source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh`
3) `setup uboonecode v10_04_07_20 -q e26:prof`
4) `setup cmake v3_27_4`
5) `cd /exp/uboone/app/users/<username>`
6) `mkdir uSCOPE_tutorial`
7) `cd uSCOPE_tutorial`

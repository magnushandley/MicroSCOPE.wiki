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

Now let's actually do something.

For this example, we'll use a single HNL ntuple for 150 MeV HNLs decaying with pi0's as the visible final state in MicroBooNE.
This can be found here: `/exp/uboone/data/users/mhandley/surprise_hnlgen/fullproduction/central_value/150_pi0_RHC_CV_surprise.root`

Your first task is to slim the file to only include five branches: 
* The run number (`run`)
* The subrun number (`sub`)
* The event number (`evt`)
* Whether the event contains a slice satisfying the pandora neutrino slice selection (`slice_orig_pass_id`)
* The reconstructed energy on the Y plane (`NeutrinoEnergy2`)

To do this, modify the empty `MicroSCOPE/config/tutorial_slimmer_config.cfg` file, adding in the input file name, an output file name, a sample label (given that this is signal, maybe call it something like 150_MeV_pi0_signal) the variables you want to keep (separated by spaces), a label for the run number (take your pick!), and the tree (for PELEE files, `nuselection/NeutrinoSelectionFilter`).

To run:

* `cd run`
* `./run_slimmer ../../config/tutorial_slimmer_config.cfg`

Then using your favourite TTree viewer tool, check that it has slimmed as you expect!
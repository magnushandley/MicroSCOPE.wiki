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

Now let's actually do something!

## The Slimmer Module

For this example, we'll use a single HNL ntuple for 150 MeV HNLs decaying with pi0's as the visible final state in MicroBooNE.
This can be found here: `/exp/uboone/data/users/mhandley/surprise_hnlgen/fullproduction/central_value/150_pi0_RHC_CV_surprise.root`

### Basic slimming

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

Then, using your favourite TTree viewer tool, check that it has slimmed as you expect!

### Derived variables

The way _I_ manipulate data with MicroSCOPE typically leverages the power of ROOTs [RDataFrame (RDF) objects](https://root.cern/doc/v632/classROOT_1_1RDataFrame.html). These allow almost arbitrary manipulation, are well vectorised and efficient. 

Here, we're going to leverage the .Define function which allows you to add a new column to the RDF. The syntax for this (check the documentation for more complex usage) takes either a simple ROOT expression, or a lambda function, and therefore allows you to perform almost any operation across the tree structure.

Let's define a new column, corresponding to the energy squared. We're going to do this in two ways within MicroSCOPE. First, we'll do this within the module itself so you can see what's going on, and then I'll show you how to move the logic out into a config file, so you aren't faffing about with the module itself all the time.

Approach 1)

* Uncomment the line `df_int = df_int.Define("new_variable", "expression or lambda function");`, replace `new_variable` with something like `"energy_squared"`, and the expression with `"NeutrinoEnergy2 * NeutrinoEnergy2"`.
* Add the new variable into the `.Keep` field of the config (otherwise it will delete your nice new variable!)
* Recompile and re-run

Approach 2) 

(if you've tried approach 1, comment out or remove your changes)
* Uncomment the following block \
`for (const auto& op : logicConfigs) {                                   `\
    `df_int = LogicRegistry::Instance().Apply(df_int, op);               `\
`}  ` 
* Add the following to your config file:

`# Logical operations`\
`Slimmer.Operations square_energy`

`Slimmer.Operation.square_energy.Type define_expression` \
`Slimmer.Operation.square_energy.Output energy_squared`\
`Slimmer.Operation.square_energy.Expression NeutrinoEnergy2 * NeutrinoEnergy2`

* Re-compile and run

## The Preselection Module

To start with, let's just get the preselection module to do what it says on the tin: _selection_. We'll play with how to get nice plots, and compute systematics for those plots later.

Start with the `tutorial_preselection_config.cfg` file.

* Add one input file: for this, use the output of the slimmer from before as your input here.
* Decide what you want your output file to be called, add the tree name (like in the slimmer), and add a run label
* Add a label for the sample (this is only used for the plotting, so could be whatever you want!)
* Add a sample type: these actually dictate how the sample is treated for systematics calculations and plotting later, so matters a bit more. The acceptable sample types are `beamoff`, `overlay`, `dirt`, `signal`, and `data`. This sample is signal.
* Add a sample weight. This is generally dictated by POT scaling and is a global scale factor applied per sample when plotting. In this case just put 1.0

Now add a cut! The RDF cut parsing accepts all the standard expressions you might use in a TTree::Draw command. Here, let's do a very simple cut by requiring that there was a neutrino slice in the event. For this add `slice_orig_pass_id == 1` to the `Preselection.Cuts` field. If you wanted to add more than one, these should be separated by commas.

Re-compile and re-run!


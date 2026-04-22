Given the huge amount of available reco information in modern MicroBooNE MCC9.10/SURPRISE ntuples, it is often advantageous to only keep the branches you really need. At the same time, it's often useful to create new branches with derived variables not initially in the input ROOT TTree.

As with many of the modules, efficient data manipulation is performed by ROOT RDataFrame objects. These allow you to fairly trivially define new branches based on standard root expressions or through arbitrarily complex lambda functions. The slimmer module allows you to do this in three ways (see the [[Tutorial]] for some examples). 

* You can define an expression in-line
* You can move the same expression into the config file, called through a pre-existing define_expression command
* You can define your own complex lambda and either use it in line or house it in the LogicOps.cxx file, which then allows you to call it from the config file

Currently, the standard output compression level seems to work for me, but feel free to tweak this if you find differently!
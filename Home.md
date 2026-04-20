**Welcome to the MicroSCOPE wiki!**

MicroSCOPE is a framework originally designed for "APE-like" BSM searches within MicroBooNE. The APE (Astro-Particle and Exotics) working group typically deals with searches that have a fairly standard workflow, which goes something like:

1) Derive any additional variables you need, get rid of unnecessary branches.
2) Apply some loose cuts as part of a preselection
3) Train a BDT to give you a signal-ness score for your events
4) If data and MC agree well enough, set expected (and eventually observed!) limits on your BSM model, generally using CLs.

This framework doesn't assume that you will follow this pattern (nor should you, necessarily!) but hopefully provides the tools to do so, and the framework to add any extra tools you might want to use.

For a simple, minimal example going through the basic ideas of modules and data manipulation within MicroSCOPE, see the [[Tutorial]].


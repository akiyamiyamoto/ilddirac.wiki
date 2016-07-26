Welcome to the ilddirac wiki!

ilddirac is a tool for ILD MC production based on DIRAC and iLCDirac.

A command to start ILD MC production chain is
$ python ILDProductionChain.py dry_or_nodry_switch config_file

dry_or_nodry_switch : either "dry" or "nodry"(default). "nodry" is just for test. "dry" is to actually submit the job.
config_file : defines run parameter. A sample file for mokka job is ILDDBD-mokka-example.cfg and one for marlin job is ILDDBD-marlin-example.cfg.



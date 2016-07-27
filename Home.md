# Welcome to the ilddirac wiki!

ilddirac is a tool for ILD MC production based on DIRAC and iLCDirac.

# A command to start ILD MC production chain is
$ python ILDProductionChain.py dry_or_nodry_switch config_file

dry_or_nodry_switch : either "dry" or "nodry"(default). "nodry" is just for test. "dry" is to actually submit the job.
config_file : defines run parameter. A sample file for mokka job is ILDDBD-mokka-example.cfg and one for marlin job is ILDDBD-marlin-example.cfg.

# Git tips
After standard ilcdirac installation, move to the nstalled directory, then do

     $ mv ILCDIRAC ILCDIRAC-orig
     $ git clone https://gitlab.cern.ch/sailer/ILCDIRAC.git
     $ git checkout ildProdAdaption
     $ git remote add gh https://akiyamiyamoto@github.com/akiyamiyamoto/ilddirac.git
     $ git fetch gh   # This command will take a long time.
     $ git checkout -b newRec gh/master  # checkout master branch in github as a local newRec branch.
 
     $ cd <any_where>
     $ git clone https://(your_account)@github.com/akiyamiyamoto/ildprod.git 

    



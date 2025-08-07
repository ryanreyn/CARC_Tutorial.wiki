Due to the need for upgrading hardware, it is necessary to migrate each user's entire project directory on CARC wholesale periodically (about every 10 years according to Luigi). The `carc-migrate` wrapper provided in this repository encapsulates a workflow for doing exactly that which includes full `rsync` based copying and post-migration file validation via a `checksum` comparison between the originals and copies. This migration workflow casts the entire process into a multithreaded compute node (32 CPUs) that is authorized to run on CARC for the maximum wall time of 28 days (technically 30 but sometimes CARC gets funky at the absolute limit).
To run `carc-migrate` the user must simply install the `carc_tutorial` conda package from my personal conda channel **ryanreyn** and then activate the conda environment they choose to install `carc_tutorial` into. Once the user's environment is activated, they can call `carc-migrate` from anywhere in their filesystem. Calling the `--help` flag of `carc-migrate` will provide a description of how to use the wrapper. Put simply, the user simply needs to call `carc-migrate` and provide the **absolute** path to their project directory under the `-d` flag and the wrapper will handle the rest. The full process can be done with the following sequence of commands:
```
conda activate <env-of-your-choice>
conda install -c ryanreyn carc_tutorial
carc-migrate --help (to see the manual)
carc-migrate -d <your-project-directory> (as an absolute path, starting with /project/)
```
If you don't have any conda environments already installed on the cluster you can replace the first two lines of the above block with this command
```
conda create -n <name-of-new-env> -c ryanreyn carc_tutorial
```
You can always check on your migration job after you've sent it off to run using the handy `squeue` function
```
squeue -u <your-username>
```
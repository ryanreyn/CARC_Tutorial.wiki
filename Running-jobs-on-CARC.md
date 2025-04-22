## Jobs tutorial workflow on CARC
With our tutorial repository in hand, and a strong fundamental understanding of how to set up git for version control in the CARC remote environment, let's go ahead and learn how to run some jobs. Jobs are managed on CARC using a specific job scheduling software called ***Slurm***. ***Slurm*** basically does all the heavy lifting of finding compute nodes to run your job on with the right specifications, and passing the code you want to run there and then passing back any output to the locations you specify.

### Types of jobs and Slurm file structure
There are two kinds of jobs you can run on CARC: *direct* submissions where you simply write a ***Slurm*** script detailing the necessary computational specs and run a script a single time in that job, and *batch* submissions where you create many individual jobs that each run the same process on one specific set of conditions. This tutorial includes files for running submissions both ways. Regardless of the job submission type, your `.slurm` file being in the following format
```
#!/bin/bash
#SBATCH -p <partition name>
#SBATCH -A <account name>
#SBATCH -t 2-00:00:00
#SBATCH --mem=32gb
#SBATCH --cpus-per-task=8
#SBATCH --out=<output file>
#SBATCH --error=<error file>
```
The first line, `#!/bin/bash` tells our `.slurm` file that we want to use *bash* as our interpreting language. The remaining lines that begin with `#SBATCH` are key for telling our job submission file what specifications to use. The `-p <partition name>` and `-A <account name>` flags are particularly important as they dictate to the job what compute nodes it is allowed to use, and the account that is authorized to run these jobs. For a complete list of possible `#SBATCH` flags that can be used for job submission you can review this [support page](https://www.carc.usc.edu/user-guides/hpc-systems/using-our-hpc-systems/slurm-cheatsheet) created by CARC. After adding these lines to sufficiently define the specifications and resources for the job, we can add whatever lines we need to call the necessary programs and files to execute the process we are interested in running. Typically, it is recommended to create a separate code file in whatever language you are using (e.g., Bash, Python, R script) and call that file in our `.slurm` submission file. For instance, in the `submit-test_script.slurm` file provided here, we set up our job before calling a python script titled `example-code.py` to execute the process itself.

### Batch submitting jobs
To batch submit a job, we need to create additional *shell* scripts (scripts that use *bash* as the interpreting language) to manage the creation and execution of a list of job files. Batch submissions typically encompass the following scripts/files:
- Job file spawn script (*bash*)
- Template job submission script (*slurm*)
- Job submission manager script (*bash*)
- Data file(s) (*.tsv, etc.*)
- Template run file (*bash, python, R, etc.*)

Some of these, such as the run file, job submission script, and data file(s) are files we already encountered while learning about direct submissions, but will each have specific tweaks to accomodate a batch architecture. An example of each of these files is provided as part of this tutorial with descriptions throughout to demonstrate the purpose and construction of each file type. The key difference between direct and batch submissions is that the run and job files for a batch submissions are ***templates*** rather than fully complete files. These template files can no longer be run directly and require the user to substitute in specific values for dummy variables present throughout each file. 

For example, in `batch-submit-test_script.slurm` we see that the line calling python to run our run scripts says `python sub_python` rather than `python example-code.py`. The variable `sub_python` now stands as a placeholder for the name of any `.py` script. This template structure allows us to use a script such as `spawn-runs.sh` to create a many copies of the job submission and run files that each runs a specific combination of values for the independent variables in our run script as defined in the data file. These values can be substituted into copies of the template file using the *stream editor* program, `sed`. For instance, we can substitute the value `sub_python` from our job submission script for a unique `<run name>` using `sed`
```
sed -i -e s@sub_python@${<run name>}@g batch-submit-test_script.slurm
```
This specific `sed` command would substitute the value `sub_python` in place in our template submission file, so in practice we would create a unique name for the resulting `.slurm` file based on the current run conditions, so as to avoid overwriting our template file.

### Typical workflow of a batch submission
To actually create and run the job files created by our batch scripts, batch submission typically happens in the following order:
- Creating the necessary template files for the `.slurm` job submission file and run file (in whatever language you are using)
- Making sure the relevant data files and support scripts are added to the working directory of your job files
- Spawning the runs using the `spawn-runs.sh` script
- Submitting the runs using the `jobs-submitter.sh` script
- Supervising the jobs, checking error and output, and fixing code bugs
- Repeating the spawn and submission with new versions of the template files

In practice, calling these scripts would look like this, with some standard output after each functional call
```
./spawn-runs.sh
<some standard output letting you know files were generated without issues>
./jobs-submitter.sh
<some standard output letting you know the jobs were successfully submitted>
```
The `./` is an easy way to tell the command line to run a *bash* script. If you get a permissions error, remember that you can use `chmod 755` to give the command line the proper permissions to run your scripts. The oftern iterative nature of this approach is one of the many reasons that projects with advanced batch submission requirements are excellent candidates for version control via a Github repository as you can `commit` and `push` versions of the template (and other) files to ensure you never lose previous versions in the event you create a major code error while modifying your files!
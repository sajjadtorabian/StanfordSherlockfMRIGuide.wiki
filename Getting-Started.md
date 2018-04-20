# Getting Started
**Logging in to Sherlock**

Open a terminal, and type:
```bash
kinit [SUNet ID]@stanford.edu
```
It requires you to enter your password. Type your password, enter, and then type the following which establishes an SSH connection to the server:
```bash
ssh -X [SUNet ID]@sherlock.stanford.edu
```
This will login you into the **login/head node** which is most of the time very busy and is useful for simple tasks such as moving files. If you need to move files between your local computer and the cluster, you won’t need to establish an SSH connection. Instead, type the following two lines on your local computer’s terminal. This will copy a file from your local computer to Sherlock; /path/to/local/file is the path to the file you want to copy from your local computer, and path/to/remote/file is the path on Sherlock where you want to paste the file):
```bash
kinit [SUNet ID]@stanford.edu
rsync -a --stats /path/to/local/file [SUNet ID]@sherlock-dtn.stanford.edu:path/to/remote/file
```
If you want to do the reverse and copy a file from Sherlock to your local computer, just type the Sherlock path first:
```bash
rsync -a --stats [SUNet ID]@sherlock-dtn.stanford.edu:path/to/remote/file /path/to/local/file
```
## FileSystems
Sherlock consists of filesystems, which each have their own unique properties:

|Name|Description|Quota|Purged?|Backup?|Suggested Uses|
|:---:|:---:|:---:|:---:|:---:|:---:|
|$HOME|Your personal home directory. Small, permanent storage.|15GB/user|No|Yes|Experiment-specific code, analysis outputs (plots, screenshots, notes), locally installed Python modules|
|$PI_HOME|The lab's home directory. Medium-sized, permanent storage.|1TB/lab|No|Yes|Fully analyzed datasets, including: preprocessed data,statistical maps,scan info,behavioral files. **NOTE: Do NOT use PI_HOME to store raw data or intermediate files from preprocessing. These will quickly fill up PI_HOME!**|
|$SCRATCH|Your personal scratch space.|20 TB/user|Every 6 months|No|SCRATCH is a large file system that is less crowded than PI_SCRATCH (since it's all yours!) Set this as your working directory for fmriprep, Nipype workflows, etc.|
|$PI_SCRATCH|The lab's scratch space.|30 TB/lab|Every 6 months|No|Raw NIMS data|

Make sure you are always using the right filesystem for the job. When writing analysis scripts, please refer to each directory by its environment variable (e.g., $PI_SCRATCH), not by its path

## Requesting Compute Nodes
By default, when you log into Sherlock, you're on a login node. Login nodes are only suited for the lightest tasks, like checking and moving files, because resources for login nodes are shared across all users in Sherlock. In order to run code, you’ll need to login into less busy **computing nodes** such as **dev** or **normal** (dev node in the following example):
```bash
sdev
```
By default, dev node allocates 4GB of memory (RAM) and 1 hour of time to the user, which is probably less than what you need. In order to request more (8GB which is also the maximum in dev) you can do:
```bash
sdev -m 8GB
```
Don't forget to add "GB" after 8 because otherwise it would allocate 8MB of memory! Need more than 8 gigabytes? Then other nodes like **normal** are there for you! Below is a list of all the nodes you can use:

|Queue name|Default time limit per job|Max runtime per job|Max cores per user|Default memory per core|
|:---:|:---:|:---:|:---:|:---:|
|normal|2 hr|48 hrs|512|4 GB|
|dev|1 hr|2 hrs|2|4 GB|
|bigmem|2 hr|16 hrs|32|48 GB|
|gpu|2 hr|48 hrs|32|16 GB|
|long|2 hr|7 days|256|16 GB|

You can get up to 62GB on the normal node:
```bash
srun --mem 62G --pty (for interactive mode) bash # or if you need even more memory:
```
```bash
srun -p bigmem
```
Need more **time** than the default on a node? Here is an example of how to request 4 hours on the normal node (default = 2 hours):
```bash
srun --time 4:00:00 --mem 8GB -p normal --pty bash
```
You can also request more time on a node using the -t flag. For example, for dev nodes, the default duration is 1:00:00. You can request 2 hours of time (the max) like so:
```bash
sdev -t 2:00:00
```
The more resources you request, the longer you should wait. It just depends on how many people are working with a node or waiting to work with it like you are. To see a list of current users and their jobs:
```bash
squeue -p dev
```
To make sure you've got all you needed, you can see exactly what resources your job is allocated:
```bash
scontrol show job job_ID
```
Need to know what your job ID is? Simply type the following:
```bash
squeue -u userID
```
After logging into a computing node and requesting the memory and time you need, you need to load all the modules you need which in our case for fMRI analysis using the SaxeLab scripts are:
```bash
module (or ml) load spm/8
module (or ml) load matlab/R2012b
module (or ml) load fsl
```
Potential problems if other versions are loaded:

- Matlab runs into graphics problem
- Matlab doesn't take the user to the default directory (we need startup.m which is located in the default directory to run when starting matlab)
- Some SPM functions won't run properly

So make sure to load the right version for each software!

Then, if you need to open Matlab, type:
```bash
matlab
```
Some other useful commands:
```bash
module avail matlab # shows available versions of Matlab on Sherlock
module show matlab # shows paths where module components are installed
module list # lists loaded modules
module purge # clears all the modules from the list
```
IMPORTANT: Follow the steps above if you need to work on Sherlock interactively. Note that you can request interactive mode from any node. The other way of using Sherlock is through batch jobs. Batch jobs wait less to get resources:

http://sherlock.stanford.edu/mediawiki/index.php/SLURMSubmit

You can run batch jobs from any node. They just have to be submitted to Sherlock!
For more information, consult the official Sherlock Wiki and documentation.

This guide is written for two types of users: User1 is a lab member who wants to run analysis scripts and use computational resources at a top level. User2 is a lab member who wants to go deeper and develop scripts or make changes to computational resources. If nothing about the user type is mentioned explicitly in the guide, User1 is intended.

# Getting Started
**Logging in to Sherlock**

Open a terminal, and type:

**kinit [SUNet ID]@stanford.edu**

It requires you to enter your password. Type your password, enter, and then type the following which establishes an SSH connection to the server:

**ssh -X [SUNet ID]@sherlock.stanford.edu**

This will login you into the **login/head node** which is most of the time very busy and is useful for simple tasks such as moving files. If you need to move files between your local computer and the cluster, you won’t need to establish an SSH connection. Instead, type the following two lines on your local computer’s terminal. This will copy a file from your local computer to Sherlock; /path/to/local/file is the path to the file you want to copy from your local computer, and path/to/remote/file is the path on Sherlock where you want to paste the file):

**kinit [SUNet ID]@stanford.edu**

**rsync -a --stats /path/to/local/file [SUNet ID]@sherlock-dtn.stanford.edu:path/to/remote/file**

If you want to do the reverse and copy a file from Sherlock to your local computer, just type the Sherlock path first:

**rsync -a --stats [SUNet ID]@sherlock-dtn.stanford.edu:path/to/remote/file /path/to/local/file**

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

**sdev**

By default, dev node allocates 4GB of memory (RAM) and 1 hour of time to the user, which is probably less than what you need. In order to request more (8GB which is also the maximum in dev) you can do:

**sdev -m 8GB**

Don't forget to add "GB" after 8 because otherwise it would allocate 8MB of memory! Need more than 8 gigabytes? Then other nodes like **normal** are there for you! Below is a list of all the nodes you can use:

|Queue name|Default time limit per job|Max runtime per job|Max cores per user|Default memory per core|
|:---:|:---:|:---:|:---:|:---:|
|normal|2 hr|48 hrs|512|4 GB|
|dev|1 hr|2 hrs|2|4 GB|
|bigmem|2 hr|16 hrs|32|48 GB|
|gpu|2 hr|48 hrs|32|16 GB|
|long|2 hr|7 days|256|16 GB|

You can get up to 62GB on the normal node:

**srun --mem 62G --pty** (for interactive mode) **bash** Or if you need even more memory:

**srun -p bigmem**

Need more **time** than the default on a node? Here is an example of how to request 4 hours on the normal node (default = 2 hours):

**srun --time 4:00:00 --mem 8GB -p normal --pty bash**

You can also request more time on a node using the -t flag. For example, for dev nodes, the default duration is 1:00:00. You can request 2 hours of time (the max) like so:

**sdev -t 2:00:00**

The more resources you request, the longer you should wait. It just depends on how many people are working with a node or waiting to work with it like you are. To see a list of current users and their jobs:

**squeue -p dev**

To make sure you've got all you needed, you can see exactly what resources your job is allocated:

**scontrol show job job_ID**

Need to know what your job ID is? Simply type the following:

**squeue -u userID**

After logging into a computing node and requesting the memory and time you need, you need to load all the modules you need which in our case for fMRI analysis using the SaxeLab scripts are:

**module (or ml) load spm/8**

**module (or ml) load matlab/R2012b**

**module (or ml) load fsl**

Potential problems if other versions are loaded:

- Matlab runs into graphics problem
- Matlab doesn't take the user to the default directory (we need startup.m which is located in the default directory to run when starting matlab)
- Some SPM functions won't run properly

So make sure to load the right version for each software!

Then, if you need to open Matlab, type:

**matlab**

Some other useful commands:

**module avail matlab** # shows available versions of Matlab on Sherlock

**module show matlab** # shows paths where module components are installed

**module list** # lists loaded modules

**module purge** # clears all the modules from the list

IMPORTANT: Follow the steps above if you need to work on Sherlock interactively. Note that you can request interactive mode from any node. The other way of using Sherlock is through batch jobs. Batch jobs wait less to get resources:

http://sherlock.stanford.edu/mediawiki/index.php/SLURMSubmit

You can run batch jobs from any node. They just have to be submitted to Sherlock!

# File Management
## Backing up files on Google Drive
All @stanford.edu accounts have unlimited storage on Google Drive. As an extra precaution, back up your files on Google Drive regularly—especially intermediate processing steps, e.g., preprocessed images, that are too large to store in $PI_HOME but too valuable to risk losing them after six months. Setting up your Google Drive account to sync with Sherlock is easy:

1: On Sherlock 2.0 ([SUNet ID]@login.sherlock.stanford.edu), load the gdrive module (a command line utility for Google Drive):

**module load system gdrive**

2: If this is your first time running gdrive, you'll need to grant gdrive access to your Google Drive account. Do this by running any command that accesses Google Drive without argument, such as:

**gdrive list**

If you've used gdrive before, **gdrive list** will list your Google Drive directories. If you haven't, it will instead show you a URL. On your local computer, enter this URL in your browser of choice and follow the prompts to grant gdrive access to your Google Drive files. (See this tutorial for more detailed examples of how to connect your Google Drive account to gdrive.)

3: Once you're connected to Google Drive, you'll need to create a directory in your Google Drive account where you'll place files from Sherlock. On Sherlock, type:

**gdrive mkdir myProject**

4: When you type **gdrive list** again, you'll see your new directory:
```
Id                                Name       Type Size Created
1mVicjdmqK3ayj3bKX76SBQrWSouxc7xc myProject  dir       2017-11-08 10:52:03
```
The "Id" column contains a unique ID that you'll use to sync your Sherlock files to the new directory you've created on Google Drive. Save this somewhere—the more files you sync to Google Drive, the more annoying it will be to retrieve this ID again whenever you type gdrive list (because the list will keep getting longer).

5: Now that you have the ID, you can sync your files to Google Drive with the following command: **gdrive sync upload $PATH $ID**

Where $PATH is the path to the directory that you'd like to upload the Sherlock, and $ID is the unique ID that you obtained through gdrive list.

(For large directories—such as fMRI datasets—this might take too long or exceed the limits of your login node. I find it helpful to wrap the command above in an sbatch script; that way, you can just launch a job to back up your files and forget about it.)

# Nipype Setup
After logging into Sherlock and changing directory to $PI_HOME, you can run Nipype using the following commands:

**module load singularity**

**singularity**

**singularity run nipype_nipype_latest-2017-05-21-5f2158afbb0a.img**

But how did we generate the image? If you're a User2 member or you're just curious, read the two options below:

(Option 1 currently runs into an error. So Option 2 is suggested)

## Option 1
The first step is to setup Singularity on your Mac (http://singularity.lbl.gov/install-mac). Open a terminal and type the following:

**brew cask install virtualbox**

**brew cask install vagrant**

**brew cask install vagrant-manager**

Then:

**mkdir singularity-vm**

**cd singularity-vm**

**vagrant init singularityware/singularity-2.3.1**

**vagrant up**

**vagrant ssh**

(Don't forget to shut the VM down using the command **vagrant halt** when you no longer need it)

Now you're in the virtual machine and can use singularity:

**vagrant@vagrant:~$ sudo singularity create --size 8000 sll_nipype_container.img**

sll_nipype_container.img is now an empty image (size = 8GB required for Nipype) which will contain the Nipype docker container:

**vagrant@vagrant:~$ sudo singularity import sll_nipype_container.img docker://nipype/nipype:latest**

We have the image now! But it is located in the VM's home directory. Let's copy it to the local host:

First, find what port Vagrant is connected to by running **vagrant port**

The output will look as follow:

**The forwarded ports for the machine are listed below. Please note that**

**these values may differ from values configured in the Vagrantfile if the**

**provider supports automatic port collision detection and resolution.**

**22 (guest) => 2222 (host)**

Then, copy the image to the current directory in your local computer (password is **vagrant**):

**scp -P 2222 vagrant@127.0.0.1:~/sll_nipype_container.img .**

Here is a useful link with more information about the scp command: https://www.alexkras.com/how-to-copy-one-file-from-vagrant-virtual-machine-to-local-host/

The last step is to place the image in a shared folder on Sherlock so that everyone in the lab can run Nipype :)

However, you'll run into an error (export: /opt/mcr/v85/: bad variable name) if you try running this image due to an issue on Docker's end. So the second option is suggested:

## Option 2
The second option uses docker2singularity to create the singularity image. Before using it, we need to setup Docker CE on our vagrant virtual machine (https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-docker-ce):

(Note that you do not necessarily need to use docker2singularity inside the virtual machine, and it works on your local computer too; skip Docker CE installation instructions below in case of the latter. It's however more convenient on vagrant because you'll have singularity there -> exp: you might want to modify your image using --writable)

When you're logged into vagrant (vagrant up & vagrant ssh) enter the following:

sudo apt-get update

sudo apt-get install \  
   apt-transport-https \  
   ca-certificates \  
   curl \  
   software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

Verify that the key fingerprint is 9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88:  
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt-get update
sudo apt-get install docker-ce

Finally, verify that Docker CE is installed correctly by running the hello-world image:
sudo docker run hello-world

Now we can use docker2singularity:
docker run \
   -v /var/run/docker.sock:/var/run/docker.sock \
   -v ~/sajjad:/output \
   --privileged -t --rm \
   singularityware/docker2singularity \
   nipype/nipype:latest
You'll run into the following error after running the code above:
docker: Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Post http://%2Fvar%2Frun%2Fdocker.sock/v1.30/containers/create: dial unix /var/run/docker.sock: connect: permission denied.

As a temporary solution, you can use sudo to run the failed command as root:
sudo usermod -a -G docker $USER
Then, log out of your account and log back into the virtual machine, and you should be able to run the command without any issues.
Now you have the image and can upload it to Sherlock!
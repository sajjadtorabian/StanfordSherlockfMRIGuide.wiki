For more information, consult the official Sherlock Wiki and documentation.

This guide is written for two types of users: User1 is a lab member who wants to run analysis scripts and use computational resources at a top level. User2 is a lab member who wants to go deeper and develop scripts or make changes to computational resources. If nothing about the user type is mentioned explicitly in the guide, User1 is intended.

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

# File Management
## Backing up files on Google Drive
All @stanford.edu accounts have unlimited storage on Google Drive. As an extra precaution, back up your files on Google Drive regularly—especially intermediate processing steps, e.g., preprocessed images, that are too large to store in $PI_HOME but too valuable to risk losing them after six months. Setting up your Google Drive account to sync with Sherlock is easy:

1: On Sherlock 2.0 ([SUNet ID]@login.sherlock.stanford.edu), load the gdrive module (a command line utility for Google Drive):
```bash
module load system gdrive
```
2: If this is your first time running gdrive, you'll need to grant gdrive access to your Google Drive account. Do this by running any command that accesses Google Drive without argument, such as:
```bash
gdrive list
```
If you've used gdrive before, `gdrive list` will list your Google Drive directories. If you haven't, it will instead show you a URL. On your local computer, enter this URL in your browser of choice and follow the prompts to grant gdrive access to your Google Drive files. (See this tutorial for more detailed examples of how to connect your Google Drive account to gdrive.)

3: Once you're connected to Google Drive, you'll need to create a directory in your Google Drive account where you'll place files from Sherlock. On Sherlock, type:
```bash
gdrive mkdir myProject
```
4: When you type `gdrive list` again, you'll see your new directory:
```
Id                                Name       Type Size Created
1mVicjdmqK3ayj3bKX76SBQrWSouxc7xc myProject  dir       2017-11-08 10:52:03
```
The "Id" column contains a unique ID that you'll use to sync your Sherlock files to the new directory you've created on Google Drive. Save this somewhere—the more files you sync to Google Drive, the more annoying it will be to retrieve this ID again whenever you type gdrive list (because the list will keep getting longer).

5: Now that you have the ID, you can sync your files to Google Drive with the following command: `gdrive sync upload $PATH $ID`

Where $PATH is the path to the directory that you'd like to upload the Sherlock, and $ID is the unique ID that you obtained through gdrive list.

(For large directories—such as fMRI datasets—this might take too long or exceed the limits of your login node. I find it helpful to wrap the command above in an sbatch script; that way, you can just launch a job to back up your files and forget about it.)

# Nipype Setup
After logging into Sherlock and changing directory to $PI_HOME, you can run Nipype using the following commands:
```bash
module load singularity
singularity
singularity run nipype_nipype_latest-2017-05-21-5f2158afbb0a.img
```
But how did we generate the image? If you're a User2 member or you're just curious, read the two options below:

(Option 1 currently runs into an error. So Option 2 is suggested)

## Option 1
The first step is to setup Singularity on your Mac (http://singularity.lbl.gov/install-mac). Open a terminal and type the following:
```bash
brew cask install virtualbox
brew cask install vagrant
brew cask install vagrant-manager
```
Then:
```bash
mkdir singularity-vm
cd singularity-vm
vagrant init singularityware/singularity-2.3.1
vagrant up
vagrant ssh
```
(Don't forget to shut the VM down using the command `vagrant halt` when you no longer need it)

Now you're in the virtual machine and can use singularity:
```bash
vagrant@vagrant:~$ sudo singularity create --size 8000 sll_nipype_container.img
```
sll_nipype_container.img is now an empty image (size = 8GB required for Nipype) which will contain the Nipype docker container:
```bash
vagrant@vagrant:~$ sudo singularity import sll_nipype_container.img docker://nipype/nipype:latest
```
We have the image now! But it is located in the VM's home directory. Let's copy it to the local host:

First, find what port Vagrant is connected to by running `vagrant port`

The output will look as follow:
```bash
The forwarded ports for the machine are listed below. Please note that
these values may differ from values configured in the Vagrantfile if the
provider supports automatic port collision detection and resolution.
22 (guest) => 2222 (host)
```
Then, copy the image to the current directory in your local computer (password is `vagrant`):
```bash
scp -P 2222 vagrant@127.0.0.1:~/sll_nipype_container.img .
```
Here is a useful link with more information about the scp command: https://www.alexkras.com/how-to-copy-one-file-from-vagrant-virtual-machine-to-local-host/

The last step is to place the image in a shared folder on Sherlock so that everyone in the lab can run Nipype :)

However, you'll run into an error (export: /opt/mcr/v85/: bad variable name) if you try running this image due to an issue on Docker's end. So the second option is suggested:

## Option 2
The second option uses docker2singularity to create the singularity image. Before using it, we need to setup Docker CE on our vagrant virtual machine (https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-docker-ce):

(Note that you do not necessarily need to use docker2singularity inside the virtual machine, and it works on your local computer too; skip Docker CE installation instructions below in case of the latter. It's however more convenient on vagrant because you'll have singularity there -> exp: you might want to modify your image using --writable)

When you're logged into vagrant (vagrant up & vagrant ssh) enter the following:
```bash
sudo apt-get update
```
```bash
sudo apt-get install \
   apt-transport-https \
   ca-certificates \
   curl \
   software-properties-common
```
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
Verify that the key fingerprint is 9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88:  
```bash
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```

```bash
sudo apt-get update
sudo apt-get install docker-ce
```

Finally, verify that Docker CE is installed correctly by running the hello-world image:
```bash
sudo docker run hello-world
```
Now we can use docker2singularity:
```bash
docker run \
   -v /var/run/docker.sock:/var/run/docker.sock \
   -v ~/sajjad:/output \
   --privileged -t --rm \
   singularityware/docker2singularity \
   nipype/nipype:latest
```
You'll run into the following error after running the code above:
```
docker: Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Post http://%2Fvar%2Frun%2Fdocker.sock/v1.30/containers/create: dial unix /var/run/docker.sock: connect: permission denied.
```

As a temporary solution, you can use sudo to run the failed command as root:
```bash
sudo usermod -a -G docker $USER
```
Then, log out of your account and log back into the virtual machine, and you should be able to run the command without any issues.

Now you have the image and can upload it to Sherlock!

# Running Jupyter on Sherlock
It would be great if we could have an interactive interface like Jupyter on Sherlock to easily check/visualize intermediate analysis results. However, it is tricky to run Jupyter and at the same time use Nipype functionality because they each have their own kernel, meaning a specific installation of Python. Our way of solving this is to install Jupyter inside the Nipype docker image (User2):

After generating an image (instructions available under "Nipype Setup" section), you can modify it and install Jupyter using bootstrap or --writable (suggested) in vagrant:
```bash
sudo singularity shell --writable nipype_nipype_latest-2017-05-21-af29a90a8874.img
```
This will take you into an interactive shell:
```bash
Singularity: Invoking an interactive shell within container...
root@vagrant:~# The next step is to install Jupyter!
pip install --upgrade pip
pip install jupyter
```
You can now `exit`, copy the image into your local machine, and then move it to Sherlock.

(User1:) Log into Sherlock, and run the image on a computing node (you're actually shelling into the image):
(Need more time than the default? Here is an example of how to request 4 hours on the normal node (default = 2 hours): `srun --time 4:00:00 --mem 8GB -p normal --pty bash`)
```bash
module load singularity
singularity
singularity run nipype_nipype_latest-2017-05-21-af29a90a8874.img
```
Now print out what node you are on (there are two: sh-5-35 and sh-5-36):
```bash
echo $SLURM_NODELIST
```
The output looks like this: `sh-5-36`

It's time to start your notebook!
```bash
jupyter-notebook --no-browser --port=$((30000+RANDOM%29999))
```
You will then see the following:
```
Serving notebooks from local directory: /share/PI/hyo
0 active kernels
The Jupyter Notebook is running at: http://localhost:31594/?token=1cfb566cf641f1bf4dc9eb3e00e4b374f49e1631f606b18f
```
Copy the port number after "..localhost:", in this case 31594, and then in a terminal on your local machine:
```bash
PORT=$((30000+RANDOM%29999))
ssh -t -L 8888:localhost:$PORT [SUNet ID]@sherlock.stanford.edu ssh -L $PORT:localhost:31594 sh-5-36
```
Finally, on your local machine, in your browser of choice enter the following:
`http://localhost:8888`

(User2:) If you find yourself running Jupyter on Sherlock often, you can save some time by writing a function in your bash profile that automates the steps above. On a Mac, your bash profile is located in your home folder (~/.bash_profile). Add the following line of code (plugging in your own SUNet ID) and save the file:
```bash
function sherlock_tunnel { ssh -t -L 8888:localhost:$1 [SUNet ID]@sherlock.stanford.edu ssh -L $1:localhost:$2 $3 ; }
```
Then refresh by re-opening Terminal or running the command source ~/.bash_profile
From then on, you can quickly SSH into the server by typing:
```bash
sherlock_tunnel [port on your computer] [port on sherlock] [node number]
```
(For example, using the values above, the exact command would be: sherlock_tunnel $PORT 31594 sh-5-36)

# fMRI Pipeline
## PyMVPA Analysis (BIDS Standard)
### Running PyMVPA on Sherlock
Well, before running PyMVPA on Sherlock, we need to ask Sherlock staff to install it together with all its dependencies. That would be tricky and time consuming, and is not what we do! Not just for PyMVPA, but also for any other software that we need on an HPC (High Performance Computer) like Sherlock. Instead, we use Singularity containers which can be used to package entire scientific workflows, software and libraries, and even data. This means that you don’t have to ask your cluster admin to install anything for you - you can put it in a Singularity container and run. The strategy we are going to use here is to import a PyMVPA Docker container into Singularity:

export the cache directory for docker layers, otherwise your $HOME fills up and you can't login :)
```bash
export SINGULARITY_CACHEDIR=$SCRATCH/.singularity
```
singularity is provided as a module on Sherlock:
```bash
module load system # this step is necessary on Sherlock 2, but not on the older Sherlock
module load singularity/2.4.5
```
let's go to scratch and pull, we will name the container "pymvpa"
```bash
cd $SCRATCH
singularity pull --name pymvpa docker://quay.io/biocontainers/pymvpa:2.6.0--py27_1
```
"shell" is an interactive shell, just like you use ssh
```bash
singularity shell $SCRATCH/.singularity/pymvpa
```
We're now inside the container and can run `python`

### Generating Masks
After preprocessing using fmriprep, our data is transformed into an MNI space with 3.5 x 3.75 x 3.75 resolution. In order to generate masks for MVPA analysis, since the atlases available (for example in FSL) have 1mm or 2mm resolutions, we need to reslice our atlas to the resolution of the files produced by fmriprep. Below is our way of doing this:

(You need to first create masks in FSL using one of the available atlases: http://andysbrainblog.blogspot.com/2012/11/creating-masks-in-fsl.html) (src_img below)

Open a terminal and start IPython:
```bash
ipython
```
In IPython:
```
from nilearn.image import resample_to_img
import nibabel as nib
```
Next, it is time to load your source (image to resample) and target (reference image taken for resampling) images:
```
src_img = nib.load('Temporal_Occipital_Fusiform_Cortex.nii')
trgt_img = nib.load('sub-1_task-objectviewing_run-01_bold_space-MNI152NLin2009cAsym_preproc.nii') # this can be any of our preprocessed BOLD files
output = resample_to_img(src_img, trgt_img, interpolation='nearest')
output.to_filename('Temporal_Occipital_Fusiform_Cortex.nii') # used the same name to replace it
```

# Singularity Images
## The Singularity Recipe
For more information, visit http://singularity.lbl.gov/docs-recipes

We name the following recipe (or definition file) "Singularity"
```
Bootstrap: docker
From: nipype/nipype:latest

%help
Help me. I’m in the container.

# Both of the below are copied before %post
# 1. For legacy < 2.3 if you need files during %post, you should copy files from your host to
# $SINGULARITY_ROOTFS to move them into the container:
%setup
     echo $PWD
     echo “Copying hellokitty.sh to $SINGULARITY_ROOTFS”
     cp hellokitty.sh $SINGULARITY_ROOTFS
     # The touch command is the easiest way to create new, empty files
     # Here we are just writing a file to the root of the image:
     touch ${SINGULARITY_ROOTFS}/tacos.txt
     # The avocados file isn’t relative to $SINGULARITY_ROOTFS, so we would expect it
     # not to be in the image, but in our present working directory:
     touch avocados.txt

# 2. For >= 2.3 you can add files to the container using the %files section:
# (If you are using a legacy version, files are copied after %post so you must do this via %setup)
# Each line is a pair of <source> and <destination>, where source is a path on your host system,
# and the destination is a path in the container
%files
     # Let’s add avocados.txt into the container, to join tacos.txt
     avocados.txt # This will be added to the root of the image
     avocados.txt /opt

# To store metadata with your container:
%labels
     Maintainer Sajjad
     Version v1.0

# These environment variables are sourced at runtime and not at build time
# or in the case of variables generated at build time, you can add environment variables to your
# container in the %post section
%environment
     SAJJAD=badguy
     NATALIA=goodguy
     ALEX=someguy
     export SAJJAD NATALIA ALEX

# This is where the meat of your setup will live, including making directories, and installing software
# and libraries -- you can use commands like git clone, wget, and curl
%post
     echo ‘export JAWA_SEZ=wutini’ >> $SINGULARITY_ENVIRONMENT
     # Example: installing yum, openMPI, and other dependencies for a Centos7 bootstrap:
     yum -y groupinstall “Development Tools”
     # Here we are at the base, /, of the container
     git clone https://github.com/open-mpi/ompi.git
     # Now at /ompi
     cd ompi
     ./autogen.pl
     ./configure --prefix=/usr/local
     make
     make install

     /usr/local/bin/mpicc examples/ring_c.c -o /usr/bin/mpi_ring

# This scriptlet does not get executed during bootstrapping; instead, when the container image is run
# (either via the singularity run command or via executing the container directly)
# You should manage argument processing from within your runscript
%runscript
     echo “Sajjaaaad!”
     echo “Arguments received: $*”
     # Then the arguments are passed to echo via a quoted array which ensures that all of them
     # are properly parsed by the executed command
     exec echo “$@“ # Using exec is like handing off the calling process to the one in the container
     # The final command (the echo) replaces the current entry in the process table (which originally
     # was the call to Singularity). This makes it so the runscript shell process ceases to exist, and
     # the only process running inside this container is the called echo command. This could easily
     # be another program like python, or an analysis script. Running it, it works as expected (*)

# This will give you a chance to validate the container during bootstrap process
# You can also execute this scriptlet through the container itself
# If you want to build without running tests, you can do so with the --notest argument (**)
%test
     /usr/local/bin/mpirun --allow-run-as-root /usr/bin/mpi_test
```
Some useful commands:
```bash
singularity exec [image_name].simg ls /
```
The easiest way to see labels in an image is to inspect the image:
```bash
singularity inspect [image_name].simg
```
You can easily see environment variables also with inspect:
```bash
singularity inspect -e [image_name].simg # custom environment shell code should follow
```
After adding environment variables to our container in the %post section,
`echo 'export JAWA_SEZ=wutini' >> $SINGULARITY_ENVIRONMENT`
When we rebuild, is it added to the environment?
```bash
singularity exec [image_name].simg env | grep JAWA
```
`JAWA_SEZ=wutini`

(*) `singularity run [image_name].simg`  
Sajjaaaad!
Arguments received:

singularity run [image_name].simg one two
Sajjaaaad!  
Arguments received: one two  
one two

(**) `sudo singularity build --notest [image_name].simg Singularity`  
This argument is useful in cases where you need hardware that is available during runtime, but is not available on the host that is building the image

Want to build two containers: nipype + jupyter & let's say nipype + fmriprep? Instead of building two separate containers, build one nipype container with jupyter & fmriprep apps:

### Apps
```
Bootstrap: docker
From: nipype/nipype:latest

%environment
     SAJJAD=badguy
     NATALIA=goodguy
     ALEX=someguy
     export SAJJAD NATALIA ALEX

%labels
     Maintainer Sajjad

# Here is our jupyter app:
%apprun jupyter
     exec echo "RUNNING JUPYTER"
%applabels jupyter
     BESTAPP=JUPYTER
     export BESTAPP
%appinstall jupyter
     touch jupyter.exec
%appenv jupyter
     SOFTWARE=jupyter
     export SOFTWARE
%apphelp jupyter
     This is the help for jupyter.
%appfiles jupyter
     avocados.txt

# Here is our fmriprep app:
%apphelp fmriprep
     This is the help for fmriprep.
%applabels fmriprep
     BESTAPP=FMRIPREP
     export BESTAPP
%appinstall fmriprep
     touch fmriprep.exec
%appenv fmriprep
     SOFTWARE=fmriprep
     export SOFTWARE
```
The new %appinstall section is the equivalent of %post but for an app

Some useful commands:
```bash
singularity apps [image_name].simg
```
```
fmriprep
jupyter
```
```bash
singularity help --app fmriprep [image_name].simg
```
```
This is the help for fmriprep.
```
```bash
singularity run --app jupyter [image_name].simg
```
```
RUNNING JUPYTER
```
```bash
singularity exec --app jupyter [image_name].simg env | grep SOFTWARE
```
```
SOFTWARE=jupyter
```
```bash
singularity exec --app fmriprep [image_name].simg env | grep SOFTWARE
```
```
SOFTWARE=fmriprep
```

## Building containers from Singularity recipe files
For more information, visit http://singularity.lbl.gov/docs-build-container
```bash
sudo singularity build [image_name].simg Singularity
```
If you have edited a section, you could re-build only that section:
```bash
sudo singularity build --section environment [image_name].simg Singularity
```
Use care if you value reproducibility!
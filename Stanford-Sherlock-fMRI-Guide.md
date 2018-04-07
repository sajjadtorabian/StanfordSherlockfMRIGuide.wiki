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
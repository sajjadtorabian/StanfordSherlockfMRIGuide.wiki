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
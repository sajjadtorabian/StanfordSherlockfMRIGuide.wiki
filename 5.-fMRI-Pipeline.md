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
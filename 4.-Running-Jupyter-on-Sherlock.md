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
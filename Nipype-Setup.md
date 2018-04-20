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
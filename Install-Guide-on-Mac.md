# Install Guide for Mac OS

**Install on Mac is tricky and not recommended** - it requires building Tracy from source. CREATE_ENV.sh attempts to take care of this for you but there is **no guarantee** it will succeed. Using the pipeline on linux is thoroughly recommended.

## Install Brew and Git (technically optional)

Homebrew is a package manager for MacOS, which will allow us to install Git (Git is as far as I know not installed on mac by default). I recommend using Git to keep up with development updates. It is not strictly necessary.

To install homebrew run the following commands in a terminal session:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Once this is complete, to install Git:
```
brew install git
```

## Install Conda

Run the following commands in a terminal session:
```
wget https://repo.anaconda.com/miniconda/Miniconda3-py39_4.11.0-Linux-x86_64.sh
bash Miniconda3-py39_4.11.0-Linux-x86_64.sh
```
The first command downloads a specific version of miniconda that I know works as of 2022. One day, it may point to a dead link and you'll have to find Miniconda yourself. But hopefully that won't be for a long time, and hopefully I'll keep this page sufficiently updated for it not to matter. The second command runs the install process, which may prompt you to confirm installation and read a license agreement.

Run one more command to do some quick configuration of our newly installed copy of Conda:  
`conda config --set auto_activate_base false`

## Install Pipeline

Run the following commands in a terminal session:

If you are using git to keep up with development, clone the repository using git - this will download the pipeline in a folder that is linked to this repository allowing you to update it as needed:  
`git clone https://github.com/kew-myco/its_glue.git`

Enter into the directory that git just created via the command (This is the top-level directory of the pipeline):  
`cd its_glue`  

Run these commands to modify permissions on the scripts, allowing us to execute them.
```
chmod +x ./scripts/CREATE_ENV.sh
chmod +x ./scripts/pipe_one.trace_its.sh
chmod +x ./scripts/pipe_two.cluster_classify.sh
```

Finally run the following command to set up the Conda environment for the pipeline and install packages:  
`./scripts/CREATE_ENV.sh`  

You will be prompted to confirm package installation by Conda.

All done! You're good to start using the pipeline on Mac


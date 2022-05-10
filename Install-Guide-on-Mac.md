**Install on Mac is tricky and not recommended** - it requires building Tracy from source. `CREATE_ENV.sh` attempts to take care of this for you but there is **no guarantee** it will succeed. Using the pipeline on linux is thoroughly recommended.

## Install Homebrew

Homebrew is a package manager for MacOS, which will allow us to install the requirements needed to set up the pipeline on Mac.

To install homebrew run the following commands in a terminal session:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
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

Run the following commands in an WSL Ubuntu terminal session:

```
wget https://github.com/kew-myco/its_glue/releases/download/v1.0.0/its_glue_v1.0.0_MAC.zip
unzip its_glue_v1.0.0_MAC.zip
```
This downloads and unzips the latest official release of the pipeline as of May 2022. If there is a future release, hopefully I remember to update this wiki - but it's as simple as updating the version number in both commands to match the newest release.

Enter into the unzipped directory via:  
`cd its_glue_v1.0.0_MAC`  

This is the top level directory of the pipeline.

Run these commands to modify permissions on the scripts, allowing us to execute them.
```
chmod +x ./scripts/CREATE_ENV.sh
chmod +x ./pipe_one.trace_its.sh
chmod +x ./pipe_two.cluster_classify.sh
```

Finally run the following command to set up the Conda environment for the pipeline and install packages:  
`./scripts/CREATE_ENV.sh`  

`CREATE_ENV.sh` will have Conda install all the necessary dependencies for you in a self contained Conda environment. It seems the easiest way to ensure everyone is able to run things without having to worry about installing the specific tools the pipeline relies on. This does mean that you have to run all the scripts from within the top-level pipeline directory.

You will be prompted to confirm package installation by Conda.

All done! You're good to start using the pipeline on Mac
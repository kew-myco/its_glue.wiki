# Install Guide for Windows 7 and Later

## Install Windows Subsystem for Linux, and Ubuntu

Open powershell as administrator (search it in the task bar, right click, run as administrator) 
run the following command:
`wsl --install -d Ubuntu`

After an initial install, the Ubuntu terminal will open and finish up installing. The Ubuntu terminal will then ask you for a username - the shorter the better, and a password. The password prompt will not give an indication you are typing in it, it will just stay blank, but it is working.

Once that's done, in the Ubuntu session run:
`sudo apt update && sudo apt upgrade`

Congrats, you now have a working WSL Ubuntu environment (and by extension, bash and git, which will come in handy later). It will have been added to your start menu searchbar, you can find it by searching 'Ubuntu'.

## Install Conda

Run the following commands in an WSL Ubuntu session:
```
wget https://repo.anaconda.com/miniconda/Miniconda3-py39_4.11.0-Linux-x86_64.sh
bash Miniconda3-py39_4.11.0-Linux-x86_64.sh
```
The first command downloads a specific version of miniconda that I know works as of 2022. One day, it may point to a dead link and you'll have to find Miniconda yourself. But hopefully that won't be for a long time, and hopefully I'll keep this page sufficiently updated for it not to matter.

Run one more command to do some quick configuration of our newly installed copy of Conda:
`conda config --set auto_activate_base false`

## Install Pipeline

Run the following command in an WSL Ubuntu session:
`git clone https://github.com/kew-myco/its_glue.git`

`cd its_glue`

```
chmod +x ./scripts/CREATE_ENV.sh
chmod +x ./scripts/pipe_one.trace_its.sh
chmod +x ./scripts/pipe_two.classify_cluster.sh
```

`./scripts/CREATE_ENV.sh` => installing the pipeline dependencies



explorer.exe . => to find the location of the ubuntu install

# Docker on Win 10 Home or Below

## About

[Docker for Win 10 Pro](https://docs.docker.com/docker-for-windows/install/) generally works fine out of the box.

With other versions, this is less the norm.

Docker uses Hyper-V and Win 10 home and previous versions of windows do not meet the requirements for the current Docker client. [Check your version doc](https://support.microsoft.com/en-us/help/13443/windows-which-operating-system).

The solution for this is to use [Docker Toolbox]((https://www.isumsoft.com/it/how-to-enable-or-disable-hyper-v-in-windows-10/)) (deprecated) and disabling Hyper V in Win 10 (which uses Oracle Virtual Box instead of Hyper-V).

The recommended solution is to upgrade Windows 10 Pro, however [using older versions is possible](https://www.youtube.com/watch?v=cLE7ewk8HWU).

Another option is to use Linux. [Create a bootable USB drive](https://tutorials.ubuntu.com/tutorial/tutorial-create-a-usb-stick-on-windows#0)

## Get Docker
* [Docker for Win 10 Pro](https://docs.docker.com/docker-for-windows/install/)

## Get Docker Toolbox

* Disable Hyper V in Win 10 if needed (home does not come with Hyper V)
* Install [Docker Toolbox Docs](https://docs.docker.com/toolbox/toolbox_install_windows/) - [Docker toolbox download](https://download.docker.com/win/stable/DockerToolbox.exe)
* Check Docker version in command with `docker version` to be sure docker toolbox is installed. 

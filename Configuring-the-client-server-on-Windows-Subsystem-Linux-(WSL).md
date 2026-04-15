##   Install WSL
1. To install WSL, Windows 10 version 2004 and higher (Build 19041 and higher) or Windows 11 are required.
2. Open a PowerShell window by executing the "Windows PowerShell" app.  If it is not already installed on your machine, you can install it by following the instructions at https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.2.
3. Once in a PowerShell window, run the following command to install WSL:
     
       wsl --install -d Ubuntu-20.04

       During installation, the system will prompt you for a username and password. 
       Please keep them in mind as you will need them later to configure your system as a super user.

4. The WSL is now in your system. When you type "WSL" into the search bar, it will appear in the Administration Window. When you execute the "WSL" app, it will open a "WSL" window.
5. _**`/home/$YOUR_USER_NAME_IN_WSL`**_ is your WSL home directory. In WSL, navigate to _**`/mnt/c/Users/$YOUR_WINDOWS_USER_NAME`**_ to access your Windows home directory.

## Set up Java

Using the default version that comes with the Ubuntu operating system is the simplest approach to install Java on Ubuntu 20.04.

To begin, use the following command to update the software repository:

`$ sudo apt update `

Following that, you should check to see if Java is installed or not. Execute the following command:

`$ java -version`

Java is not installed on your Ubuntu 20.04 system, according to the following output:

`Command 'java' not found, but can be installed with:`


`sudo apt install openjdk-11-jre-headless  # version 11.0.13+8-0ubuntu1~20.04, or`

`sudo apt install default-jre              # version 2:1.11-72`

`sudo apt install openjdk-13-jre-headless  # version 13.0.7+5-0ubuntu1~20.04`

`sudo apt install openjdk-16-jre-headless  # version 16.0.1+9-1~20.04`

`sudo apt install openjdk-17-jre-headless  # version 17.0.1+12-1~20.04`

`sudo apt install openjdk-8-jre-headless   # version 8u312-b07-0ubuntu1~20.04`

We may install openjdk-16-jre-headless from the list by running the following command: 

`$ sudo apt install openjdk-16-jre-headless`

Let's check the Java version when the installation is finished:
`java -version'

It should display the following output:

`openjdk version "16.0.1" 2021-04-20`

`OpenJDK Runtime Environment (build 16.0.1+9-Ubuntu-120.04)`

`OpenJDK 64-Bit Server VM (build 16.0.1+9-Ubuntu-120.04, mixed mode, sharing)`


The OCSSW server has been tested with OpenJDK Java versions 8, 10, and 16, and it should work with future releases as well. 

## Set up Python

Python 3.8.2 is preinstalled in Ubuntu 20.04 LTS, which meets the python requirement for operating ocssw server.


There isn't a 'default' python interpreter because it depends on which file /usr/bin/python points to. To change this to python, use the `ln` command to update the link; in our case, we want it to point to python 3.8.2.

sudo ln -sfn /usr/bin/python3 /usr/bin/python

You can also make it your alias in your.bashrc file; to do so, enter /.bashrc in your preferred editor and add the following line.

alias python="python3" 

## Install `git`

To install git, use the following command:

`$ sudo apt install git`



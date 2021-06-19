# For who is this guide?
This guide is especially useful for people who want to help testing firmware and or LUA scripts. It will allow to run a simple simulator with the LUA debug and all other radio functions on your W10 64-bit computer in a separate window, running Ubuntu.
# How does this work
Windows 10 can nowadays run another OS in a subsystem. However, this subsystem does not have access to the screen for instance. It will in principle only offer a terminal interface. By using an X window server, in this guide we use VcXsrv, a window can be created to which the subsystem can connect to output graphical content. This will be used to run the radio simulator in. We will install Ubuntu on the subsystem, so we are ready to use all the other build tools already supported.
# Installation procedure
## Lets first get a working ubuntu Geditor in an X-window on your Windows computer
So in a first step we are going to install the following things:
* A WSL2 (Windows Subsystem for Linux version2) container
* Ubuntu
* VcXserver
### WSL2 installation
You can use the [guide from Microsoft](https://docs.microsoft.com/en-us/windows/wsl/install-win10). It is really straightforward. The steps for the manual install are below:
* In the small loupe in the windows taskbar or press Window(KEY)+R and type "powershell". It will list all possible way of running powershell. Run it as an administrator.
* in the powershell window, type `dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart` and press enter
* In the powershell window, type `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart` and press enter
* Restart your computer
* Download and execute [WSL2 Linux kernel update package for x64 machines](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi) as administrator (right click on the download)
* Open the powershell again and type `wsl --set-default-version 2` and press enter
### Ubuntu installation
You have now prepared windows to run a linux subsystem. This means we can use the Microsoft store to install Ubuntu
* In the small loupe in the windows taskbar type "store", open it and search for Ubuntu 20.04 LTS and install it, or use [this link](https://www.microsoft.com/store/apps/9n6svws3rx71)

* During installation you will be asked for a SuperUser Username and Password. Choose something yourself you can remember ;)
* It is good practice to directly load any updates, so type `sudo apt-get update` and press enter. 
This command tells to do an update while being logged in as SuperUser (SUDO stands for SuperUser Do). It will ask for your SU password.
* Now we will immediately install the terminator we need to connect to the X-window later: `sudo apt-get install terminator` and press enter.
Accept all confirmation requests and enter your password when needed.
* As preparation for later we will install a graphical editor you may like: `sudo apt install gedit` and press enter
You can try to run it, but since we have no graphical output yet, that wont work. We will use it later.
* You have to enable the support for the i386 libraries to be able to compile, so you need to execute the following commands in UBUNTU:
*` sudo dpkg --add-architecture i386`

If you are not familiar with Ubuntu or other linux systems, things might be scary. Don't worry, we are not going to do much with it. just type "exit" and press enter to close down Ubuntu properly and close the terminal window. Use the shortcut if windows created it to start it again, or search for "Ubuntu" using the loupe again.
### VcXserver installation
This will enable us to run an application with a graphical output, such as the simulator, or companion, on our fresh Ubuntu install.
* First you need to download it [from here](https://sourceforge.net/projects/vcxsrv/) and install it as administrator.
* Then we will create a shortcut on the desktop so we can start it like we want it. Rightclick anywhere on the screen, select new, shortcut and add the following text as destination: `"C:\Program Files\VcXsrv\vcxsrv.exe" :0 -ac -terminate -lesspointer -multiwindow -clipboard -wgl -dpi auto`
* Finally, we need a VBS script that we can start from a second shortcut to launch Ubuntu in the X-window.
* Go to the public documents folder `C:\Users\Public\Documents` or any other place you can remember. 
Create a new text document (rightclick anywhere on the desktop, select new, textfile) and name it "startTerminator.txt". Open it and enter the following text: `args = "-c" & " -l " & """DISPLAY=$(cat /etc/resolv.conf | grep nameserver | awk '{print $2}'):0 terminator"""
WScript.CreateObject("Shell.Application").ShellExecute "bash", args, "", "open", 0`
* Rename it to "startTerminator.vbs".
* Go to the desktop and create a shortcut (rightclick on the screen, select new, shortcut) and enter the following text: `C:\Windows\System32\wscript.exe C:\Users\Public\Documents\startTerminator.vbs`
This finishes the install.
### How to start using it
* Now to test all this, I suggest to disable the firewall for a moment. Use the windows search loupe or press Window(KEY)+R and type 'firewall', open it, and disable it for all three levels. If you want, you can shut down your wifi first for security reasons.
* now, first open the Xserver by clicking on the shortcut we made for it
* then open the Ubuntu session and link it to the Xserver by clicking on the second shortcut.
* Make sure you start both as ADMINISTRATOR
* You should now, after a short delay, get an Ubuntu terminal window, but now running within the Xserver window.
* we can now start using our graphical text editor we installed earlier. type `gedit `and enter.
* after all this is working, you can start the firewall again, and start tweaking it to allow the WSL to communicate properly with the firewall active.
* At least you should allow VcXserver windows Xserver as app to have acces to both private and public networks.
## Running the SIMU
We have created a SIMU application for the Taranis X9D+ by compiling it for you. If you want to test it, just type the following command to fetch it `wget -q https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/files/simu/simu_x9dplus_ubuntu`.
then `chmod a+x simu_x9dplus_ubuntu` and run it with `./simu_x9dplus_ubuntu`.
And your X9D+ simple simulator is running in an Ubuntu window on your windows computer. (the key shortcuts can be found in the windows companion help screen: PG-UP->MENU; PG-DN->PAGE; DEL/ESC/BKSP->EXIT; +->+; -->-; ENTER->ENT).
## Compiling
In order to make the instructions that are on another WIKI page for setting up UBUNTU to compile, there is only one thing you need to do first.
* You have to enable the support for the i386 libraries by executing the following commands in UBUNTU:
* `sudo dpkg --add-architecture i386`
* `sudo apt-get update`

Now you can just follow the standard UBUNTU guide, and off you go!
## Some tips for Windows adepts
* You can start an explorer from ubuntu, that will allow you to access the UBUNTU files SAFELY from windows. Simple type `explorer.exe` in UBUNTU
In the explorer you open from UBUNTU in windows:
* The UBUNTU files are under `\\wsl$\Ubuntu-20.04\`

Make sure you know where you are in UBUNTU:
* the UBUNTU terminal starts in your personal directory in UBUNTU, just one level below `/HOME`. So type `cd/HOME`, and then `dir`, and you can see where your personal files are for your UBUNTU user.
* The X-windows terminal starts in `/mnt/c/Windows/System32`. To switch quickly to your home directory type `cd /HOME`

## Conclusion
You can thus set up companion on UBUNTU to use your windows directories for the SDcard and the OTX files, working seamless together with windows from an UBUNTU X-window. The same goes for the simulator.

In essence, from a functional perspective, Companion24 and the full Simulator24 will be exact the same as if they where compiled and run under windows directly.
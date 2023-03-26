# Step 1: Enable WSL 2
WSL
Windows Subsystem for Linux is a Linux Virtual Computer that you run on your PC. It gives you all the same tools and command line utilities that your mac and Linux using classmates use.

To install WSL you must have a specific version of Windows 10.

For x64 systems: Version 1903 or higher, with Build 18362 or higher.

If you do not have this version or cannot update to this version, please contact an instructor.

Installing WSL 2
Future versions of Windows will include an automatic installer for WSL, but for now you will have to use the manual install instructions:

[Windows Subsystem for Linux Installation Guide for Windows 10](https://docs.microsoft.com/en-us/windows/wsl/install-win10#manual-installation-steps)

Follow this guide to install WSL 2 and Ubuntu Linux.

Tips for using WSL
You will launch the Ubuntu terminal when the instructions in our curriculum tell you to open a Terminal.

You should always store your code files in your Ubuntu home directory and not in your Windows users home directory on your C: drive. Many of the tools we use will perform better and be more stable if the files exist on the Ubuntu filesystem.

If you do need to access the files in your Ubuntu home directory from Windows Explorer you can type Windows + R to bring up the run command dialog and type \\wsl$\home\<your-user> replacing your-user with your Ubuntu user name (you can find this out by typing whoami at your Ubuntu terminal prompt.)

If you want to access your Windows hard drive from Ubuntu you can use the path /mnt/c inside of the Ubuntu virtual machine.

If you ever need to restart the Ubuntu virtual machine, you need to open a Powershell window and run the following command:

wsl --shutdown
Next time you open the Ubuntu terminal it will start the virtual machine back up.
# Step 2: Ubuntu
WSL supports a variety of Linux distributions including the [latest Ubuntu release](https://www.microsoft.com/en-us/p/ubuntu/9pdxgncfsczv?rtc=1&activetab=pivot:overviewtab), Ubuntu 20.04 LTS and Ubuntu 18.04 LTS. You can find them by opening the Microsoft Store app and searching for Ubuntu.


Choose the distribution you prefer and then select Get.

Which version should I choose?
There are three types of Ubuntu releases published to the Microsoft Store:

Ubuntu with a version number e.g. Ubuntu 20.04.x. This will always be 20.04 and upgrades won’t be proposed.
Ubuntu without a version number. This is the latest LTS version of Ubuntu after the first point release. At the time of writing, it is Ubuntu 22.04. It will remain Ubuntu 22.04 until the first point release of the next LTS release of Ubuntu, for example 24.04.1 in 2024.
Ubuntu Preview is a daily build of the latest development version of Ubuntu. You should install it if you want to live on the edge but not for production workload as it doesn’t receive the same amount of QA as stable releases and may break at any time.

Ubuntu will then install on your machine.

Once installed, you can either launch the application directly from the store or search for Ubuntu in your Windows search bar.


Install Ubuntu from the command line
It is possible to install the same Ubuntu applications available on the Windows Store directly from the command line.

In a Powershell terminal you can run:

wsl --list --online to see all available distros.

image
You can install a distro using the NAME by running:

wsl --install -d Ubuntu-20.04


Use wsl -l -v to see all your currently installed distros and which version of WSL they are using


# Step 3:Configure
Congratulations, you now have an Ubuntu terminal running on your Windows machine!

Once it has finished its initial setup, you will need to create a username and password (this does not need to match your Windows user credentials).


Finally, it’s always good practice to install the latest updates with the following commands, entering your password when prompted.

sudo apt update

Then

sudo apt full-upgrade

Press Y when prompted.

(Optional) Enable systemd
In September 2022, Microsoft [announced support for systemd in WSL](https://ubuntu.com/blog/ubuntu-wsl-enable-systemd). This long-awaited upgrade to WSL unlocks a huge number of quality of life features for managing processes and services. This includes snapd support, which enables users to take advantage of all of the tools and apps available on [snapcraft.io](https://snapcraft.io/store).

To enable systemd you will need make a small modification to /etc/wsl.conf in your Ubuntu distribution.

Run `sudo nano /etc/wsl.conf’ to open the file and insert the following lines:

[boot]
systemd=true
Then restart your distro by running wsl --shutdown in powershell and relaunching.


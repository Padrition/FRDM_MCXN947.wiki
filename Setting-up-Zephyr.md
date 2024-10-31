### Index
* [Home](https://github.com/Padrition/FRDM_MCXN947/wiki)
* [*Set up and installation guide*](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr)
  - [System update](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr#system-update)
  - [Install dependencies](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr#install-dependencies)
  - [Install the Zephyr Software Development Kit](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr#install-the-zephyr-software-development-kit)
  - [Get Zephyr and install Python dependencies](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr#get-zephyr-and-install-python-dependencies)
  - [Install the Zephyr SDK(if you haven't yet)](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr#install-the-zephyr-sdkif-you-havent-yet)
  - [Installing NXP LinkServer](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr#installing-nxp-linkserver)
  - [(Optional) Configure serial port](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr#optional-configure-serial-port)

# Zephyr
First we want to get our Zephyr development environment ready. We will need to install dependencies, Zephyr SDK, Zephyr Dev Kit, LinkServer and optionally a serial terminal.

## System update
First make sure to update your system 
## Install dependencies
Then you will need to install development dependencies
### Linux
##### Arch Linux
```
sudo pacman -S git cmake ninja gperf ccache dfu-util dtc wget \
    python-pip python-setuptools python-wheel tk xz file make
```

##### Fedora
```
sudo dnf group install "Development Tools" "C Development Tools and Libraries"
sudo dnf install cmake ninja-build gperf dfu-util dtc wget which \
  python3-pip python3-tkinter xz file python3-devel SDL2-devel
```

##### Ubuntu
```
sudo apt-get install --no-install-recommends git cmake ninja-build gperf \
  ccache dfu-util device-tree-compiler wget \
  python3-dev python3-pip python3-setuptools python3-tk python3-wheel xz-utils file \
  make gcc gcc-multilib g++-multilib libsdl2-dev libmagic1
```

>[!NOTE]
>for other distributions, please consult your wiki page and correct package names if needed.

>[!NOTE]
>if you do not have some of the dependencies in your package repository consider using third party package repository.

### macOS

Install [Homebrew](https://brew.sh/):
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After the Homebrew installation script completes, follow the on-screen instructions to add the Homebrew installation to the path.

* On macOS running on Apple Silicon, this is achieved with:
```
(echo; echo 'eval "$(/opt/homebrew/bin/brew shellenv)"') >> ~/.zprofile
source ~/.zprofile
```

* On macOS running on Intel, use the command for Apple Silicon, but replace /opt/homebrew/ with /usr/local/.

Use `brew` to install the required dependencies:
```
brew install cmake ninja gperf python3 python-tk ccache qemu dtc libmagic wget openocd
```

Add the Homebrew Python folder to the path, in order to be able to execute python and pip as well python3 and pip3.
```
(echo; echo 'export PATH="'$(brew --prefix)'/opt/python/libexec/bin:$PATH"') >> ~/.zprofile
source ~/.zprofile
```

### Windows
These instructions must be run in a cmd.exe command prompt terminal window. In modern version of Windows (10 and later) it is recommended to install the Windows Terminal application from the Microsoft Store. The required commands differ on PowerShell.

These instructions rely on [Chocolatey](https://chocolatey.org/). If Chocolatey isn’t an option, you can install dependencies from their respective websites and ensure the command line tools are on your `PATH` [environment variable](https://docs.zephyrproject.org/latest/develop/env_vars.html#env-vars).

Install [Chocolatey](https://chocolatey.org/install)

Open a `cmd.exe` terminal window as *Administrator*. To do so, press the Windows key, type `cmd.exe`, right-click the Command Prompt search result, and choose Run as *Administrator*.

Disable global confirmation to avoid having to confirm the installation of individual programs:
```
choco feature enable -n allowGlobalConfirmation
```
Use choco to install the required dependencies:
```
choco install cmake --installargs 'ADD_CMAKE_TO_PATH=System'
choco install ninja gperf python311 git dtc-msys2 wget 7zip
```

## Install the Zephyr Software Development Kit
There are two ways how to get Zephyrs SDK: install it with `west` cli util or to download and install it manually. I prefer and will use myself the manual installation, but you can skip it and use `west` later instead.

### Linux
cd into preferred directory, then:
```
wget https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.17.0/zephyr-sdk-0.17.0_linux-x86_64.tar.xz
wget -O - https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.17.0/sha256.sum | shasum --check --ignore-missing
```
If you have architecture different from `x86_64` you will need to specify your architecture instead.
You can change 0.17.0 to another version in the instructions if needed; the [Zephyr SDK Releases](https://github.com/zephyrproject-rtos/sdk-ng/tags) page contains all available SDK releases.

Extract the Zephyr SDK bundle archive:
```
tar xvf zephyr-sdk-0.17.0_linux-x86_64.tar.xz
```

Run the Zephyr SDK setup script:
```
cd zephyr-sdk-0.17.0
./setup.sh
```

Install [udev](https://en.wikipedia.org/wiki/Udev) rules, which allow you to flash most Zephyr boards as a regular user:
```
sudo cp ~/zephyr-sdk-0.17.0/sysroots/x86_64-pokysdk-linux/usr/share/openocd/contrib/60-openocd.rules /etc/udev/rules.d
sudo udevadm control --reload
```

### macOS
Download and verify the [Zephyr SDK bundle](https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.17.0):

```
cd ~
curl -L -O https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.17.0/zephyr-sdk-0.17.0_macos-x86_64.tar.xz
curl -L https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.17.0/sha256.sum | shasum --check --ignore-missing
```
If your host architecture is 64-bit ARM (Apple Silicon), replace `x86_64` with `aarch64` in order to download the 64-bit ARM macOS SDK.



Extract the Zephyr SDK bundle archive:
```
tar xvf zephyr-sdk-0.17.0_macos-x86_64.tar.xz
```

Run the Zephyr SDK bundle setup script:
```
cd zephyr-sdk-0.17.0
./setup.sh
```

### Windows
Open a `cmd.exe` terminal window as a **regular user**

Download the [Zephyr SDK bundle](https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.17.0):
```
cd %HOMEPATH%
wget https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.17.0/zephyr-sdk-0.17.0_windows-x86_64.7z
```

Extract the Zephyr SDK bundle archive:
```
7z x zephyr-sdk-0.17.0_windows-x86_64.7z
```

Run the Zephyr SDK bundle setup script:
```
cd zephyr-sdk-0.17.0
setup.cmd
```

## Get Zephyr and install Python dependencies
You will need to install Zephyr's additional python dependencies and get Zephyrs source code

First install Python `venv`:

### Linux
##### Arch Linux
Python 3.3+ [comes preinstalled](https://wiki.archlinux.org/title/Python/Virtual_environment#Installation) with `venv` module.

##### Fedora
```
sudo dnf install python-virtualenv
```

##### Ubuntu
```
sudo apt install python3-venv
```

### macOS & Windows
`venv` should have been installed along with Python.

Create a new virtual environment:
### Linux & macOs

```
python3 -m venv ~/zephyrproject/.venv
```
### Windows:
Open a `cmd.exe` terminal window as a *regular user*

```
cd %HOMEPATH%
python -m venv zephyrproject\.venv
```

Activate the virtual environment:

### Linux & macOS
```
source ~/zephyrproject/.venv/bin/activate
```

### Windows
```
zephyrproject\.venv\Scripts\activate.bat
```

Install `west`:

```
pip install west
```
Get Zephyr source code:
cd into your `zephyrproject` directory and run:
```
west init
west update
```
This will download the latest Zephyr version.

Export a Zephyr CMake package. This allows CMake to automatically load boilerplate code required for building Zephyr applications.
```
west zephyr-export
```
Zephyr’s scripts/requirements.txt file declares additional Python dependencies. Install them with pip.
```
pip install -r ~/zephyrproject/zephyr/scripts/requirements.txt
```

## Install the Zephyr SDK(if you haven't yet)

```
west sdk install
```

## Installing NXP LinkServer
You might want to skip this step if you do not work with NXPs boards, but 
since I use NXPs FRDM-MCXN947 board I need LinkServer utility to flash
Zephyr on the board.

Here I provide only steps to install LinkServer on **Arch Linux**. \
For other distributions I recommend to check if package repositories, or consult wiki and forums. \
Other operating systems might want to use the official installer.

#### Get the binary

First go to [LinkServer Download](https://www.nxp.com/design/design-center/software/development-software/mcuxpresso-software-and-tools-/linkserver-for-microcontrollers:LINKERSERVER)
page and download Linux binary option, which is a `.deb.bin` file

#### Create PKGBUILD file 

In the directory with the downloaded binary(I simply moved it to Desktop)
create a `PKGBUILD` file and paste in the following [AUR script](https://aur.archlinux.org/cgit/aur.git/tree/PKGBUILD?h=linkserver)
 maintained and provided by [KafCoppelia](https://github.com/KafCoppelia).

Save the `PKGBUILD` file.

#### Build the LinkServer

 Use `makepkg` to build the LinkServer:
 ```
 makepkg -si
 ```

 After that the building process will start and LinkServer will be installed to `/opt/linkserver`
 directory.

#### Add LinkServer to `PATH` variable

 I added:
 ```
 export PATH=$PATH:/opt/linkserver
 ```
 To the `.bash_profile` file in my Home directory and run:
 ```
 source .bash_profile
 ```

>[!NOTE]
>VS Code will pickup changes only after system reboot.

 Now you should have working LinkServer

## (Optional) Configure serial port

You can skip this part if you do not plan to use FRDM-MCXN947 from within.

There are plenty of programs and utilities that can help you with seeing inside your device.
I will list some options here, but personally I have only experience with [minicom](https://salsa.debian.org/minicom-team/minicom).
### Linux & Mac
There are plenty of programs and utilities that would work on both systems. [Screen](https://www.gnu.org/software/screen/) and [minicom](https://salsa.debian.org/minicom-team/minicom) are one of those programs. 

On Linux use your package manager to install what you would like to use, on macOS you can use [Homebrew](https://brew.sh/) for installation.

### Windows
There is a program called [PuTTY](https://www.putty.org/) that has many uses and serial port is one of them.

Of course there are many more programs and utilities you are free to choose from.



To connect to your *FRDM-MCXN947* device you first need to connect it to your PC with USB. On your *FRDM-MCXN947* connect USB-C to MCU-Link USB(J17) port and on you PC connect to USB port.

Configure your serial port terminal with the following values:
```
Baud rate: 115200
Data size: 8
Parity: None
Stop bit: 1
```
###### Taken from [here](https://www.nxp.com/document/guide/getting-started-with-frdm-mcxn947:GS-FRDM-MCXNXX?section=build-and-run)

Also in `minicom` (and probably in other utilities) you will need to specify the correct device. For me it was `/dev/ttyACM0`.

After configuring you can connect to your *FRDM-MCXN947* device, but will probably not see much. In the next section we will build and flash our `Hello,World!` and `Blinky` programs with help of Zephyr.
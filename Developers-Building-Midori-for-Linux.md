# Build Midori on Linux

Machine Specifications:

* Memory: 4GB RAM minimum, 8GB+ recommended.
* Disk Space: At least 40GB of free disk space.
* Operating System: Ubuntu 20.04 LTS or later. You shold update to the latest version of Ubuntu.

Install the following software:

* [git](https://git-scm.com/download/linux)
* [curl](https://curl.se/)
* [python3](https://www.python.org/downloads/)
* [pip](https://pip.pypa.io/en/stable/installation/)

Ubuntu:
> sudo apt install curl python3 pip

Fedora:
> sudo dnf install python3 python3-pip

## Build Midori

1. Open Terminal.
>  cd ~
2. Clone the Midori repository.
If you want to contribute to Midori, Please read [Getting Started](https://github.com/goastian/midori-desktop/wiki/Guide-for-developers-getting-started-with-Midori-Browser). This page is helpful for you.
> https://github.com/goastian/midori-desktop.git
3. Run the following command to install the dependencies. First of building Midori, you need select some choices. Please select the following choices. [1] Build Midori for Desktop.

[n] Do not setup Mercurial

[y] Install Rust

[n] Do not send telemetry data

[n] Do not send patch to Mozilla

> cd midori-desktop
> ./mach bootstrap

4. Run the following command to build Midori.

> ./mach build

5. Run the following command to run Midori.

> ./mach run

Congratulations! You have successfully built Midori on Linux!

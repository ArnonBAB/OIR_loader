# OIR_loader
This package contains a functoin to load .oir files and convert them to numpy arrays. 
Examples are included in the example folder.
Numpy 1 is used, so probably best to install this in a separate virtual environment. 

Two installation methods are possible. (Pip worked for multiple people, but takes more steps, conda was only tested once, but is easier).

Installation with pip:

* Download the oracle 21 python development kit (download from: https://www.oracle.com/nl/java/technologies/downloads/#jdk21-windows) (Note: Eclipse Temurin 25 does not work as the development kit!!!)
* Download visual studio and install "MSVC v143 - VS 2022 C++ x64/x86 build tools" and "Windows 10 SDK" (Or "Windows 11 SDK" and "Desktop development with C++") (Go to https://visualstudio.microsoft.com/visual-cpp-build-tools/ , and during installation, go to the tab 'individual components' and pick the specified components and go to the workload tab and check "Desktop development with C++")
* Python 3.13 does not work, 3.11 does work!!!\
* After the java tools have been installed, install this package using: pip install git+https://github.com/ArnonBAB/OIR_loader

\
Installation with conda:

With conda wheels are already prebuild, with pip you have to build the wheels yourself, which makes installation more complex):\
* use conda to install oir_loader\
* additionally install openjdk version 21 (conda install openjdk==21.*)\



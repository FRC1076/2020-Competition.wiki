Getting Started

Installing all the dependencies needed for development



Python:
Make sure you have 64 bit python!

Install the following library on windows:
vc_redist x64: https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads

Pip
===
Get the python modules required for this project:
    * mac and linux: pip install -r requirements.txt
    * windows:       py -3 -m pip install -r requirements.txt

    On the Mac, if pygame is crashing, you may want to also upgrade to pygame==1.9.5dev0
        e.g.  pip install pygame==1.9.5dev0

PIP Website:
https://pip.pypa.io/en/stable/reference/

Other commands Install, install with upgrade:
pip install wpilib
pip install -U wpilib

Output current set of modules, list the out of date modules:
pip list
pip list -o

Output current set of modules requirements, redirect into file requirements.txt:
pip freeze > requirements.txt

Other Dependencies
==
The requirements.txt file in the repository is a list that can be used to download the correct versions of all the required modules. To use it, navigate to the directory you have it downloaded in, then run:
    pip install -r requirements.txt

Documentation
==
We use robotpy for most of the code relating to the robot. Documentation can be found at [https://robotpy.readthedocs.io](https://robotpy.readthedocs.io)
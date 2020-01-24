Getting Started

Installing all the dependency needed for development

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
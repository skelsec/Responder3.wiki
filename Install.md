Responder3 work with Python 3.7 and above. As Python3.7 is the minimum version, this example will show you the options for installing this version then installing the application itself.

## Install Python3.7
### Windows
Install it via the installer distributed by official Python homepage.  
IMPORTANT: In case you have multiple python versions installed simultaneously be sure that you use the correct version for installing/executing Responder3!  
### Ubuntu
In case your OS version doesn't come with py37 installed, the preferred method is to build it yourself from source.  
Be sure to use ```make altinstall``` not to srew up the already existing python framework on your OS!
### Kali
TODO

### MAC
Hell if I know.

## Install Responder3 as a normal package
You have two options here.
1. Install it via pip  
  ```pip install responder3```
2. Install it via git  
```
git clone https://github.com/skelsec/Responder3.git
cd Responder3
python3 setup.py install
  ```
## Install Responder3 with Python3.7 virtualenv
You can run the repo without compromising your system installation of python
```
python3.7 -m venv .
git clone https://github.com/skelsec/Responder3.git src
source bin/activate
pip install -r src/requirements.txt
deactivate
sudo -s
source bin/activate
cd src
./Responder.py <your arguments here>
```
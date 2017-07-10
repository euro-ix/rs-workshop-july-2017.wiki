This page has the progress report of the Realistic benchmarks for GoBGP and BIRD team.

## Setting up ARouteServer

Assume you have vagrant set up on your machine.

Build a new virtual machine with ubuntu
```
vagrant init "bento/ubuntu-16.04
vagrant up
```

Log into the VM:
`vagrant ssh`

Then follow the instructions from [ARouteServer documentation](https://arouteserver.readthedocs.io/en/latest/). These are:

```sudo apt-get install python-virtualenv
# setup a virtualenv in the current users home directory, change path if desired
mkdir -p ~/.virtualenvs/arouteserver
virtualenv ~/.virtualenvs/arouteserver
source ~/.virtualenvs/arouteserver/bin/activate

# clone repository
git clone https://github.com/pierky/arouteserver.git
cd arouteserver/

# install requirements through pip
pip install -r requirements.txt

# before running any ARouteServer command you need to tell the python interpreter where to find the sources
export PYTHONPATH="`pwd`"

# run your commands

# finish working on arouteserver
deactivate
```

If you want you may install virtualenvwrapper to ease the setup of your development environment. You may add ``export PYTHONPATH="`pwd`"``to the post-activate hook of virtualenvwrapper.

If you start working again on the project do:

``` source ~/.virtualenvs/arouteserver/bin/activate
cd  ./arouteserver
export PYTHONPATH="`pwd`"
```
# Installing Instrucctions

In order to install this (so far) you must have internet and it is based in linux commands, if you have windows you can use WSL and it works fine.

## Install programs

First we will install necessary programs.

```bash
sudo apt install git python3 python3-pip python3-venv
```

## Creating Virtual Environment

I strongly suggest to have a virtual environment to work with this, it is not necessary but usefull in this stage of developpment.
```bash
python3 -m venv ./venv
```

Now we have to open our virtual environment
```bash
source venv/bin/activate
```

## Installing dependencies

For installing dependencies we have to install them using pip

```bash
pip3 -r install crysuml/requirements.txt
```

And thats it you can start to plan your next proyect 👌
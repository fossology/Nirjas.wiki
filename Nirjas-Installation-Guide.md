To extract comments or source code from the files, you need to install [Nirjas](https://github.com/fossology/Nirjas) library on your system.
You can install & use Nirjas on any machine(Mac, Linux or Windows) with [Python3](https://www.python.org/downloads/) pre-installed.

Before you go any further, make sure you have Python and that the expected version(v3+) is available from your command line. You can check this by running:

```sh
python --version
```
You should get some output like Python 3.6.3. If you do not have Python, please follow these steps:

- Installing Python on Linux machines:

```sh
$ sudo apt-get install python3 python3-pip
```

- For macOS and Windows, packages are available at [python.org](https://www.python.org/downloads/)

> To set up a Python Virtual environment, please check out [Setting up a Python Virtual Environment](https://github.com/hastagAB/atarashi/wiki/Contribute-to-Atarashi#1-setting-up-a-python-virtual-environment)

## 1. Install Nirjas using pip

You’ll need to make sure you have pip available. You can check this by running:
```sh
pip --version
```

If you installed Python from source, with an installer from python.org, you should already have pip. If you’re on Linux and installed using your OS package manager, you may have to install pip separately.

> Haven’t installed pip? Visit: [https://pip.pypa.io/en/stable/installing/ ](https://pip.pypa.io/en/stable/installing/ )

Install the latest official release via pip. This is the best approach for most users. It will provide a stable version and are available for most platforms.

* Update pip to the latest stable version

```sh
pip3 install --upgrade pip
```

* Install Nirjas

```sh
pip3 install -i https://test.pypi.org/simple/ Nirjas==0.0.4
```
- Upgrading Nirjas

Upgrade already installed Nirjas library to the latest version from [PyPI](https://pypi.org/).

```sh
pip install --upgrade Nirjas
```

## 2. Install Nirjas using source 

If you are interested in contributing to [Nirjas](https://github.com/fossology/Nirjas) development, running the latest source code, or just like to build everything yourself, it is not difficult to install & build [Nirjas](https://github.com/fossology/Nirjas) from the source. 

* Fork the [repo](https://github.com/fossology/Nirjas)

* Clone on your local system

```sh
git clone https://github.com/fossology/Nirjas.git 
```

* Change directory

```sh
cd Nirjas/
```

* Install the package

```sh
pip install .
```

> This will install Nirjas on your system. 


* Check if Nirjas is installed correctly or get help, Run:

    `nirjas -h` or `nirjas --help`
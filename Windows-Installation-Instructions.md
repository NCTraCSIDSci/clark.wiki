Getting up and running with CLARK development on Windows.

## Python Setup
We will assume you have do not have a python3 install on your system. If you already do skip to the next step.

Download the python3 windows installer from [Python.org](https://www.python.org/downloads/windows/) and follow the install instruction. At the time this was written the version was 3.7.4. Although CLARK is compatible with version 3.7+. 

During the install process, make sure to select "Add python3.7 to system path" at the bottom of the first page. This will place the `python` command on the system path. It is also a good idea to change the default path location to a directory outside of Program Files. Something like `C:\Python3` should work. At the end of the Python installer you should also select to "Disable the path length limit". 

You can also used Anaconda to manage your python install as well as virtual environments, but this will not covered in these instructions.

To test you have successfully complete the 

```
python --version
```
3.7.4

## Python Virtual Environment
To create the virtual environment we will use `virtualenv`. This is not included in the default python3 download so we must use `pip` to install it. At the command line: 

```
pip install virtualenv
```

Now we will select a location to store your virtual environment. You will assume this is C:\MyVirtualEnvs. Make sure this folder exists then at the command line

```
python -m virtualenv C:\MyVirtualEnvs\clark
```

## Activate the Virtual Environment
To activate the virtual environment we will use the script generate by virtual environment. At the command line:

```
C:\MyVirtualEnvs\clark\Scripts\activate
```

## NodeJS and NPM
Download the latest installer of the Long Term Stable release from [NodeJS](https://nodejs.org/en/). At the time this was written this was version 10.16.3.

To test that things are correctly installed open the command line and test
```
node --version
```

Should return your current version 10.16.3

## Development Environment
[Visual Studio Code](https://code.visualstudio.com) is a cross-platform development environment that is well suited for CLARK development. It might be beneficial to open a `cmd` terminal within VS Code.  

## Clone the repository
We will assume that `git` is already installed on your system. If not follow the default install process from [git-scm](https://www.git-scm.com/download).

Select a location to place the code. We will assume this is `C:\PathToClarkRepository`

```
git clone https://github.com/NCTraCSIDSci/clark.git C:\PathToClarkRepository
```

### Install NodeJS Dependencies
From a command line in the directory where you installed the code ```C:\PathToClarkRepository```

```
npm install
```

### Install Python Dependencies
From a command line with the activated python environment and in the directory with the code:

```
cd server
pip install -r requirements.txt
```

This can take a little bit.

### Get up and running
From a command line with the activated python environment and in the directory with the code:

```
npm start
```
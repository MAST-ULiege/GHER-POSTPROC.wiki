The easiest way to set up Python and it's dependencies is to use virtual environments and manage these with pyenv.
Pyenv (and the pyenv-virtualenv plugin) can be installed from github, there's even a tool to enter all the bash commands for you. Download the commands (using curl) and pipe them to bash:
> curl https://pyenv.run | bash

Restart your shell to take the new environment variables into account (e.g. log out and log in again).
In the future, you could update pyenv with:
> pyenv update

Now pyenv will manage your Python virtual environments. Install a Python version (e.g 3.5.0) with this command:
> pyenv install 3.7.5

On Zenobe, the system python version is 2.6.6, which does not allow to use GHER-POSTPROC. I had trouble installing python 3.5.0 due to missing system libraries when compiling Python. However I could install 2.7.15 and this allows to use GHER-POSTPROC. On my own machines (Debian buster and CentOS 7), I could install any Python version without errors.

You can check which python versions are currently available with:
> pyenv versions

The one with a * is the one currently in use. If you just want to know which one is currently used, type:
> pyenv version

In any directory, you can choose to use a specific python version every time you're in that directory by typing (once):
> pyenv local 3.5.0

This saves a file called .python-version in that directory. You can verify everything is set as expected:
> python --version

> pip --version  (or pip3 --version)

If you want to create virtual environments (rather than simply changing the python version), use the command
> pyenv virtualenv some_name

If you modify the system Python version and/or packages, this could break other utilities (like yum, which is kind of critical in CentOS). But now, switch to another python version and virtual environment using pyenv, and you can add packages without messing with the system version. 
> pip install matplotlib numpy

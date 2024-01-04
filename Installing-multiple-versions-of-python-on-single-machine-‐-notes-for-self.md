
# Installing multiple versions of python on same machine - Notes for self

For example I wanted to install python 2.7 and python 3.12 on same laptop. 

_Note_ : Python 2.7 reached the end of its life on January 1st, 2020. But I still wanted to play with Python 2.7 hence wanted both python 2 and 3 on my laptops. 

Windows and MacOS Steps for installing multiple versions of python are given below

# Windows 

* Typing python on windows takes you to Microsoft store. Disable this as follows : 
Start -> Settings -> Apps -> Advanced App Settings -> App Execution Aliases -> Choose python and python3 and disable them

* Visit https://www.python.org/downloads/ and install python 2.7.18 under C:\Python27 and python 3.12 under C:\Python312

* Add the following paths to Windows path : (System Environment variables, PATH) 

  * C:\Python27  - this is where python 2 executable is located **
  * C:\Python27\Scripts - required so you can use pip2 (which is pip installer for python 2) **
  * C:\Python312  - this is where python 3 executable is located **
  * C:\Python312\Scripts - required so you can use pip3 (which is pip installer for python 3) **
  * C:\Users\<username>\AppData\Local\Programs\Python\Launcher : This is where python launcher py.exe is located **

Now you can use both python 2 and 3. Use the launcher py to do this. 

**C> py -2**
> Python 2.7.18 (v2.7.18:8d21aa21f2, Apr 20 2020, 13:25:05) [MSC v.1500 64 bit (AMD64)] on win32`
> Type "help", "copyright", "credits" or "license" for more information.`
> >>> quit()

**C> py -3**
`Python 3.12.1 (tags/v3.12.1:2305ca5, Dec  7 2023, 22:03:25) [MSC v.1937 64 bit (AMD64)] on win32`
`Type "help", "copyright", "credits" or "license" for more information.`
`>>> quit()`


**Also upgraded pip for python 2 as shown below : **

**C> pip2 list**
DEPRECATION: Python 2.7 will reach the end of its life on January 1st, 2020. Please upgrade your Python as Python 2.7 won't be maintained after that date. A future version of pip will drop support for Python 2.7. More details about Python 2 support in pip, can be found at https://pip.pypa.io/en/latest/development/release-process/#python-2-support
Package    Version
---------- -------
pip        19.2.3
setuptools 41.2.0
WARNING: You are using pip version 19.2.3, however version 20.3.4 is available.
You should consider upgrading via the 'python -m pip install --upgrade pip' command.

**C:> py -2 -m pip install --upgrade pip**
DEPRECATION: Python 2.7 will reach the end of its life on January 1st, 2020. Please upgrade your Python as Python 2.7 won't be maintained after that date. A future version of pip will drop support for Python 2.7. More details about Python 2 support in pip, can be found at https://pip.pypa.io/en/latest/development/release-process/#python-2-support
Collecting pip
  Downloading https://files.pythonhosted.org/packages/27/79/8a850fe3496446ff0d584327ae44e7500daf6764ca1a382d2d02789accf7/pip-20.3.4-py2.py3-none-any.whl (1.5MB)
Installing collected packages: pip
  Found existing installation: pip 19.2.3
    Uninstalling pip-19.2.3:
      Successfully uninstalled pip-19.2.3
Successfully installed pip-20.3.4

**C> pip2 list**
DEPRECATION: Python 2.7 reached the end of its life on January 1st, 2020. Please upgrade your Python as Python 2.7 is no longer maintained. pip 21.0 will drop support for Python 2.7 in January 2021. More details about Python 2 support in pip can be found at https://pip.pypa.io/en/latest/development/release-process/#python-2-support pip 21.0 will remove support for this functionality.
Package    Version
---------- -------
pip        20.3.4
setuptools 41.2.0


**Also upgraded pip for python 3 as shown below : **

**C> pip3 list**
Package Version
------- -------
pip     23.2.1

[notice] A new release of pip is available: 23.2.1 -> 23.3.2
[notice] To update, run: C:\Python312\python.exe -m pip install --upgrade pip

**C> py -3 -m pip install --upgrade pip**
Requirement already satisfied: pip in c:\python312\lib\site-packages (23.2.1)
Collecting pip
  Obtaining dependency information for pip from https://files.pythonhosted.org/packages/15/aa/3f4c7bcee2057a76562a5b33ecbd199be08cdb4443a02e26bd2c3cf6fc39/pip-23.3.2-py3-none-any.whl.metadata
  Downloading pip-23.3.2-py3-none-any.whl.metadata (3.5 kB)
Downloading pip-23.3.2-py3-none-any.whl (2.1 MB)
Installing collected packages: pip
  Attempting uninstall: pip
    Found existing installation: pip 23.2.1
    Uninstalling pip-23.2.1:
      Successfully uninstalled pip-23.2.1
Successfully installed pip-23.3.2

**C>pip3 list**
Package Version
------- -------
pip     23.3.2

**References : **
https://superuser.com/questions/1770299/override-windows-store-open-action-when-launching-python-in-powershell
https://www.thewindowsclub.com/manage-app-execution-aliases-on-windows-10
https://stackoverflow.com/questions/341184/can-i-install-python-3-x-and-2-x-on-the-same-windows-computer

## MacOS


On MacOS , we can use the amazing homebrew package manager to do this. 
**$ curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh --output homebrew_installer.sh**
Review the script homebrew_installer.sh
**$ bash homebrew_installer.sh**

You will be asked for sudo access. Complete homebrew installation by accepting the defaults.

# List packages that can be downloaded and installed : shows a count of 6900 or so ...
**$ brew formulae  | wc -l**
6986 

# Any packages already installed ?
**$ brew list **

# Search for any packages you are interested in 
**$ brew search mariadb**
==> Formulae
mariadb                       mariadb@10.11                 mariadb@10.5                  mariadb@10.9
mariadb-connector-c           mariadb@10.2                  mariadb@10.6                  mariadb@11.0
[ ... ]

# Install pyenv using brew 
**$ brew install pyenv**
[ ... ]
==> Installing pyenv
==> Pouring pyenv--2.3.35.ventura.bottle.tar.gz
[ ... ]


# Start using pyenv to install python 2 and python 3 

# Add pyenv root dir/shims subdir to your path. This directory may not exist until after your first python install

**$ pyenv root**
/Users/balajisrinivasan/.pyenv
**$ echo 'PATH=$(pyenv root)/shims:$PATH' >> ~/.zshrc**

# Install python 2.7.18 using pyenv
**$ pyenv install --list  | grep 2.7.18**
  2.7.18

# Install it 
**$ pyenv install 2.7.18**
[ ...]
Installed Python-2.7.18 to /Users/balajisrinivasan/.pyenv/versions/2.7.18

# Show python versions on your system
**$ pyenv versions**
* system
  2.7.18 

# Set to 2.7.18 and then list your versions again. Now it will show 2.7.18 being set
**$ pyenv global 2.7.18**
**$ pyenv versions     **
  system
* 2.7.18 (set by /Users/balajisrinivasan/.pyenv/version)

**$ which python**
/Users/balajisrinivasan/.pyenv/shims/python

**$ python -V**
Python 2.7.18


# Check pip and upgrade if needed 
**$ which pip**
/Users/balajisrinivasan/.pyenv/shims/pip

**$ pip list**
DEPRECATION: Python 2.7 will reach the end of its life on January 1st, 2020. Please upgrade your Python as Python 2.7 won't be maintained after that date. A future version of pip will drop support for Python 2.7. More details about Python 2 support in pip, can be found at https://pip.pypa.io/en/latest/development/release-process/#python-2-support

Package    Version
---------- -------
pip        19.2.3 
setuptools 41.2.0 

WARNING: You are using pip version 19.2.3, however version 20.3.4 is available.

You should consider upgrading via the 'pip install --upgrade pip' command.

**$ pip install --upgrade pip**

DEPRECATION: Python 2.7 will reach the end of its life on January 1st, 2020. Please upgrade your Python as Python 2.7 won't be maintained after that date. A future version of pip will drop support for Python 2.7. More details about Python 2 support in pip, can be found at https://pip.pypa.io/en/latest/development/release-process/#python-2-support

Collecting pip
  Downloading https://files.pythonhosted.org/packages/27/79/8a850fe3496446ff0d584327ae44e7500daf6764ca1a382d2d02789accf7/pip-20.3.4-py2.py3-none-any.whl (1.5MB)
Installing collected packages: pip
  Found existing installation: pip 19.2.3
    Uninstalling pip-19.2.3:
      Successfully uninstalled pip-19.2.3
Successfully installed pip-20.3.4

**$ pip list**
DEPRECATION: Python 2.7 reached the end of its life on January 1st, 2020. Please upgrade your Python as Python 2.7 is no longer maintained. pip 21.0 will drop support for Python 2.7 in January 2021. More details about Python 2 support in pip can be found at https://pip.pypa.io/en/latest/development/release-process/#python-2-support pip 21.0 will remove support for this functionality.

Package    Version
---------- -------
pip        20.3.4
setuptools 41.2.0



# Install python 3.12 using pyenv

**$ pyenv install --list | grep 3.12**
[...]
  3.12.1
  pypy2.7-7.3.12-src
[...]

# Install it
**$ pyenv install 3.12.1**
[...]
Installed Python-3.12.1 to /Users/balajisrinivasan/.pyenv/versions/3.12.1


# Show python versions on your system
**$ pyenv versions**
  system
* 2.7.18 (set by /Users/balajisrinivasan/.pyenv/version)
  3.12.1

# Set to 3.12 and then list your versions again. Now it will show 3.12 being set
**$ pyenv global 3.12.1**
**$ pyenv versions     **
  system
  2.7.18
* 3.12.1 (set by /Users/balajisrinivasan/.pyenv/version)

**$ python -V**
Python 3.12.1

# Check pip and upgrade if needed 
**$ pip list**
Package Version
------- -------
pip     23.2.1

[notice] A new release of pip is available: 23.2.1 -> 23.3.2
[notice] To update, run: pip install --upgrade pip

**$ pip install --upgrade pip**

Requirement already satisfied: pip in ./.pyenv/versions/3.12.1/lib/python3.12/site-packages (23.2.1)
Collecting pip
  Obtaining dependency information for pip from https://files.pythonhosted.org/packages/15/aa/3f4c7bcee2057a76562a5b33ecbd199be08cdb4443a02e26bd2c3cf6fc39/pip-23.3.2-py3-none-any.whl.metadata
  Downloading pip-23.3.2-py3-none-any.whl.metadata (3.5 kB)
Downloading pip-23.3.2-py3-none-any.whl (2.1 MB)
Installing collected packages: pip
  Attempting uninstall: pip
    Found existing installation: pip 23.2.1
    Uninstalling pip-23.2.1:
      Successfully uninstalled pip-23.2.1
Successfully installed pip-23.3.2

**$ pip list**
Package Version
------- -------
pip     23.3.2


**References : **
https://opensource.com/article/20/6/homebrew-mac
https://opensource.com/article/20/4/pyenv
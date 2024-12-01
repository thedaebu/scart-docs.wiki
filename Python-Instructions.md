<a href="python-scripts">Back</a>
### Installing Pyenv
  1. Open PowerShell
  2. Run command: Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/pyenv-win/pyenv-win/master/pyenv-win/install-pyenv-win.ps1" -OutFile "./install-pyenv-win.ps1"; &"./install-pyenv-win.ps1"
      * Installs Pyenv, which is a Python version manager
  3. Reopen PowerShell
  4. Run command: pyenv --version
      * Displays current version of Python
      * Also shows that installation was successful is Python version is displayed
  5. (optional) Run command: pyenv versions
      * Displays currently installed python versions
### Installing Python Versions
  1. Run command: pyenv install <version>
      * Replace “<version>” with number, recommend 3.11 if not already installed
      * Installs specific python version
  2. Run command: pyenv global <version>
      * Replace “<version>” with python version, recommend 3.11
      * Sets machine’s global python version to said version
### Installing Packages
  1. Run command: pip install pypdf2==3.0.1
      * Installs package to read and create pdfs
  2. Run command: pip install reportlab==4.2.0
      * Installs package for writing tools
  3. Run command: pip install requests==2.31.0
      * Installs package to make http requests
### Running Python Files
  1. Open PowerShell
  2. Travel to the directory of the Python file
  3. Run command: python <file name>
      * Replace “<file name>” with Python’s file name
      * Runs the code inside the Python file
<a href="python-scripts">Back</a>
### Installing Pyenv
  1. Open PowerShell
  2. Run command: <code>Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/pyenv-win/pyenv-win/master/pyenv-win/install-pyenv-win.ps1" -OutFile "./install-pyenv-win.ps1"; &"./install-pyenv-win.ps1"</code>
      * Installs Pyenv, which is a Python version manager
  3. Reopen PowerShell
  4. Run command: <code>pyenv --version</code>
      * Displays current version of Python
      * Also shows that installation was successful is Python version is displayed
  5. (optional) Run command: <code>pyenv versions</code>
      * Displays currently installed python versions
### Installing Python Versions
  1. Run command: <code>pyenv install \<version\></code>
      * Installs specific python version
      * Replace <code>\<version\></code> with number; recommend 3.11 if not already installed
  2. Run command: <code>pyenv global \<version\></code>
      * Sets machine’s global python version to said version
      * Replace <code>\<version\></code> with python version; recommend 3.11
### Installing Packages
  1. Run command: <code>pip install pypdf2==3.0.1</code>
      * Installs package to read and create pdfs
  2. Run command: <code>pip install reportlab==4.2.0</code>
      * Installs package for writing tools
  3. Run command: <code>pip install requests==2.31.0</code>
      * Installs package to make http requests
### Running Python Files
  1. Open PowerShell
  2. Navigate to the directory of the Python file
  3. Run command: <code>python \<file name\></code>
      * Runs the code inside the Python file
      * Replace <code>\<file name\></code> with Python’s file name
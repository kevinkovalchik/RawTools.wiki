If you want to use the 'preview' search functionality of the RawTools quality control feature, you will need to download and install [IdentiPy](https://bitbucket.org/levitsky/identipy/) (PMID: 29682971) or [X! Tandem](https://www.thegpm.org/TANDEM/). 

<br>

### Python download and installation

In order to use IdentiPy, you need to have Python installed. If you already have Python 2.7 installed on your system, you can skip this step (you can check by loading the list of installed programs via `This PC` > `Computer` > `Uninstall or change a program` in the file browser).

First download the latest version of Python 2.7 from [https://www.python.org/downloads/](https://www.python.org/downloads/). In our case this is version 2.7.15. We are going to use the `Windows x86-64 MSI installer` version.

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/windows-image13.PNG)

Click the downloaded installation file to open it, and follow the prompts to install Python using the default settings. After install is complete, open a new Command prompt window and type:

`>python --version`

You should see the current version of Python as an output (in this case 2.7.15). If python is not recognized, see the instructions on [this page](https://github.com/kevinkovalchik/RawTools/wiki/Download-and-prepare-RawTools-for-Windows) for adding Python to your system path (just replace the RawTools directory in the instructions with the Python installation directory).

### IdentiPy download and setup

Go to the [IdentiPy home page](https://bitbucket.org/levitsky/identipy/) and click the 'Downloads' button on the left side menu. 

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/macOS-image12.png)

Click the `Download repository` link and download the ZIP file to your RawTools folder on the Desktop if that is where you are working. Go back to Command prompt and type (an internet connection is required):

`>python -m pip install [downloaded identipy zip file.zip]`

It is also a good idea to install some other packages that IdentiPy can optionally use. In command prompt, enter:

`>python -m pip install cython` <br>
`>python -m pip install pyteomics.cythonize`

Python and IdentiPy should now be ready to go and you are ready to move on to doing a [quality control analysis with RawTools](https://github.com/kevinkovalchik/RawTools/wiki/Run-RawTools-for-quality-control-for-Windows).
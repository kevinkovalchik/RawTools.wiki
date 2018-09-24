If you want to use the 'preview' search functionality of the RawTools quality control feature, you will need to download and install [IdentiPy](https://bitbucket.org/levitsky/identipy/) (PMID: 29682971) or [X! Tandem](https://www.thegpm.org/TANDEM/).

<br>

### Python download and installation

In order to use IdentiPy, you need to have Python installed. However, it may already be installed on your system. Open Terminal (Cmd + Space, and type Terminal in the search bar that appears). In Terminal, enter:

`$python --version`

If it gives you a version number, take a look at what it is. IdentiPy requires Python version 2.7. If you have a 3.XX version, you will need to get a 2.7 version. If you have nothing, you will also need a 2.7 version. In your web browser, go to the [Python download page](https://www.python.org/downloads/release/python-2715/) and download the latest 2.7 version (this is currently 2.7.15). We are interested in the macOS-64bit-installer.

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/macOS-image10.png) 

Open the downloaded Python package file that was just downloaded and install Python with the default settings. 

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/macOS-image11.png)

Now go back to Terminal and input `$python --version` again. You should see the version number now (should be 2.7.15). We are ready to setup IdentiPy.

<br>

### IdentiPy download and setup

Go to the [IdentiPy home page](https://bitbucket.org/levitsky/identipy/) and click the 'Downloads' button on the left side menu. 

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/macOS-image12.png)

Click the `Download repository` link and download the ZIP file to your RawTools folder on the Desktop if that is where you are working. After the file is downloaded, extract it in the same folder. Go back to Terminal and type (the XXXXXX in the IdentiPy path will change depending on what version IdentiPy is at the moment):

`$cd ~/Desktop/RawTools/levitsky-identipy-XXXXXX/` <br>
`$pip install .`

You should see an output at the end similar to the image below:

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/macOS-image13.png)

Now enter a couple more commands to install optional IdentiPy packages:

`$pip install cython` <br>
`$pip install pyteomics.cythonize`

Python and IdentiPy should now be ready to go and you are ready to move on to doing a [quality control analysis with RawTools](https://github.com/kevinkovalchik/RawTools/wiki/Run-RawTools-for-quality-control-for-MacOS).

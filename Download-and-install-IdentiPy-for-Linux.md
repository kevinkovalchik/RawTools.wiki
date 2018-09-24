If you want to use the 'preview' search functionality of the RawTools quality control feature, you will need to download and install [IdentiPy](https://bitbucket.org/levitsky/identipy/) (PMID: 29682971) or [X! Tandem](https://www.thegpm.org/TANDEM/).

<br>

### Python download and installation

In order to use IdentiPy, you need to have Python installed. However, it may already be installed on your system. On most Ubuntu and CentOS systems Python is installed directly out of the box. Open Terminal on your system. In Terminal, enter:

`$python --version`

If it gives you a version number, take a look at what it is. IdentiPy requires Python version 2.7. If you have a 3.XX version, you will need to get a 2.7 version. If you have nothing, you will also need a 2.7 version. 

As the install is going to be different for every type of system, we will not provide a detailed walkthrough for this here. There are many great guides to be found online for [installing Python 2 on Linux](https://docs.python-guide.org/starting/install/linux/). On most systems, the installation is quite easy. 

Once you have installed Python, go back to Terminal and input `$python --version` again. You should see the version number now (should be 2.7.XX). We are ready to setup IdentiPy.

<br>

### IdentiPy download and setup

Go to the [IdentiPy home page](https://bitbucket.org/levitsky/identipy/) and click the 'Downloads' button on the left side menu. 

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/macOS-image12.png)

Right mouse click the `Download repository` link and `Copy Link Address` to get the location of the ZIP file. Go back to your Terminal and navigate to your RawTools folder you created earlier.

`$cd /home/[username]/RawTools`

Download the IdentiPy repository:

`$wget https://bitbucket.org/levitsky/identipy/get/8eae98c82f8a.zip` 

Note, the name of the ZIP in your link may not be the exact same. It depends what commit version IdentiPy is at. Don't worry about this. After the file is downloaded, go back to Terminal and type:

`$python -m pip install /home/[username]/RawTools/8eae98c82f8a.zip` <br>

You should see an output at the end similar to the image below:

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/linux-image8.png)

There are also a couple of other optional pacakges for IdentiPy we recommend installing:

`$pip install cython` <br>
`$pip install pyteomics.cythonize`

Python and IdentiPy should now be ready to go and you are ready to move on to doing a [quality control analysis with RawTools](https://github.com/kevinkovalchik/RawTools/wiki/Run-RawTools-for-quality-control-for-Linux).
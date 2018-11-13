To run the quality control analysis with RawTools, we will use the same raw data file that we used previously for the parsing and quantification analysis. For this walkthrough we are using Terminal (Cmd + Space, type Terminal in the search bar that appears). 

<br>

### General quality control analysis

First navigate to the RawTools directory. We are still using the Desktop location on our system.

`$cd ~/Desktop/RawTools/[RawTools folder]`

Load up the help file for RawTools QC:

`$mono RawTools.exe qc --help`

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/macOS-image14.png)

As you can see, there are many parameters for the QC analysis with RawTools. Let's first do a basic QC analysis with no database search.

`$mono RawTools.exe qc -d ~/Desktop/RawTools/data/ -q ~/Desktop/RawTools/data/qc_output/`

In the command above, the `-d` flag is telling RawTools the directory to look for raw files. Every file in the specified directory will be processed to a single output. The `-q` flag is telling RawTools where to write the output data. This folder does not need to exist prior to the analysis. The Terminal output should appear similar to below:

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/macOS-image15.png)

Within the `qc_output` folder, a `QC.xml` tracking folder and a `QcDataTable.csv` that contains the summarized outputs will both be made. For further details on how to interpret the QC output, please visit the [descriptive page](https://github.com/kevinkovalchik/RawTools/wiki/Quality-control-data-output).

<br>

### Quality control analysis with a database search

To perform a QC analysis with a database search, we will need to use a few more parameters. You will also need a fasta sequence database. We will be using a human database from [UniProt](https://www.uniprot.org/). The search engine we will demonstrate using is IdentiPy, but RawTools is also compatible with X! Tandem. Input the command below:

`$mono RawTools.exe qc -d ~/Desktop/RawTools/data/ -q ~/Desktop/RawTools/data/qc_output_wSearch/ -s identipy --db ~/Desktop/RawTools/data/uniprot_human.fasta --fmods 57.0214@C --xmod 15.9949@M -N 1000 -p /Library/Frameworks/Python.framework/Versions/2.7/bin/python2.7 -I /Library/Frameworks/Python.framework/Versions/2.7/bin/identipy`

This command may need modification depending on your system. Specifically, the `-p` and `-I` flags are trying to locate the python and identipy bin files. If you encounter issues tracking these files down, please make a post on the [Issues page](https://github.com/kevinkovalchik/RawTools/issues) of this GitHub and we will help you.

In this command, the `-s identipy` argument is telling RawTools to do an IdentiPy search. X! Tandem can be similarly invoked using `-s xtandem`. The `--db` input is giving the path to the fasta database to use in the IdentiPy search. This should just be a normal forward database, with no decoy sequences. The `--fmods` is giving the fixed modification to the IdentiPy search. The `--xmod`, `--nmod`, and `--kmod` are all variable modification inputs. The `--xmod` flag is for individual variable modifications, like oxidation or any others. For isobaric tagging, use the `--nmod` and `--kmod` tags. The `-p` flag is pointing to the location of the python bin file, and the `-I` flag to the same for IdentiPy (these are typically found in the same location. The Terminal output should appear similar to below:

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/macOS-image16.png)

As above, for further details on how to interpret the QC output, please visit the [descriptive page](https://github.com/kevinkovalchik/RawTools/wiki/Quality-control-data-output).
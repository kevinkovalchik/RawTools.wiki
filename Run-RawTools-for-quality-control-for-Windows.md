To run the quality control analysis with RawTools, we will use the same raw data file that we used previously for the parsing and quantification analysis. For this walkthrough we are using Command prompt (type `command prompt` in the Windows search to locate the program). 

<br>

### General quality control analysis

First navigate to the RawTools directory. We are still using the rawTools folder location on our system.

`>D:` <br>
`>cd rawTools`

Load up the help file for RawTools QC:

`>RawTools qc --help`

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/windows-image11.PNG)

As you can see, there are many parameters for the QC analysis with RawTools. Let's first do a basic QC analysis with no database search.

`>RawTools qc -d D:\rawTools\ -q D:\rawTools\qc_output\`

In the command above, the `-d` flag is telling RawTools the directory to look for raw files. Every file in the specified directory will be processed to a single output. The `-q` flag is telling RawTools where to write the output data. This folder does not need to exist prior to the analysis. The Command prompt output should appear similar to below:

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/windows-image12.PNG)

Within the `qc_output` folder, a `QC.xml` tracking folder and a `QcDataTable.csv` that contains the summarized outputs will both be made. For further details on how to interpret the QC output, please visit the [descriptive page](https://github.com/kevinkovalchik/RawTools/wiki/Quality-control-data-output).

<br>

### Quality control analysis with a database search

To perform a QC analysis with a database search, we will need to use a few more parameters. You will also need a fasta sequence database. We will be using a human database from [UniProt](https://www.uniprot.org/). The search engine we will demonstrate using is IdentiPy, but RawTools is also compatible with X! Tandem. Input the command below:

`>RawTools qc -d D:\rawTools\ -q D:\rawTools\qc_output_wSearch\ -s identipy --db D:\rawTools\uniprot_human.fasta --fmods 57.0214@C --xmod 15.9949@M -N 1000`

This command may need modification depending on your system. Specifically, the `-p` and `-I` flags are trying to locate the python and identipy bin files. If you encounter issues tracking these files down, please make a post on the [Issues page](https://github.com/kevinkovalchik/RawTools/issues) of this GitHub and we will help you.

In this command, the `-s identipy` argument is telling RawTools to do an IdentiPy search. X! Tandem can be similarly invoked using `-s xtandem`. The `--db` input is giving the path to the fasta database to use in the IdentiPy search. This should just be a normal forward database, with no decoy sequences. The `--fmods` is giving the fixed modification to the IdentiPy search. The `--xmod`, `--nmod`, and `--kmod` are all variable modification inputs. The `--xmod` flag is for individual variable modifications, like oxidation or any others. For isobaric tagging, use the `--nmod` and `--kmod` tags. The Command prompt output should appear similar to below:

![](https://github.com/kevinkovalchik/RawTools/blob/master/documentation/help_images/windows-image14.PNG)

As above, for further details on how to interpret the QC output, please visit the [descriptive page](https://github.com/kevinkovalchik/RawTools/wiki/Quality-control-data-output).
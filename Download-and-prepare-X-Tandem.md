If you want to use the 'preview' search functionality of the RawTools quality control feature, you will need to download and install [IdentiPy](https://bitbucket.org/levitsky/identipy/) (PMID: 29682971) or [X! Tandem](https://www.thegpm.org/TANDEM/).

<brk>

### X! Tandem download and setup

X! Tandem is available for Windows, Linux, and MacOS and can be [downloaded from the X! Tandem website](https://thegpm.org/TANDEM/instructions.html). Just follow the link under the **Download** section and select the appropriate version from the list to download an archive of the program.

After downloading, extract the archive to a location of your choice. If you will only be using X! Tandem in conjunction with RawTools, then placing it inside your RawTools directory might be convenient.

After extracting, you will see three folders: `bin`, `fasta` and `src`. The `bin` folder contains the `tandem.exe` file which is needed to run X! Tandem. Make note of the location of this folder as you will need it to run X! Tandem with RawTools.

X! Tandem should now be ready to go and you are ready to move on to doing a quality control analysis with RawTools:
- [quality control analysis with RawTools in Linux](https://github.com/kevinkovalchik/RawTools/wiki/Run-RawTools-for-quality-control-for-Linux).
- [quality control analysis with RawTools in Windows](https://github.com/kevinkovalchik/RawTools/wiki/Run-RawTools-for-quality-control-for-Windows).
- [quality control analysis with RawTools in MacOS](https://github.com/kevinkovalchik/RawTools/wiki/Run-RawTools-for-quality-control-for-MacOS).

#### Note for Cent OS users
We have found that the latest version of X! Tandem will not run under CentOS 7. This is due to some differences between the CentOS 7 environment and the environment which was used to build the Linux version of X! Tandem. As a convenience (and because we use CentOS 7 ourselves), we have created an [X! Tandem for CentOS repository](https://github.com/kevinkovalchik/X-Tandem-for-CentOS). This repository is a verbatim clone X! Tandem, but the `tandem.exe` executable inside `bin` has been built in CentOS 7, so it will run on that system.
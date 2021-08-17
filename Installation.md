
## Installation instructions
 
The recommended way to install AB12PHYLO is via [conda](https://docs.conda.io/), as it enables easy installation of the widget toolkit for the graphical user interface, [GTK](https://www.gtk.org/).

| :memo: | WINDOWS USERS |
|--------|:--------------|

*Windows users **must** use Anaconda, and run `ab12phylo-init` before starting the graphical `ab12phylo`!*

#### a) install to an existing python3 conda environment
```shell script
conda activate <env>
conda install -c lkndl -c conda-forge -c bioconda ab12phylo
```
where `<env>` is your environment. Please do not install to `(base)`! On `linux-64` or `osx-64` systems, you can then install a combination of the external tools you would like to use via
```shell script
conda install -c bioconda mafft clustalo muscle t-coffee "blast>=2.9.0" raxml-ng "gblocks=0.91b" 
```
Mind that these tools are not available on conda for `win-64` as of 14 May 2021, but might be installable otherwise. In general, the only disadvantage of not having a local installation is relying on the [EMBL service](https://www.ebi.ac.uk/Tools/msa/) to create the MSAs, as AB12PHYLO will download a tree inference tool (RAxML-NG or IQ-Tree 2) and BLAST+ when it is first run or if `--initialize` is passed; and Gblocks executables are packaged in AB12PHYLO.

*Instead of always listing the channels to install from via `-c <channel>`, they can be added to your conda `.condarc` configuration via*

```shell script
conda config --add channels lkndl
conda config --add channels bioconda
conda config --add channels conda-forge
```

*The following fixes should not be necessary any longer, as `--initialize` now checks for these issues:*

If starting the graphical `ab12phylo` fails with something like `ValueError: Namespace Gtk not available`, `ModuleNotFoundError: No module named 'gi'` or nothing happens at all (on Windows) you are missing PyGObject, the python bindings for GTK3:
```shell script
conda install -c conda-forge pygobject gtk3  
```
If all the icons in the GUI are missing, install some:
```shell script
conda install -c conda-forge adwaita-icon-theme hicolor-icon-theme  
```

If you get an `UnsatisfiableError` in conda because of incompatible packages, please use the next approach:

#### b) install to a newly created python3 conda environment
You could run `conda create -n <env> python=3.x` with `x==6|7|8|9` and proceed as in [a)](#a-install-to-an-existing-python3-conda-environment) or download [this file](https://github.com/lkndl/ab12phylo/blob/main/recipe/ab1.yaml) for Linux or [that file](https://github.com/lkndl/ab12phylo/blob/main/recipe/win.yaml) for Windows, then open a terminal or Anaconda Powershell in your download folder and set up the environment specified inside. For Linux:
```shell script
conda env create -f ab1.yaml
```
and for windows in Anaconda prompt:
```shell script
conda env create -f win.yaml
```
Then install AB12PHYLO:
```shell script
conda activate ab1
conda install -c lkndl -c conda-forge -c bioconda ab12phylo
```

#### c) install via pip from PyPI to your system python
This is possibly the method with the most freedom for users on Ubuntu or any Linux with GTK installed per default, but make sure you are definitely not in a conda environment, i.e. there is no `(<env>)` to the left of your shell prompt like this:
```console
(<env>) foo@bar:~$ conda deactivate
foo@bar:~$ 
```
Install an MSA tool of your choice by yourself, then AB12PHYLO and all its python3 [dependencies](https://github.com/lkndl/ab12phylo#dependencies) via
```shell script
pip install ab12phylo
```

If starting `ab12phylo` fails with `No module named 'gi'`, [here](https://pygobject.readthedocs.io/en/latest/getting_started.html) are instructions to install PyGObject. Please be careful, python is probably important for your system!

#### d) build AB12PHYLO from source using git and pip 
Should work on any system and will always install the latest version:
```shell script
git clone https://github.com/lkndl/ab12phylo
cd ab12phylo
pip install --upgrade pip
pip install .
```
Please see [a)](#a-install-to-an-existing-python3-conda-environment) and [c)](#c-install-via-pip-from-pypi-to-your-system-python) if something goes wrong.

#### e) install via pip inside a conda environment
If you are on Linux and would like to install via `pip` inside your conda `<env>`, please check `which python` and `which pip` is active inside the environment (where you will see `(<env>)` to the left of your shell prompt, not shown above).

```console
(<env>) foo@bar:~$ which python
/home/foo/anaconda3/envs/<env>/bin/python

(<env>) foo@bar:~$ which pip
/usr/bin/pip

(<env>) foo@bar:~$ which pip3
/home/foo/anaconda3/envs/<env>/bin/pip3
```
On Windows, use `where` in CMD or `get-command` in a PowerShell instead of `which`.

In the case outlined above, `pip` points to a version outside your conda installation, so use `pip3`. If neither points to your conda, re-start your shell and check the environment. Sometimes there is no `pip` at all, which can be fixed on Linux using your package manager (or `sudo apt-get install python3-pip` on Ubuntu), or in conda via `conda install -c conda-forge pip`.

If you see `No module named 'gi'` make sure to fix that with conda as described in [a)](#a-install-to-an-existing-python3-conda-environment).

## Updating
 
You can update AB12PHYLO almost the same way you installed it:
```shell script
conda update -c lkndl ab12phylo
# or
pip install ab12phylo -U
```
But you will more likely want to update to the newest GitHub version. If you have not done [d)](#d-build-ab12phylo-from-source-using-git-and-pip) before, run
```shell script
git clone https://github.com/lkndl/ab12phylo
cd ab12phylo
```
or `git pull` in the directory in question if you have. Then re-build the newest version with
```shell script
pip install .
```
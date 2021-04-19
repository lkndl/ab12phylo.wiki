
## Installing AB12PHYLO
 
The recommended way to install AB12PHYLO is via [conda](https://docs.conda.io/), as all [external tools](#external-tools) are available from the [Bioconda](https://anaconda.org/bioconda/repo) channel, but any of the following approaches should work:

#### a) install to an existing python3 conda environment
```shell script
conda activate <env>
conda install -c lkndl ab12phylo
```
where `<env>` is your environment. Please do not install to `(base)`! Then install a combination of the external tools you would like to use via
```shell script
conda install -c bioconda "blast>=2.9.0" raxml-ng "gblocks=0.91b" mafft clustalo muscle t-coffee
```
Mind that these tools are not available on conda for `win-64` as of 13 March 2021. 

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
You could run `conda create -n <env> python=3.x` with `x==6|7|8|9` and proceed as in [a)](#a-install-to-an-existing-python3-conda-environment) or download [this file](/recipe/gtk-env.yaml) for Linux or [that file](/recipe/win-env.yaml) for Windows, then open a terminal or Anaconda Powershell in your download folder and set up the environment specified inside via
```shell script
conda env create -f gtk-env.yaml
```
and then install AB12PHYLO:
```shell script
conda activate gtk-env
conda install -c lkndl ab12phylo
```

#### c) install via pip from PyPI to your system python
This is possibly the method with the most freedom for users on Ubuntu or any Linux with GTK installed per default, but make sure you are definitely not in a conda environment, i.e. there is no `(<env>)` to the left of your shell prompt like this:
```console
(<env>) foo@bar:~$ conda deactivate
foo@bar:~$ 
```
Install an MSA tool of your choice and possibly BLAST+ by yourself, then AB12PHYLO and all its python3 [dependencies](#dependencies) via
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
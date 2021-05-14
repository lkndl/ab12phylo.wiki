

Re-describe the process in a little more detail. Especially the runnable parts of the pipeline








## Getting Started

If you run `ab12phylo-cmd` without parameters or with `-h` it will show you the quick usage help:

```
$ ab12phylo-cmd

AB12PHYLO commandline version 0.5.5-beta built on 13 May 2021

usage: ab12phylo-cmd [-h] [-viz] [-view] [-p1 | -p2 | -px] [-dir DIR]
                     [-g GENES [GENES ...]] [-abi ABI_DIR] [-abiset ABI_SET]
                     [-sampleset SAMPLE_SET] [-csv CSV_DIR] [-r2 REGEX_CSV]
                     [-r1 REGEX_ABI | -r3 REGEX_3 REGEX_3 REGEX_3]
                     [-r4 REGEX_REV] [-rf REF [REF ...] | -rd REF_DIR]
                     [-qal MIN_PHRED] [-bad BAD_STRETCH] [-end END_RATIO]
                     [-local | -none | -remote | -xml BLAST_XML [BLAST_XML ...]]
                     [-db DB] [-dbpath DBPATH] [-remotedb REMOTE_DB]
                     [-algo {clustalo,mafft,muscle,t_coffee}]
                     [-gbl {skip,relaxed,balanced,default,strict}]
                     [-tool {raxml-ng,iqtree2}] [-st START_TREES]
                     [-bst BOOTSTRAP] [-uf] [-evomodel EVOMODEL | -findmodel]
                     [-s SEED] [-metric {TBE,FBP}] [-msa_viz [{pdf,png} ...]]
                     [-threshold THRESHOLD]
                     [-out_fmt {pdf,png,svg} [{pdf,png,svg} ...]]
                     [-md MIN_DIST] [-mpd MIN_PLOT_DIST]
                     [-drop DROP_NODES [DROP_NODES ...]]
                     [-replace REPLACE_NODES [REPLACE_NODES ...]] [-root ROOT]
                     [-supp] [-gap GAP_SHARE] [-unk UNKNOWN_SHARE] [-poly]
                     [-i | -v] [-c CONFIG] [-version] [-test] [-q] [-init]
                     [result_dir]

optional arguments:
  -h, --help            show this help message and exit
  -i, --info            show some more information in console output.
  -v, --verbose         show all runtime information in console.
  -c CONFIG, --config CONFIG
                        path to .yaml config file with defaults; command line
                        arguments will override them.
  -version, --version   print version information and exit.
  -test, --test         Test run.
  -q, --headless        do not start a CGI server nor display in browser. For
                        remote use.
  -init, --initialize   re-initialize ab12phylo-cmd: Search for existing
                        BLAST+, RAxML-NG and IQ-Tree installations, or re-run
                        these.

RUN MODES:
  -p1, --prepare        run first part of ab12phylo-cmd, including BLAST but
                        excluding RAxML-NG.
  -p2, --finish         run second part of ab12phylo-cmd, beginning with
                        RAxML-NG.
  -px, --add_xml        after -p1 run; only read BLAST results. Pass file via
                        -xml.
  -viz, --visualize     invoke ab12phylo-visualize by appending ab12phylo-cmd
                        command.
  -view, --view         invoke ab12phylo-view by appending ab12phylo-cmd
                        command.
[...]
```
As the full output is a lot, we introduce this more gradually now:

### Basic options
A simple real-world invocation might look like this:

```shell script
ab12phylo-cmd -abi <seq_dir> \
    -csv <wellsplates_dir> \
    -g <barcode_gene> \
    -rf <ref.fasta> \
    -bst 1000 \
    -dir <results>
```
where:
* `<seq_dir>` contains all input ABI trace files, ending in `.ab1`
* `<wellsplates_dir>` contains the `.csv` mappings of user-defined IDs to sequencer's isolate coordinates
* `<barcode_gene>` was sequenced. more [info](#genes-and-references)
* `<ref.fasta>` contains full GenBank reference records [like this](https://www.ncbi.nlm.nih.gov/nuccore/AF347033.1?report=fasta&log$=seqview&format=text)
* 1000 `-bst` = `--bootstrap` trees will be generated
* `<results>` is where results will be  

### Test run
The pipeline comes with its own test data set. If you pass `-test`, it will read options from an auxiliary (or backup) config file at `<ab12phylo_root>/ab12phylo_cmd/config/test_config.yaml` and run on these. The test run is set to `--verbose` (meaning a lot of small, often unimportant checkpoints will be printed to your terminal) and will run `--no_remote` BLAST search.

### Config Files
As just mentioned, the commandline AB12PHYLO uses files with detailed, static configurations. They somewhat shadow the commandline options, and are indeed intended to make your life a bit easier, and your commandline calls shorter. It is important to note that the commandline supersedes the config, meaning that passing e.g. `--max_threads 4` will override the line:
```yaml
max_threads: 64  # CPU limit
```

Every time `ab12phylo-cmd` saves the results from a run, it also creates a `used_config.yaml`. With this file, and the first few lines of your `ab12phylo.log` (where you can find the call arguments, and the random seed for this run if you didn't set one), you will be able to exactly re-create the run and its results.  
[Here](https://github.com/lkndl/ab12phylo/blob/main/ab12phylo_cmd/config/config.yaml) is the default configuration file.

### More detailed settings
`ab12phylo-cmd` has a lot of defaults, but still allows fine-grained access:

```shell
ab12phylo-cmd -rf <ref.fasta> \
    -db <your_own> \
    -dbpath <your_dir> \
    -abiset <whitelist> \
    -regex_3 <"rx1" "rx2" "rx3"> \
    -algo <mafft-clustalo-muscle-tcoffee> \
    -gbl balanced \
    -local \
    -i \
    -p1

ab12phylo-cmd -p2 \
    -bst 1000 \
    -st [32,16]  \
    -s 4 \
    -v 
```
* **default:** AB12PHYLO will search for `.ab1` and `.csv` files in or below the current working directory
* **default:** use the `./results` subdirectory
* **default:** use the `GTR+Γ` model of evolution
* use `<your_own>` [BLAST+ database](#blast-database); in `<your_dir>`
* only trace files listed in the [`<whitelist>`](#results--motif-search) will be read
* plate number, gene name and well will be parsed from the `.ab1` filename using these three [RegEx](#regex).
* `-algo` will generate the MSA: `mafft`, `clustalo`, `muscle` or `t_coffee`
* `-gbl` sets `Gblocks` MSA trimming mode: `skip`, `relaxed`, `balanced` or `strict`
* `-local` skips online BLAST for sequences not in the local BLAST+ db and [read why](#blast-api)
* `-i` or `--info` shows some more run details in the console
* `-p1` run only part one, up until BLAST; also generates an MView HTML of the MSA to find funny sequences  

For the second invocation:
* `-p2` run part two of AB12PHYLO, starting with RAxML-NG or IQ-Tree 2
* `-st` ML tree searches from `32` random and `16` parsimony-based starting trees
* `-s` fixes the random `--seed` to `4` for reproducibility
* `-v` or `--verbose` shows all logged events in the console

## Run modes
As you might have seen above, you can run `ab12phylo-cmd` in separate parts:

* `-p1` or `--prepare` runs the first stage  

Read in all the input files in the specified directory, map them to their original IDs if wellsplate mappings were provided, and run the sequencing quality control / ABI trace trimming. Also add the reference data, and save the compiled dataset in a `.FASTA` file, in a separate directory for each gene in the analysis. Write a `.CSV` table containing this first-stage metadata.  
Then, build a Multiple Sequence Alignment from each of the gene-wise `.FASTA` files. If the selected algorithm (either MAFFT, Clustal Omega, MUSCLE or T-Coffee) is installed, this computation will be run on your machine; otherwise using the [EMBL service](https://www.ebi.ac.uk/Tools/msa/) for MSA construction.  
The MSAs are trimmed to conserved sites using Gblocks, with one of five different `--gblocks` settings for `ab12phylo-cmd`: `skip`, `relaxed`, `balanced`, `default` or `strict`. After trimming, the single-gene MSAs are concatenated into one multi-gene MSA.  

In a separate, de-synced thread, a BLAST search can be run for the sequence data from the first gene passed after `--genes`. However, downloading one of the large NCBI databases (->`-db`) or waiting until the public BLAST API has finished responding to your `-remote` BLAST queries might take a long time. To ameliorate this, there is:

* `-px` or `--add_xml` reads in BLAST results

If you have run `-p1 --no_BLAST` and uploaded a `<gene>/<gene>.fasta` to [web BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi); you can parse your XML results via:
```shell
-px -xml part1.xml part2.xml
```
Strictly speaking, `-xml` = `--BLAST_xml` is defined as a BLAST+ mode; meaning if you are repeating a run and re-using XMLs from earlier, you can "skip" BLAST by passing `-BLAST_xml result.xml`, but `--no_BLAST --BLAST_xml result.xml` will not work as you can only set a single BLAST mode.  

* `-p2` or `--finish` constructs a tree 

In this central part of the pipeline, a maximum-likelihood tree is inferred from the concatenated MSA using either RAxML-NG or IQ-Tree.  

For RAxML-NG (`--ml_tool raxml-ng`), a user-defined number of ML tree searches starting from random and/or parsimony starting trees is split among several threads. Once this is finished, the maximum-likelihood tree is identified and confidence in this tree is estimated using non-parametric bootstrapping. This is again split among several instances of RAxML-NG (coarse-grained parallelization). After creating bootstrap trees, support values are mapped onto the ML tree.  

For IQ-Tree 2 (`--ml_tool iqtree2`), there is an optional but distinct first step of inferring the best-fit evolutionary model, triggered by passing `--findmodel`. By contrast, the evolutionary model has to be user-defined for RAxML-NG. Furthermore, IQ-Tree can use ultrafast (`--ultrafast`) instead of standard non-parametric bootstrapping. However, the number of iterations  `--bootstrap` will be set to 1000 if a lower number was passed.

Both RAxML-NG and IQ-Tree 2 will produce two ML trees, with TBE and FBP support values.   
When ML inference is finished, `ab12phylo-cmd` will proceed to plotting.

* `-viz` or `--visualize` plots the tree

This stage will be automatically run for `--finish`, but can be called separately and is intended for tree modifications. Please have a look at the `'VISUALIZATION'` section of the in-line help ->`ab12phylo-cmd -h`, and the [matching section](#ab12phylo-visualize--ab12phylo-view) below.

* `-view` or `--view` enables tree searching

Next to creating trees in Newick format as well as graphics, an important part of the `ab12phylo-cmd` results is the `result.html` page. Based on a CGI server backend, this page allows you to select taxa in the tree and calculate diversity statistics; and the `-view` flag re-activates the CGI server that allows this functionality. It is also implicitly part of `-p2` and `-viz`.

## Results + Motif Search
You can import results from `ab12phylo-cmd` into the graphical `ab12phylo`. It's faster, easier and more capable when it comes to viewing and modifying trees. Open a new window/project, press `Ctrl+i` or `Import from commandline version` and select the folder with your commandline results.

Once ML tree inference, bootstrapping and BLAST has finished from the commandline, the pipeline will display a `result.html` in your web browser. This page contains a form that allows **Motif search** across node attributes and calculates diversity metrics for the matching subset/subtree. Entering a space `' '` should match all samples, and entering multiple motifs separated by commas `,` will select all leaves that match at least one motif. 

To select a subtree, enter a motif that matches several leaves or at least two separate specific leaf motifs, with one of them as far left as possible. Entering a single, specific motif for a subtree search can be used to find the index of a node for tree modifications like rooting.

Once you hit `MATCH` or `SUBTREE`, the CGI script in the package will highlight the selection in the tree, as well as compute and display diversity statistics for this 'population'. It will also write and link a file with all selected sample IDs or the paths of the original `.ab1` files in the `/query` subdirectory, which can be used as a whitelist file for a subsequent subset analysis run. Pass it via `-sampleset` if using sample IDs, or via `-abiset` if using file paths. File paths are recommended to reliably exclude outlier versions with identical base ID.

If results are moved or sent, motif search will be possible by using `ab12phylo-view` or starting a CGI server in the directory via `python3 -m http.server --cgi <port>`. Find the port on the intro tab.


## BLAST
If none of the smaller BLAST+ databases are sufficient for your search, you are better of with a [web BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi). Collate your data by running `-p1 --no_BLAST`, then upload the `<gene>/<gene>.fasta` for the gene you wish to use for species annotation. Pass the result via `--BLAST_xml`. You can pass more than one file; AB12PHYLO will use the last annotation for a sample and ignore everything but the first hit.


#### BLAST API
AB12PHYLO is perfectly capable of running online BLAST searches without a BLAST+ installation. However, this is not a suitable main BLAST strategy as BLAST API queries are de-prioritised after just a few attempts. Accordingly, if several runs are attempted on the same data set, passing the `--no_remote` flag will use data from an earlier run by default. You can also leave out species annotation by skipping BLAST entirely with `--no_BLAST`.


#### BLAST+ Database
Sometimes, this pipeline might run headless on a server. To keep it from running head-first in a firewall when it attempts to update its BLAST+ database via FTP, please pre-supply an unzipped, ready-to-use BLAST+ database via `-dbpath` (and `-db` name). Find databases on the [NCBI website](https://ftp.ncbi.nlm.nih.gov/blast/db/), but [web BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi) and `--BLAST_xml` might be both easier and faster.


## Visualization

This is easier in the graphical `ab12phylo`. If you'd like to stick to the commandline:

#### ab12phylo-visualize + ab12phylo-view
`ab12phylo-visualize` will re-plot phylogenies and render a new `results.html`. An end user may use this to switch [support values](#support-values) or plot an MSA visualization with `-msa-viz`. This will take some rendering time for wider alignments.
 `ab12phylo-view` shows results of a previous run in a browser, with motif search enabled. Both commands accept a path to the AB12PHYLO results or default to `.`, and are equivalent to appending to the original `ab12phylo-cmd` call.

```shell script
ab12phylo-view <result_folder>
# or
cd <results_folder>
ab12phylo-view
# or 
ab12phylo-cmd -c <my-config.yaml> -bst 1000 (...) -view
```


#### Support Values
For visualization, you can pick either Felsenstein Bootstrap Proportions `FBP` or [Transfer Bootstrap Expectation](https://doi.org/10.1038/s41586-018-0043-0) `TBE` support values with `-metric`. Newick tree files for both types are generated anyway, so switching the support value metric only requires re-running `ab12phylo-visualize`.


#### MSA visualization
AB12PHYLO can plot an additional rectangular tree with an MSA visualization next to it by passing `-msa_viz`. This is single-threaded and takes some extra time for larger MSAs. If you run `-p1`, you can visually inspect the MView HTML of the alignment for outliers already without having to wait for the entire pipeline.


#### Tree modifications
You can `-drop_nodes`, `-replace_nodes` or subtrees with a placeholder, or `-root` the tree with an outgroup sequence. These options accept integer node indices from [motif search](#results--motif-search). Also see the `VISUALIZATION` section of `--help`, but here is an example:

![screenshot of the results page showing a small tree](https://github.com/lkndl/ab12phylo/wiki/images/rooting_1.png)
To root the tree above at the sample labelled as *Alternaria doliconidium*, enter a query that matches the label and press `SUBTREE`. This will return the index of the node in the tree, here `18`.
![screenshot of the results page showing a small tree](https://github.com/lkndl/ab12phylo/wiki/images/rooting_2.png)

Then re-running `ab12phylo-cmd` with `-viz -root 18` will give us:
![screenshot of the results page showing a small tree](https://github.com/lkndl/ab12phylo/wiki/images/rooting_3.png)

## Advanced use

#### Remote runs
[tmux](https://askubuntu.com/questions/8653/how-to-keep-processes-running-after-ending-ssh-session/220880#220880) and `--headless` are highly recommended for remote runs, as well as [pre-supplying a BLAST+ db](#blast-database), adapting or replacing the [YAML](https://yaml.org/) config file and setting a fixed seed for reproducibility. 


#### Genes and References
If data for several genes is supplied, AB12PHYLO will restrict the analysis to samples that are present for all genes. If this causes a lot of samples to be dropped, it might be worth leaving out a gene entirely by setting `-g` = `--genes` manually. If you somehow have `No samples shared across all genes`, there might be some trace files that seemingly belongs to another gene.

Passing references is closely inter-linked: If a directory of reference files is supplied via `-rd` = `--ref_dir`, the package will try to match the `.FASTA` files inside to genes *by their filename*. For example, `ITS1F.fasta` will be matched to trace data from the *ITS1F* gene. Alternatively, an ordered list of reference files can be passed via `-rf` = `--ref`, and file names will be ignored. 

If you're feeling this neat and precise and set both the genes and individual references, be careful: The pipeline will then deliberately match references and genes *by order*. Therefore, this will make a mess:

```shell script
-g ITS1F OPA10 -rf ../opa10.fasta ITS1F.phy
```


#### RegEx
If you provide wellsplates mappings, AB12PHYLO will parse plate number, gene name and the sequencer's isolate coordinates from the `.ab1` filename with a RegEx and fetch the user-defined ID from the corresponding `.csv` look-up table. To use your own, please consult `--help` and try out your RegEx [here](https://regex101.com/r/Yulwlf/3) or [there](https://regex101.com/r/Yulwlf/5). From a bash shell, enclose the terms with double quotes `"`. The wellsplate number or ID is also parsed from the `.csv` filename with a RegEx.

Provide a RegEx to `--regex_rev` and AB12PHYLO will look out for reverse reads, and add only their reverse complement to the data set.


#### Log File
If you're having trouble, look at the log file! It will be in your results directory and named like `ab12phylo[|-p1|-p2][-view|-viz]?.log`. Alternatively, you can set the `--verbose` flag and get the same information in real-time to your commandline. Your choice!
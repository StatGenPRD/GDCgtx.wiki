Details on running association analysis using routine PGx analysis pipeline (gtx R package) can be found [here](https://github.com/StatGenPRD/GDCgtx/wiki). After association analysis, this post-analysis pipeline generates merged phenotype/genotype data, regional association plot, and phenotype by genotype association plot for variants of interest (specified by user).

**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Create workspace](#workspace)
- [Prepare input files for post analysis](#InputData)
	- [config_postanalysis.txt: required](#config)
	- [models_postanalysis.txt: required](#models)
	- [varlist.txt: required](#varlist)
	- [subjLD.txt: optional](#subjLD)
- [Run analyses](#Run)
- [Monitoring progress](#Monitor)
- [Review results](#Review)
- [Re-running](#Rerun)
	- [Failed jobs](#FailedJobs)


	
## <a name="workspace">Create workspace</a>
You will need to create a subfolder, ```[postanalysis]```,  under the original association analysis folder (/path/to/share/StudyID/Analysis). So you will have a directory structure like
```
> tree /path/to/share/StudyID
`-- Analysis
    |-- analyses: detailed results for each analysis
    |-- input: input files for association analysis
    |-- outputs: summary results, QQ and Manhatton plots for all association analysis
    `-- [postanalysis]: new folder for post-analysis inputs
	        `-- [config_postanalysis.txt: required](#config)
	        `-- [models_postanalysis.txt: required](#models)
	        `-- [varlist.txt: required](#varlist)
	        `-- [subjLD.txt: optional](#subjLD)
 ```
where you will put the required and optional input files for post analysis pipeline under  ```[postanalysis]```. Users can specify different names for the folder and input files as long as they are referenced correctly while running the post-analysis pipeline.

## <a name="InputData">Prepare input files for post analysis</a>
The required and optional input files are listed below. All input files can have ```#``` prefixed comment lines.

### <a name="config">config_postanalysis.txt</a>
This file contains all the high-level (cross-analysis) key-value options, including analysis folder, location of genetic data etc. Except for ```#``` prefixed comment lines, all other non-blank lines will be interpretted as an ```=``` key-value pair like: 
```
#absolute path to your study directory where all analyses were run
dir=/path/to/share/StudyID/Analysis

#absolute path to directory with all *.dose.gz and *.info.gz files including HIBAG results
genotypes=/path/to/share/StudyID/AnalysisReadyData/imputed-20120314

#generate plots under subfolder "plot"
plot=TRUE

#flanking region size in bp
flanking=100000 

# Marker filters
threshold.MAF=0.01
threshold.Rsq=0.01

#use GC adjusted results (TRUE) or not (FALSE)
GC=TRUE

#chunk size in MB for imputation data
#7 for 1000G phase 1 imputation, 4 for 1000G phase 3 imputation
chunkMb=7
```

See the example [here](https://github.com/StatGenPRD/GDCgtx/blob/master/postanalysis/config_postanalysis.txt) for a full listing of accepted options.

### <a name="models">models_postanalysis.txt</a>
This file is used to define the analysis, group and optional contrasts for post-analysis. It is normally a subset of the [models.txt](https://github.com/StatGenPRD/GDCgtx/blob/master/input/models.txt) used in the original association analysis. For the given analysis, group and optinal contrasts, the association results should have been already generated and saved under the default location in the original association analysis. See the example [here](https://github.com/StatGenPRD/GDCgtx/blob/master/postanalysis/models_postanalysis.txt). 

```analysis``` : Required, the label of the analysis which has been used in reports, directories, and filenames.

```groups``` : Required, space separated list of labels of the groups in which this analysis has been conducted.

```varlist``` : Required, the file name of the variant list used for this analysis (Path is required).

```contrasts``` : Optional, space separated list of contrasts to consider of the form ```group1/group2```.

This file needs to be specified in [config_postanalysis.txt](#config) as the following
```
#absolute path to file listing analysis, groups, varlist, contrasts as columns
postanalysis=/path/to/share/StudyID/Analysis/postanalysis/models_postanalysis.txt
```

### <a name="varlist">varlist.txt</a>
This required file lists the variants for post-analysis and should be listed in the [models_postanalysis.txt](#models). Only the first column will be read and is expected to match the ```SNP``` value from the minimac info files. Be careful to ensure these values are present in the data. Since these values are of the form ```chr:position```, you may include additional columns with other labels or comments (e.g. the second column could be rsID and the third a categorization of why the variant was selected). See the example [here](https://github.com/StatGenPRD/GDCgtx/blob/master/postanalysis/varlist.txt).

If you wish to consider a different list of variants for each analysis, you may have multiple files in which case the file names will need to be unique and ideally describe which analysis they will be used for (see the reference in above in [models_postanalysis.txt](#models)).

### <a name="subjLD">subjLD.txt</a>
This optional file lists the subject IDs for LD calculation between variants for post-analysis. Be careful to ensure these subject IDs match to IDs in dosage and phenotype files. Only the first column will be read. You may include a ```#``` prefixed header line or additional columns with other labels or comments. See the example [here](https://github.com/StatGenPRD/GDCgtx/blob/master/postanalysis/subjLD.txt). If ```subjLD.txt``` is not provided, all subjects with genetic data available will be used for LD calculation.

This file needs to be specified in [config_postanalysis.txt](#config) as the following
```
#absolute path to file listing subjects for LD calculation, no header, ID as first column
#If empty, NA or NULL: all subjects will be used for LD calculation
ldsubjects=NULL
```

## <a name="Run">Run analyses</a>
Once input files for post analysis are ready, you can start your analyses by submitting the following command
```
/GWD/appbase/projects/statgen/GXapp/R3.0.0/R-3.0.0/bin/R --vanilla --slave --args [your configure file] </GWD/appbase/projects/statgen/GXapp/G-P_assoc_pipeline/GDCgtx/runpostanalysis.r > [your log file] 2>&1
```
where ```[your configure file]``` is [config_postanalysis.txt](#config) with full path, ```[your log file]``` is the file name for all log messages.


## <a name="Monitor">Monitoring progress</a>
You will know the analyses progress in ```[your log file]```.

## <a name="Review">Review results</a>
There will be 2 new folders created by post analysis pipeline automatically as below
```
> tree /path/to/share/StudyID
`-- Analysis
    |-- analyses: detailed results for each analysis
    |-- input: input files for association analysis
    |-- outputs: summary results, QQ and Manhatton plots for all association analysis
    |-- [postanalysis]: post analysis inputs
    `-- data: merged phenotype and genotype files
    `-- plot: region and phenotype by variant plots
 ```
where ```data``` will contain merged phenotype and genotype files, results files for variants specified in [varlist.txt](#varlist), ```plot``` will contain regional and phenotype by variant plots for variants specified in [varlist.txt](#varlist).


## <a name="Rerun">Re-running</a>
If files under the ```data``` folder contains the correct information, you can rerun using the same command [here](#Run) where the files under ```data``` will not be re-generated and will be used to generate plots under ```plot``` folder. Otherwise, you need to delete the ```data``` folder and rerun using the same command [here](#Run). 


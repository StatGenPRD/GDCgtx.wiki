Details on running association analysis using routine PGx analysis pipeline (gtx R package) can be found [here](https://github.com/StatGenPRD/GDCgtx/wiki). After association analysis, this post analysis pipeline generates merged phenotype/genotype data, regional association plot, and phenotype by genotype association plot for variants of interest (specified by user).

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
	- [plots](#GroupResults)
	- [data](#Outputs)
- [Re-running](#Rerun)
	- [Failed jobs](#FailedJobs)


	
## <a name="workspace">Create workspace</a>
You will need create a subfolder, called "postanalysis",  under your original association analysis folder (/path/to/share/StudyID/Analysis). So you will have a directory structure like
```
> tree /path/to/share/StudyID
`-- Analysis
    |-- analyses: detailed results for each analysis
    |-- input: input files for association analysis
    |-- outputs: summary results, QQ and Manhatton plots for all association analysis
    `-- [postanalysis]
 ```
where ```postanalysis``` will contain required input files for post analysis pipeline

## <a name="InputData">Prepare input files for post analysis</a>

All input files can have ```#``` prefixed comment lines.

### <a name="models">models_postanalysis.txt</a>
This file is used to define the analysis, group and optional contrasts where the post analysis should be done. It is normally a subset of the input file [models.txt](https://github.com/StatGenPRD/GDCgtx/blob/master/input/models.txt) used in the original association analysis. The association results should have been already generated in the original association analysis for the given analysis, group and optinal contrasts. 

```analysis``` : Required, the label of the analysis which has been used in reports, directories, and filenames.

```groups``` : Required, space separated list of labels of the groups in which this analysis has been conducted.

```varlist``` : Required, the file name of the variant list used for this analysis (Path is required).

```contrasts``` : Optional, space separated list of contrasts to consider of the form ```group1/group2``` where the ```group1``` and ```group2``` are labels defined in ```groups.txt```.

See the example [here](https://github.com/StatGenPRD/GDCgtx/blob/master/postanalysis/models_postanalysis.txt).


### <a name="varlist">varlist.txt</a>
This required file lists the variants for post-analysis. Only the first column will be read and is expected to match the ```SNP``` value from the minimac info files. Be careful to ensure these values are present in the data.

Since these values are of the form ```chr:position```, you may include additional columns with other labels or comments (e.g. the second column could be rsID and the third a categorization of why the variant was selected). You may include a ```#``` prefixed header line. See the example [here](https://github.com/StatGenPRD/GDCgtx/blob/master/postanalysis/varlist.txt).

If you wish to consider a different list of variants for each analysis, you may have multiple files in which case the file names will need to be unique and ideally describe which analysis they will be used for (see the reference in above in [models_postanalysis.txt](#models)).

### <a name="config">config_postanalysis.txt</a>
This file contains all the high-level (cross-analysis) key-value options, including analysis folder, location of genetic data etc. Comment lines can be pre-fixed with ```#```. All other non-blank lines will be interpretted as an ```=``` key-value pair like: 
```
#generate plots under subfolder "plot"
plot=TRUE

#flanking region size in bp
flanking=100000 

# Marker filters
threshold.MAF=0.01
threshold.Rsq=0.01

#chunk size in MB for imputation data
#7 for 1000G phase 1 imputation, 4 for 1000G phase 3 imputation
chunkMb=7
```

See the example [here](https://github.com/StatGenPRD/GDCgtx/blob/master/postanalysis/config_postanalysis.txt) for a full listing of accepted options.

### <a name="subjLD">subjLD.txt</a>
This optional file lists the subject IDs for LD calculation between variants for post-analysis. Be careful to ensure these subject IDs match to IDs in dosage and phenotype files. Only the first column will be read. You may include a ```#``` prefixed header line or additional columns with other labels or comments. See the example [here](https://github.com/StatGenPRD/GDCgtx/blob/master/postanalysis/subjLD.txt).

If ```subjLD.txt``` is not provided, all subjects with genetic data available will be used for LD calculation.

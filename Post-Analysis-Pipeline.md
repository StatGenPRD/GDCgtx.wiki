Details on running association analysis using routine PGx analysis pipeline (gtx R package) can be found [here](https://github.com/StatGenPRD/GDCgtx/wiki). After association analysis, this post analysis pipeline generates merged phenotype/genotype data, regional association plot, and phenotype by genotype association plot for variants of interest (specified by user).

**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Create workspace](#workspace)
- [Prepare input files for post analysis](#ClinicalData)
	- [varlist.txt](#varlist)
	- [models_postanalysis.txt](#models)
	- [config_postanalysis.txt](#config)
	- [subjLD.txt](#subjLD)
- [Run analyses](#Run)
- [Monitoring progress](#Monitor)
- [Review results](#Review)
	- [plots](#GroupResults)
	- [data](#Outputs)
- [Re-running](#Rerun)
	- [Failed jobs](#FailedJobs)
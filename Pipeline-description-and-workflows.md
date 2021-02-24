# Pipeline description

Ellipsis is a pipeline meant to assemble, identify and annotate the genome of bacterial species, with special emphasis on plasmids. 
The pipeline will run hybrid assembly, predict sequence types, predict and type plasmids in the assembly, and run resistance- and virulence gene identification on each separate predicted sequence in the genome. Thus, you get information on which resistance- and virulence genes are present, and also their location in the genome, in addition to incompatibility types. Lastly, the pipeline also allows mapping of reads to a reference, and outputs the percent coverage of the reference.

The pipeline consist of four workflows, described below.

## Pipeline overview
<p align="center"><img src="https://github.com/NorwegianVeterinaryInstitute/Ellipsis/blob/master/pipeline.png" alt="Ellipsis" width="800"></p>
* Optional process

## Workflows
### Hybrid assembly (Red arrows)
In this workflow, the long and short reads are quality controlled using [NanoPlot](https://github.com/wdecoster/NanoPlot), [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) and [MultiQC](https://multiqc.info/). Then, long reads are trimmed by Phred-score (optional) using [Canu](https://github.com/marbl/canu), and short reads are trimmed using [Trim-Galore](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/). The long reads are then filtered (> 1000 bp length) and subsampled with [Filtlong](https://github.com/rrwick/Filtlong) based on quality of either the long reads themselves, or the short reads used as a read reference. Following these steps, [Unicycler](https://github.com/rrwick/Unicycler) use the long and short reads to assemble the genomes, and [Quast](http://quast.sourceforge.net/) is used for quality control. After the assembly, MLST is run using [mlst*](https://github.com/tseemann/mlst), and plasmid sequences are predicted by using [MOB-suite](https://github.com/phac-nml/mob-suite). Each predicted plasmid (and optionally the chromosome) is then run through [ResFinder](https://bitbucket.org/genomicepidemiology/resfinder/src/master/), [VirulenceFinder](https://bitbucket.org/genomicepidemiology/virulencefinder/src/master/), [PlasmidFinder](https://bitbucket.org/genomicepidemiology/plasmidfinder/src/master/), and [Prokka](https://github.com/tseemann/prokka). The Illumina short reads are also run through [ARIBA](https://github.com/sanger-pathogens/ariba) to confirm resistance- and virulence genes, as well as predicting sequence types. Lastly, the results from all processes are collated and reports are generated.

### Draft assembly (Blue)
This workflow is similar to the one described above, but only includes Illumina reads and thus generates a draft assembly. The assembly is run through the same processes as above.

### No assembly (Black)
This workflow only runs MLST, MOB-suite and the virulence- and antimicrobial resistance gene detection. ARIBA is not run in this workflow. 

### Plasmid mapping (PlasMap, purple)
In this workflow, Illumina reads are mapped to a reference using [BWA mem](http://bio-bwa.sourceforge.net/). [Samtools](https://github.com/samtools/samtools) is then used to extract information from the mapping, the information is collated, and reports are generated.



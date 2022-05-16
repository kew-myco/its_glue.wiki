## Pipe one: chromatograms to ITS sequences

In the output directory specified, the pipeline will create the following subdirectories:
```
assembly/
its/
```

### `assembly/`

The `assembly/` folder contains the results of basecalling each pair of forward and reverse chromatograms in consensus. It contains the following files for each pair:  
&nbsp;  
`*_cons.align.fa` - fasta of aligned forward and reverse sequences  
`*_cons.fa` - fasta of (union) consensus sequence of forward and reverse reads  
`*_cons.fq` - fastq of (union) consensus sequence of forward and reverse reads. Quality scores not particularly informative, see Tracy documentation.  
`*_cons.txt` - text file containing info on alignment of forward and reverse reads  
`*_cons_1st.abif` - tsv of info on basecalling reverse read  
`*_cons_2nd.abif` - tsv of info on basecalling forward read  

`assembly/` also contains the standalone files:  
`con_list.fasta` - fasta of all consensus sequences.  
`basecall_log.txt` - text log recording any error output from the basecalling process.  

### `its/`

The `its/` folder contains the output of two runs of the `ITSx` tool; one run on consensus sequences, and one run on single-direction reads where a fungal ITS sequence could not be detected in the consensus. Files from the consensus run have the prefix `consensus.` and files from the single-direction run have the prefix `single_direction.`. Most of the output is fairly self explanatory upon opening, but see the [**ITSx manual**](https://microbiology.se/publ/itsx_users_guide.pdf) for full details.

`its/` also contains two files of collated output:  
`consensus.merged_ITS_seqs.fasta`- fasta collating extracted ITS (1-5.8S-2) from the consensus run  
`all.merged_ITS_seqs.fasta` - fasta collating all extracted ITS (1-5.8S-2) from both runs (consensus and single-direction)  

&nbsp;  
## Pipe two: ITS sequences to OTUs
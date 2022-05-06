## Pipe one: chromatograms to ITS sequences

In the output directory specified, the pipeline will create the following subdirectories:
```
assembly/
its/
logs/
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

It also contains one file `con_list.fasta`, which collates all consensus sequences.

### `its/`

### `logs/`

&nbsp;  
## Pipe two: ITS sequences to OTUs
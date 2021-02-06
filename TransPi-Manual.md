## Requirements   

- System: Linux OS  

- Data type: Paired-end reads   

    Example: `IndA_R1.fastq.gz`, `IndA_R2.fastq.gz`

    NOTES:  
    - Make sure reads end with `_R1.fastq.gz` and `_R2.fastq.gz`    

    - Multiple individuals can be added to the same directory.  


## Downloading TransPi   

1- Clone the repository   

```

git clone https://github.com/rivera10/TransPi.git  

```  

2- Move to the TransPi directory  

```

cd TransPi

```  


## Installation and configuration

1- The precheck run needs a `PATH` as an argument for running and installing (locally) all the databases and programs the pipeline needs.   

```

bash precheck_TransPi.sh /home/ubuntu/TransPi

```  

**NOTE:**   
> > This process may take a while depending on the options you select. Step that takes longer is downloading (if desired) the entire metazoan proteins from UniProt (6Gb). Other processes and databases are relatively fast depending on internet connection.   
   
## Running TransPi

We recommend to run TransPi with the option `--all` where it will do the complete analysis, from raw reads filtering to annotation. Other options describe below.  


To run the complete pipeline.    
```

nextflow run TransPi.nf --all -with-conda ~/anaconda3/envs/TransPi \
     --reads '/home/rrivera/TransPi/reads/*_R[1,2].fastq.gz' \
     --k 25,41,53 --max_rd_len 75 --rd_len_cutof 75

```  

Arguments explanations:
```
--all                run the whole analysis  
-with-conda          conda installation from the precheck       
--reads              specify the `PATH` of the paired-end reads  
--k                  kmers list to use for the assemblies  
--max_rd_len         max read length in the library  
--rd_len_cutof       read length cutoff  
```

**NOTES**  
> > 1- If you combined multiple libraries of the same individual to create a reference transcriptome, which will be later use in downstream analyses (e.g. Differential Expression), make sure the kmer list is based on the length for the shortest read library and the read cutoff based on the longest read length.  

> > &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Example: Combining reads of 100bp with 125bp  

## Results  
After a successful run of TransPi all the results are save in a directory called `results`. This directory divided into multiple directories for each major step of the pipeline.
```
- assemblies = all individual assemblies
- busco3 = busco V3 results
- busco4 = busco V4 results
- evigene = non-redundant final assemblies (ends with name `.combined.okay.fa`)
- fastqc = fastqc html files
- figures = figures created by TransPi (BUSCO comparison, Annotation, GO, etc)
- filter = html files generated from filter step
- pipeline_info = nextflow report, trace file and others
- stats = some basic stats from all steps of TransPi
- transdecoder = transdecoder results
- trinotate = annotation results
- versions.txt = file with all versionts of the tools used by TransPi  
```


Also a directory called `work` is also created. It containes all the nextflow working files. This can be removed after the pipeline is done since all important files are stored in the `results` directory.  



## TransPi (individual analyses)

TransPi can run the analyses performed by the `--all` individually.   

```
        --onlyAsm       Run only the Assemblies and EvidentialGene analysis

        --onlyEvi       Run only the Evidential Gene analysis

        --onlyAnn       Run only the Annotation analysis (starting from a final assembly)
```


## Additional options

--allBuscos  
--rescueBusco  
--shortTransdecoder  
--outdir Results_DEV   
-w work_DEV  


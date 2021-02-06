## Requirements   

- System: Linux OS  

- Data type: Paired-end reads   

- Directory called `reads` with the compressed FASTQ files to analyze  

    Create this directory before all other steps.   

    Example: IndA_R1.fastq.gz, IndA_R2.fastq.gz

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

1- After the requirements are satisfied you can run the precheck script. The precheck run needs a PATH as an argument for running and installing (locally) all the databases and programs the pipeline needs.   

```

bash precheck_TransPi.sh /home/ubuntu/TransPi

```  

**NOTE:**   
This process may take a while depending on the options you select. Step that takes longer is if you choose to download the entire metazoan proteins from UniProt (6Gb). Other processes and databases are relatively fast depending on internet connection.   

2- If the precheck run was successful all the programs and databases for running TransPi were installed (locally) in the specified PATH you ran the script. Proceed to modify the file `nextflow.config` for the kmer list to be used for your reads and your reads length.  

Example for read lengths of 100bp:    

```  
    // kmers list (depends on read length!)
    k="25,37,43,55,63"

    //#maximal read length
    max_rd_len="100"
    //[LIB]
    //#maximal read length in this lib
    rd_len_cutof="100"

```

**NOTES**  
1- If you combined multiple libraries of the same individual to create a reference transcriptome, which will be later use in downstream analyses (e.g. Differential Expression), make sure the kmer list is based on the length for the shortest read library.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Example: Combining reads of 100bp with 125bp  

2- There are other values you can modify such as insert size and minimum aligned length. If not sure leave the values as it is.   

3- Lines that start with `//` are comments that can provide information of the parameter that follows the comment. 

# Installing TransPi
### Requirements   

- System: Linux OS  

- Data type: Paired-end reads   

    Example: `IndA_R1.fastq.gz`, `IndA_R2.fastq.gz`

    NOTES:  
    - Make sure reads end with `_R1.fastq.gz` and `_R2.fastq.gz`    

    - Multiple individuals can be run at the same time.  


### Downloading TransPi   

1- Clone the repository   

```

git clone https://github.com/rivera10/TransPi.git  

```  

2- Move to the TransPi directory  

```

cd TransPi

```  

### Installation and configuration

1- The precheck run needs a `PATH` as an argument for running and installing (locally) all the databases and programs the pipeline needs.   

```

bash precheck_TransPi.sh /home/ubuntu/TransPi

```  

**NOTE:**   
> - This process may take a while depending on the options you select. Step that takes longer is downloading (if desired) the entire metazoan proteins from UniProt (6Gb). Other processes and databases are relatively fast depending on internet connection.   
   
# Running TransPi

### Full analysis example
We recommend to run TransPi with the option `--all` where it will do the complete analysis, from raw reads filtering to annotation. Other options describe below.  


To run the complete pipeline.    
```

nextflow run TransPi.nf --all -with-conda ~/anaconda3/envs/TransPi \
     --reads '/home/rrivera/TransPi/reads/*_R[1,2].fastq.gz' \
     --k 25,41,53 --max_rd_len 75 --rd_len_cutof 75

```  

Arguments explanations:
```
--all                run full TransPi analysis  
-with-conda          conda installation from the precheck       
--reads              specify the `PATH` of the paired-end reads  
--k                  kmers list to use for the assemblies  
--max_rd_len         max read length in the library  
--rd_len_cutof       read length cutoff  
```

**NOTE**  
> - If you combined multiple libraries of the same individual to create a reference transcriptome, which will be later use in downstream analyses (e.g. Differential Expression), make sure the kmer list is based on the length for the shortest read library and the read cutoff based on the longest read length.  

> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Example: Combining reads of 100bp with 125bp  

### Results  
After a successful run of TransPi all the results are save in a directory called `results`. This directory divided into multiple directories for each major step of the pipeline.
```
- assemblies      all individual assemblies
- busco3          busco V3 results
- busco4          busco V4 results
- evigene         non-redundant final assemblies (ends with name `.combined.okay.fa`)
- fastqc          fastqc html files
- figures         figures created by TransPi (BUSCO comparison, Annotation, GO, etc)
- filter          html files generated from filter step
- pipeline_info   nextflow report, trace file and others
- stats           some basic stats from all steps of TransPi
- transdecoder    transdecoder results
- trinotate       annotation results
- versions.txt    file with all versions of the tools used by TransPi  
```

Also a directory called `work` is also created. It contains all the nextflow working files. This can be removed after the pipeline is done since all important files are stored in the `results` directory.  

### Individual steps

TransPi can also run the analyses performed by the `--all` individually.   

```
    --onlyAsm       
           Run only the Assemblies and EvidentialGene analysis

    --onlyEvi       
           Run only the Evidential Gene analysis

    --onlyAnn       
           Run only the Annotation analysis (starting from a final assembly)
```

#### --onlyAsm
Run only the Assemblies and EvidentialGene analysis.   

Example for `--onlyAsm`:  
```

nextflow run TransPi.nf --onlyAsm -with-conda ~/anaconda3/envs/TransPi \
     --reads '/home/rrivera/TransPi/reads/*_R[1,2].fastq.gz' \
     --k 25,41,53 --max_rd_len 75 --rd_len_cutof 75

```  

**NOTE**
> - Can take multiple samples at the same time.

#### --onlyEvi  
Run only the Evidential Gene analysis  

Example for `--onlyEvi`:  
```

nextflow run TransPi.nf --onlyEvi -with-conda ~/anaconda3/envs/TransPi 


``` 

**NOTES**
> - TransPi looks for a directory named `onlyEvi`. It expects one file per sample to perform the reduction. The file should have all the assemblies concatenated into one.   
> - Can take multiple samples at the same time.


#### --onlyAnn 
Run only the Annotation analysis (starting from a final assembly)  

Example for `--onlyAnn`:  
```

nextflow run TransPi.nf --onlyAnn -with-conda ~/anaconda3/envs/TransPi 


``` 

**NOTES**
> - TransPi looks for a directory named `onlyAnn`. It expects one file per sample to perform the annotation.   
> - Can take multiple samples at the same time.


# Additional options

There are other parameters that can be changed when executing TransPi.  
```
Output options:

    --outdir     
        name of output directory. Example: `--outdir Sponges_150`  
        Default "results"

    -w, -work        
        name of working directory. Example: `-work Sponges_work`. Only one dash is needed for `-work` since it is a nextflow function.   
        
    --tracedir
        Name for directory to save pipeline trace files
        Default "pipeline_info"

Additional analyses:

    --filterSpecies
        Perform psytrans filtering of transcriptome. Requires options `--host` and `--symbiont`

        --host 
            Host (or similar) protein file.

        --symbiont
            Symbionts (or similar) protein files

        --psyval
            Psytrans value to train model
            Default "160"

    --allBuscos  
        Run BUSCO analysis in all assemblies

    --rescueBusco  
        Generate BUSCO distribution analysis

        --minPerc
            Mininmum percentage of assemblers require for the BUSCO distribution
            Default ".70"

    --shortTransdecoder 
        Run Transdecoder without the homology searches 

    --withSignalP
        Include SignalP for the annotation. Needs manual installation. See CBS tools information below. 
        Default "false"
  
    --withTMHMM
        Include TMHMM for the annotation. Needs manual installation. See CBS tools information below. 
        Default "false"

    --withRnammer
        Include Rnammer for the annotation. Needs manual installation. See CBS tools information below. 
        Default "false"

Skip options:

    --skipEvi
        Skip EvidentialGene run in --onlyAsm option.
        Default "false"

    --skipQC
        Skip FastQC step
        Default "false"

    --skipFilter
        Skip fastp filtering step
        Default "false"

    --skipReport
        Skip generation of final TransPi report
        Default "false"

Other parameters:

    --minQual
        Minimum quality score for fastp filtering
        Default "25"

```

# Extra information
1- If an error occurs and you need to resume the pipeline just include the `-resume` option when calling the pipeline.  

```

./nextflow run TransPi.nf --all -with-conda ~/anaconda3/envs/TransPi -resume


```   

</br>  

2- The `template.nextflow.config` file has different configurations for the each program of the pipeline (*e.g.* some with a lot of CPUs, others with a small amount of CPUs). You can modify this depending on the resources you have in your system.   

Example:

```

process {
    withLabel: big_cpus {
        cpus='30'
        memory='15 GB'
    }


```  

In this case, all the processes using the label `big_cpus` will use 30 CPUs. If your system only has 20 please modify this values accordingly to avoid errors. 


3- We are using [SLURM](https://slurm.schedmd.com/documentation.html) as our job manager in our server. If you do not need this specification or are running locally (or in a Virtual machine) just simply erase the following lines that are custom for our system.    

```
        executor='slurm'
        clusterOptions='-p lemmium --qos=normal'
```  
Or comment the lines  
```
        //executor='slurm'
        //clusterOptions='-p lemmium --qos=normal'
```  

However, if your system is using `SGE`, `PBS/Torque`, etc., change the `executor` part for the one use by your system.

Example:
```
        executor='pbs'
        clusterOptions='-p lemmium --qos=normal'

```


The line `clusterOptions` can be used to add any other option that you will usually use for your job submission.  

Example of `SLURM`:

```

#SBATCH --get-user-env                                                                                                           
#SBATCH --clusters=inter                                                                                                  
#SBATCH --partition=teramem_inter                                                                                              
#SBATCH --mail-user=user@mail.com                                                                                            
#SBATCH --mail-type=ALL

```
Can be used like this:

```

clusterOptions='--get-user-env --clusters=inter --partition=teramem_inter --mail-user=user@mail.com --mail-type=ALL'


```

**NOTE**  
Setting the correct CPUs and RAM of your system is important because `nextflow` will start as many jobs as possible if the resources are available. 

Example:

```

process {
    withLabel: big_cpus {
        cpus='30'
        memory='15 GB'
    }


```  
If you are in a VM with 120 CPUs, `nextfow` will be able to start four processes with the label `big_cpus`.  

</br>

4- The precheck is designed to create a new `nextflow.config` every time is run with with the `PATH` to the databases. You can modify the values that do not need editing for your analysis on the `template.nextflow.config`. This way you avoid doing the same changes to the `nextflow.config` after the precheck run.

Example: Modify the `template.nextflow.config` with your cluster info to avoid repeating these in the future.  

</br>

5- To avoid calling the pipeline using `./nextflow` you can modify the nextflow command like this `chmod 777 nextflow`. For running the pipeline you just need to use:  

```

nextflow run TransPi.nf

```    

6- To monitor your pipeline remotely without connecting to the server via ssh use [Nextflow Tower](https://tower.nf/login). Make an account with your email and follow their instructions. After this, you can now run the pipeline adding the `-with-tower` option. 

```

./nextflow run TransPi.nf --all -with-tower -with-conda ~/anaconda3/envs/TransPi  


```


# Preparations
Download the pipeline

# Setting up the project folder
First, prepare a new folder for the project. It is easiest to do it by creating the folder where the RAW datafiles will be stored, as it creates that way the entire path

```
mkdir -p /path/to/your/project/FASTQ/RAW
```

and then copy the required files into the project folder

```
cd /path/to/your/project
cp ~/git/Snakebite-RNAseq/*.yaml .
cp ~/git/Snakebite-RNAseq/*.sh .
```
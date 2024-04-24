    cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Ragtag_Salsa_Hap2.masked.fasta .
    cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam .

    wget https://bioinf.uni-greifswald.de/bioinf/partitioned_odb11/Viridiplantae.fa.gz
    
    #gunzip
    gunzip Viridiplantae.fa.gz

    export BRAKER_SIF=/sphinx_local/images/braker3_latest.sif
    export AUGUSTUS_CONFIG_PATH=/home/ozturk/miniconda3/envs/busco/config
    echo $AUGUSTUS_CONFIG_PATH

    singularity shell -B $PWD $BRAKER_SIF
    export AUGUSTUS_CONFIG_PATH=/home/ozturk/miniconda3/envs/busco/config
    echo $AUGUSTUS_CONFIG_PATH
    
    #Exit the interactive shell
    Ctrl + D

    mkdir braker_hap1
    
    singularity exec -B $PWD /sphinx_local/images/braker3_latest.sif braker.pl --genome=Redbud_Ragtag_Salsa_Hap2.masked.fasta \
    --bam=Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam \
    --prot_seq=Viridiplantae.fa \
    --workingdir=braker_hap1 \
    --threads 20 \
    --useexisting \
    --gff3 \
    --AUGUSTUS_CONFIG_PATH $AUGUSTUS_CONFIG_PATH \
    --species=Ccanadensis
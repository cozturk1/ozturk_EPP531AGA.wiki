    mkdir 3D-DNA
    cd 3D-DNA

    ln -s /pickett_sphinx/projects/EPP531_AGA/oksuz/3D/merged_nodups.txt .
    ln -s /pickett_sphinx/projects/EPP531_AGA/oksuz/3D/Sassafras_V1.0_with_Hi-C_80X_045.hic.hap2.p_ctg.fasta.filtered.filtered .
    
    spack load /acgsl7y
   
    bash /pickett_shared/software/3d-dna-201008/run-asm-pipeline.sh Sassafras_V1.0_with_Hi-C_80X_045.hic.hap2.p_ctg.fasta.filtered.filtered.fasta merged_nodups.txt

    bash /pickett_shared/software/3d-dna-201008/finalize/finalize-output-w-stats.sh \
        -c 12 \ #no. of chromosomes
        -s 15000 \ #tiny_thresholds
        -l Your_Assembly \
        Your_Assembly.final.cprops \
        Your_Assembly.final.asm \
        Your_Assembly.final.fasta \
        final \
        >& Your_Assembly.3d_dna_final.out



    mkdir Syri
    cd Syri

    ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/*.fa .

    spack load minimap2
    minimap2 -ax asm5 -t 5 hap1_subset_9.fa hap1_subset_9.fa > hap1-vs-hap2.sam

    spack load /r67sol
    samtools view -b -@ 1 hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam

    rm hap1-vs-hap2.sam

    singularity exec -B $PWD /sphinx_local/images/syri_1.6.3--py38hdbdd923_2.sif syri -c Dogwood_hap1-vs-hap2_Chr9.bam -r hap1_subset_9.fa -q hap2_subset_9.fa -F B --cigar --nc 3

    nano genomes.txt

hap1_subset_9.fa        Hap1_Chr09
hap2_subset_9.fa        Hap2_Chr09

    #Install plotsr with conda
    conda create -n plotsr
    conda activate plotsr
    conda install bioconda::plotsr

    #Run Plotsr
    plotsr --sr syri.out --genomes genomes.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300

    conda deactivate
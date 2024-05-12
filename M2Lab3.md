    mkdir Busco
    cd Busco
-
    mv /pickett_sphinx/projects/EPP531_AGA/oksuz/BUSCO/Sassafras_V1.0_with_Hi-C_80X_045.hic.hap2.p_ctg.fasta .
-
    singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i Genome.fasta -m genome -l embryophyta -c 5 -o busco_results
-
    mkdir MT_CP_removal
    cd MT_CP_removal

    spack load minimap2
-
    minimap2 -t 5 -x asm5 Chloroplast_genome.fasta assembly.fasta > Alignment.paf
-
    cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/find_scaffolds_by_paf_coverage.py .
    cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/remove_contigs_by_name.py .
-
    python3 find_scaffolds_by_paf_coverage.py Alignment.paf > Alignment_list.txt
-
    python remove_contigs_by_name.py Alignment_list.txt assembly.fasta
    mv assembly.fasta assembly-CP_filtered.fasta

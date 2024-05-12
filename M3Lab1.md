    ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Genome_Hap2.fasta .

    spack load /ajwoixl

    /pickett_shared/software/RepeatModeler-2.0.3/BuildDatabase -name Redbud -engine ncbi Redbud_Genome_Hap2.fasta
    #output
    #Building database Redbud:
    #Reading Redbud_Genome_Hap2.fasta...
    #Number of sequences (bp) added to database: 7 ( 317988044 bp )

    /pickett_shared/software/RepeatModeler-2.0.3/RepeatModeler -pa 3 -engine ncbi -database Redbud 2>&1 | tee 00_Redbud_repeatmodeler.log

    mkdir repeatmasker
    cd repeatmasker
    cat /pickett_shared/software/RepeatMasker/Libraries/eudicotyledons-rm.fa /pickett_shared/software/RepeatMasker/Libraries/RMRB.fasta 
    /pickett_sphinx/projects/EPP531_AGA/ptandy/share/repeatmodeler/RedBud-families.fa > Redbud_totalRepeatLib.fa

    cat Redbud_totalRepeatLib.fa | grep ">" |wc -l

    #Mask our genome

    /pickett_shared/software/RepeatMasker/RepeatMasker \
    -lib Redbud_totalRepeatLib.fa \
    -e rmblast \
    -pa 3 \
    -nolow \
    -xsmall \
    -gff \
    Redbud_chr_all.fasta \
    >& Redbud_1.0.0_RMasker.out



    mv braker.aa Ccanadensis_protein_hap1.fasta

    ln -s /pickett_sphinx/projects/EPP531_AGA/ozturk/entap/Ccanadensis_protein_hap1.fasta .

    spack load diamond
    spack load rsem
    spack load interproscan
    spack load transdecoder

    /sphinx_local/software/EnTAP-1.0.0/bin/EnTAP \
    --runP \
    -i Ccanadensis_protein_hap1.fasta \
    --ini /sphinx_local/software/EnTAP-1.0.0/entap_config_Oct2023.ini \
    -d /sphinx_local/software/EnTAP-1.0.0/bin/uniprot_sprot.dmnd \
    -t 5
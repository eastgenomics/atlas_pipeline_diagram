# Atlas Pipeline v1.2.0

### Legend

| Color | Workflow |
|-------|----------|
| 🔵 Blue | atlas_main_workflow |
| 🟣 Purple | atlas_cnv_workflow |
| 🟢 Green | msi_tmb_workflow |
| ⚪ White | standalone app |

```mermaid
flowchart LR
    %% Inputs
    samplesheet[/"samplesheet"/] --> bcl_convert

    bcl_convert --> sentieon_bwa
    bcl_convert --> fastqc[eggd_fastqc]
    sentieon_bwa --> chr_prefix

    %% CNVs
    chr_prefix --> fgbio --> amber
    chr_prefix --> cobalt
    chr_prefix --> sage
    chr_prefix --> cnvkit_batch[cnvkit-batch]
    sage --> purple
    amber --> purple
    cobalt --> purple
    purple --> cnv_chr_strip
    cnvkit_batch --> cnv_chr_strip
    purple --> purple_plotter
    cnvkit_batch --> purple_plotter
    msisensorpro --> purple_plotter
    cnvkit_batch --> generate_workbook
    cnv_chr_strip --> generate_workbook
    purple_plotter --> generate_workbook

    %% TMB and MSI
    chr_prefix --> msisensorpro
    msisensorpro --> tmb_msi_combiner
    sentieon_bwa --> pytmb
    vep --> pytmb
    pytmb --> tmb_msi_combiner
    tmb_msi_combiner --> generate_workbook

    %% Main workflow - SNVs and QC
    sentieon_bwa --> sentieon_tnbam
    sentieon_tnbam --> vcf_norm --> vep --> generate_workbook
    sentieon_tnbam --> sompy --> multiqc
    sentieon_tnbam --> picard
    sentieon_bwa --> picard --> multiqc
    sentieon_bwa --> verifybamid --> multiqc
    sentieon_bwa --> sex_check --> multiqc
    sentieon_bwa --> flagstat --> multiqc
    sentieon_bwa --> mosdepth --> athena
    fastqc --> multiqc

    %% Contamination screen
    vep --> contamination_screen[eggd_contamination-screen]
    verifybamid --> contamination_screen
    samplesheet --> contamination_screen

    %% Colour coding
    class sentieon_tnbam,vcf_norm,vep,sompy,picard,verifybamid,sex_check,flagstat,mosdepth,athena main;
    class fgbio,sage,amber,cobalt,purple,cnvkit_batch,cnv_chr_strip,purple_plotter cnv;
    class pytmb,msisensorpro,tmb_msi_combiner msi;

    classDef main fill:#4f81bd,stroke:#2f5597,color:#fff;
    classDef cnv fill:#9b59b6,stroke:#6c3483,color:#fff;
    classDef msi fill:#27ae60,stroke:#1e8449,color:#fff;
```

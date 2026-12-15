# Olá, eu sou o Murilo 👋

Biólogo e bioinformata em formação, com foco em **genômica médica**: análise de variantes germinativas e somáticas, do sequenciamento ao laudo. Pós-graduando em **Bioinformática Aplicada à Genômica Médica** no Hospital Israelita Albert Einstein (2026).

## Projetos

| Projeto | O que faz | Principais ferramentas |
|---|---|---|
| [**pipeline-variantes-somaticas**](https://github.com/murilotadeutts/pipeline-variantes-somaticas) | Pares tumor/normal de neoplasias mieloides: chamada, anotação e interpretação clínica (caso KIT D816V, Tier I-A) | GATK Mutect2, VEP-rs, Ensembl, ClinVar, CIViC |
| [**pipeline-germinativo**](https://github.com/murilotadeutts/pipeline-germinativo) | Do FASTQ ao laudo num caso de microcefalia: alinhamento, chamada, controle de qualidade e priorização de exoma (heterozigose composta no *ASPM*) | BWA-MEM, bcftools, snpEff, FastQC, pandas |
| [**priorizacao-variantes-somaticas**](https://github.com/murilotadeutts/priorizacao-variantes-somaticas) | Ferramenta em Python, com testes, que leva exomas tumor/normal anotados a uma lista curta em Tiers de revisão | Python, pandas, pytest |

## O que eu sei fazer

- **Pipelines NGS:** FASTQ → BAM → VCF, controle de qualidade (FastQC, flagstat, cobertura, Ti/Tv), read groups, BED e intervalos
- **Chamada de variantes:** bcftools (germinativo), GATK Mutect2 tumor/normal com contaminação e FilterMutectCalls (somático)
- **Anotação:** VEP / VEP-rs (campo CSQ, MANE Select, HGVS), snpEff/SnpSift, ANNOVAR
- **Interpretação:** gnomAD, ABraOM, ClinVar, CIViC, COSMIC, OncoKB, OMIM, PanelApp; ACMG/AMP 2015, ClinGen/CGC/VICC 2022, AMP/ASCO/CAP 2017; achados secundários ACMG SF
- **Programação:** Python (pandas), Bash, Git, Google Colab; IGV para revisão de leituras

## Uma lição de cada pipeline

- **Somático:** uma variante filtrada não é automaticamente falsa — as duas drivers de um paciente vieram reprovadas pelo chamador e só apareceram no resgate.
- **Germinativo:** cobertura baixa é pouca informação, não informação errada — um corte de profundidade isolado derrubou a variante que explicava o caso.

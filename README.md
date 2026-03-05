# Awesome AI × Biology [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, models, datasets, and resources for anyone building at the intersection of AI and biology.

Whether you're a product leader evaluating the space, a developer building health-tech tools, or a researcher applying ML to biological problems — this list is for you.

Maintained by [Harsha Kalidindi](https://github.com/harsha-health) — building AI tools for healthcare and biology.

**Star this repo** to bookmark it — I add new resources weekly.

---

## Contents

- [Foundation Models for Biology](#foundation-models-for-biology)
- [AI for Genomics](#ai-for-genomics)
- [AI for Drug Discovery](#ai-for-drug-discovery)
- [AI for Protein Science](#ai-for-protein-science)
- [Clinical AI & Decision Support](#clinical-ai--decision-support)
- [AI Agents for Healthcare](#ai-agents-for-healthcare)
- [Pharmacogenomics](#pharmacogenomics)
- [Microbiome & AI](#microbiome--ai)
- [Longevity & Aging](#longevity--aging)
- [Medical Imaging & Diagnostics](#medical-imaging--diagnostics)
- [Wearables & Biomarkers](#wearables--biomarkers)
- [Synthetic Biology & AI](#synthetic-biology--ai)
- [Bioinformatics Tools](#bioinformatics-tools)
- [Datasets](#datasets)
- [Courses & Learning](#courses--learning)
- [Newsletters & Blogs](#newsletters--blogs)
- [Related Awesome Lists](#related-awesome-lists)

---

## Foundation Models for Biology

*Large-scale AI models trained on biological data — the "GPTs" of biology.*

- [Evo 2](https://github.com/ArcInstitute/evo2) — 7B parameter DNA foundation model trained on 9.3 trillion nucleotides from 128K+ genomes across all domains of life. Arc Institute + NVIDIA.
- [ESM-2 / ESMFold](https://github.com/facebookresearch/esm) — Meta's protein language models. ESM-2 predicts protein structure from sequence without MSAs; ESMFold generates 3D structures end-to-end.
- [AlphaFold 2](https://github.com/google-deepmind/alphafold) — DeepMind's Nobel Prize-winning protein structure prediction model. Open source, predicts structures with atomic accuracy.
- [OpenFold](https://github.com/aqlaboratory/openfold) — Fully open-source PyTorch reimplementation of AlphaFold 2 with training code and data. Apache 2.0 licensed.
- [AlphaGenome](https://deepmind.google/blog/alphagenome-ai-for-better-understanding-the-genome/) — DeepMind's DNA sequence model for predicting how variants impact gene regulation. Available via API.
- [Nucleotide Transformer](https://github.com/instadeepai/nucleotide-transformer) — InstaDeep's genomic language models including AgroNT (plant genomics), SegmentNT (genome segmentation), and ChatNT (conversational genomics).
- [NVIDIA BioNeMo](https://github.com/NVIDIA/bionemo-framework) — Open-source framework for training and fine-tuning biomolecular AI models. Includes ESM-2, MolMIM, Geneformer recipes.
- [Geneformer](https://huggingface.co/ctheodoris/Geneformer) — Transformer model pre-trained on ~30M single-cell transcriptomes for context-specific gene network analysis.

## AI for Genomics

*AI tools for genomic analysis, variant calling, and interpretation.*

- [Google DeepVariant](https://github.com/google/deepvariant) — Deep learning variant caller that reframes variant calling as image classification. Often outperforms statistical methods.
- [NVIDIA Parabricks](https://www.nvidia.com/en-us/healthcare/genomics/) — GPU-accelerated genomics toolkit. 135x faster whole-genome analysis vs CPU; drop-in replacement for BWA, GATK, etc.
- [Enformer](https://github.com/google-deepmind/deepmind-research/tree/master/enformer) — Predicts gene expression from DNA sequence, capturing long-range genomic interactions up to 100kb.
- [SpliceAI](https://github.com/Illumina/SpliceAI) — Deep learning tool by Illumina that predicts splicing alterations from DNA sequence. Used in clinical variant interpretation.
- [BigRNA](https://www.deepgenomics.com/AI-Platform/) — Deep Genomics' proprietary foundation model for RNA biology and therapeutic design across multiple modalities.
- [Kipoi](https://github.com/kipoi/kipoi) — Repository of ready-to-use trained genomics models with a standardized API for variant effect prediction.

## AI for Drug Discovery

*ML models and platforms accelerating drug design, molecular screening, and repurposing.*

- [DeepChem](https://github.com/deepchem/deepchem) — Open-source Python library democratizing deep learning for drug discovery, materials science, and biology. 5k+ stars.
- [Therapeutics Data Commons (TDC)](https://github.com/mims-harvard/TDC) — Harvard's multimodal foundation for therapeutic science — benchmarks, datasets, and tasks for drug discovery ML.
- [RDKit](https://github.com/rdkit/rdkit) — The standard open-source cheminformatics toolkit. Essential for molecular fingerprints, descriptors, and substructure searching.
- [Ersilia Model Hub](https://github.com/ersilia-os/ersilia) — Open-source hub of AI/ML models for drug discovery, focused on infectious diseases in low-resource settings.
- [ADMET-AI](https://github.com/swansonk14/admet_ai) — ML platform for evaluating ADMET properties of large chemical libraries. Stanford-developed.
- [DrugPipe](https://github.com/HySonLab/DrugPipe) — Generative AI-assisted virtual screening pipeline for drug repurposing without prior structural knowledge.
- [ML for Drug Discovery Resources](https://github.com/PatWalters/resources_2025) — Pat Walters' comprehensive collection of ML drug discovery tools, tutorials, papers, and datasets. Updated annually.
- [TeachOpenCADD](https://github.com/volkamerlab/teachopencadd) — Tutorials teaching Computer-Aided Drug Design concepts using open-source tools. Great for learning the space.

## AI for Protein Science

*Protein structure prediction, design, and engineering with AI.*

- [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk/) — 200M+ protein structure predictions freely available. DeepMind + EMBL-EBI.
- [RFdiffusion](https://github.com/RosettaCommons/RFdiffusion) — Diffusion model for protein design from the Baker Lab. Generates novel protein structures and binders.
- [ProteinMPNN](https://github.com/dauparas/ProteinMPNN) — Message passing neural network for protein sequence design given a backbone structure. Baker Lab.
- [ColabFold](https://github.com/sokrypton/ColabFold) — Fast protein structure prediction using AlphaFold2 and MMseqs2 on Google Colab. No GPU setup required.
- [Boltz-1](https://github.com/jwohlwend/boltz) — Open-source model for predicting biomolecular structures including proteins, RNA, DNA, and small molecules.
- [Awesome Protein Design Software](https://github.com/pansapiens/awesome-protein-design-software) — Comprehensive list of protein structure prediction and design tools.

## Clinical AI & Decision Support

*AI systems supporting clinical workflows, diagnosis, and treatment planning.*

- [MedPaLM / Med-Gemini](https://health.google/) — Google's medical AI models achieving expert-level performance on medical QA benchmarks.
- [ClinicalBERT](https://github.com/kexinhuang12345/ClinicalBERT) — BERT model pre-trained on clinical notes from MIMIC-III for clinical NLP tasks.
- [AHRQ CDS Authoring Tool](https://github.com/AHRQ-CDS/AHRQ-CDS-Connect-Authoring-Tool) — Open-source clinical decision support authoring tool using FHIR and CQL standards.
- [Health-LLM](https://github.com/google-research/health-llm) — Google Research's exploration of LLMs for personal health insights from wearable sensor data.
- [Glass Health](https://glass.health/) — AI-powered clinical decision support generating differential diagnoses and treatment plans from clinical descriptions.
- [AgentClinic](https://agentclinic.github.io/) — Multimodal benchmark evaluating LLMs as agents in simulated clinical environments for diagnosis.

## AI Agents for Healthcare

*Agentic AI systems for autonomous clinical tasks, multi-step reasoning, and tool use in healthcare.*

- [Awesome AI Agents for Healthcare](https://github.com/AgenticHealthAI/Awesome-AI-Agents-for-Healthcare) — Comprehensive survey and paper list covering agentic AI across all healthcare domains.
- [Agentic Healthcare AI](https://github.com/amitpuri/agentic-healthcare-ai) — Demo solution with specialized medical AI agents (PCP, cardiologist, pharmacist) using FHIR integration.
- [Multi-Agent Medical Assistant](https://github.com/souvikmajumder26/Multi-Agent-Medical-Assistant) — Multi-agent system with RAG, hybrid search, and confidence-based routing for medical diagnosis.
- [MedAgentGym](https://github.com/gersteinlab/MedAgentGym) — ICLR 2026 benchmark for training LLM agents for code-based medical reasoning at scale.
- [Longevity Genie](https://github.com/longevity-genie) — LLM agents for longevity research with integrations to OpenGenes, SynergyAge, and other biological databases.

## Pharmacogenomics

*AI applied to drug-gene interactions, PGx testing, and personalized prescribing.*

- [CPIC Guidelines](https://cpicpgx.org/) — Clinical Pharmacogenetics Implementation Consortium. Gold-standard gene-drug interaction guidelines.
- [PharmGKB](https://www.pharmgkb.org/) — Knowledge base for pharmacogenomic relationships — gene-drug-disease associations, dosing guidelines, and drug labels.
- [PharmCAT](https://github.com/PharmGKB/PharmCAT) — Pharmacogenomics Clinical Annotation Tool. Extracts PGx genotypes from VCF files and generates CPIC-based reports.
- [Stargazer](https://github.com/sbslee/pypgx) — Python package for PGx genotyping from next-generation sequencing data. Supports CYP2D6 and other pharmacogenes.
- [PyPGx](https://github.com/sbslee/pypgx) — Python package for pharmacogenomics research — genotyping, phenotype prediction, and allele calling from NGS data.
- [Open PGx](https://www.openpgx.com/) — Open-source pharmacogenomics platform aiming to make PGx interpretation accessible.

## Microbiome & AI

*ML approaches to microbiome analysis, gut health, and microbial therapeutics.*

- [QIIME 2](https://github.com/qiime2/qiime2) — The most widely used open-source platform for microbiome bioinformatics. Plugin-based, reproducible analysis.
- [miaverse](https://microbiome.github.io/) — R/Bioconductor ecosystem for microbiome data science. Multi-assay integration and analysis.
- [MetaPhlAn](https://github.com/biobakery/MetaPhlAn) — Tool for profiling microbial communities from metagenomic sequencing data at species level.
- [HUMAnN](https://github.com/biobakery/humann) — Profiles microbial metabolic pathways and gene families from metagenomic/metatranscriptomic data.
- [Microbiome Age Prediction](https://github.com/shihuang047/age-prediction) — ML models predicting chronological age from skin, oral, and gut microbiomes. Knight Lab.
- [Kraken2](https://github.com/DerrickWood/kraken2) — Ultra-fast taxonomic classification of metagenomic sequences using exact k-mer matches.

## Longevity & Aging

*AI tools for biological age estimation, healthspan optimization, and aging research.*

- [BioAge R Package](https://github.com/dayoonkwon/BioAge) — Calculate biological age using multiple algorithms (KDM, PhenoAge, Homeostatic Dysregulation) from blood biomarkers.
- [Aging Clock Papers & Resources](https://github.com/mdozmorov/Aging_clock) — Comprehensive collection of epigenetic clock papers, tools, databases, and methods.
- [ClockBase](https://clockbase.org/) — Biological age predictor combining 11 aging clock models. 300,000+ samples reprocessed from GEO datasets.
- [ComputAge](https://github.com/ComputationalAgingLab/ComputAge) — Library for full-stack aging clock design and benchmarking from Skoltech's Computational Aging Lab.
- [XAI-AGE](https://github.com/Paureel/XAI-AGE) — Explainable deep learning model for biological age prediction. Identifies differentially activated pathways.
- [Open Genes Database](https://open-genes.com/) — Comprehensive database of 2000+ human genes associated with aging and longevity.
- [LongevityTools](https://github.com/tgirke/longevityTools) — R package from the NIA-funded Longevity Genomics project for aging research analysis.

## Medical Imaging & Diagnostics

*Deep learning for radiology, pathology, dermatology, and point-of-care diagnostics.*

- [MONAI](https://github.com/Project-MONAI/MONAI) — PyTorch-based open-source framework for deep learning in healthcare imaging. Industry standard. NVIDIA + NIH + King's College.
- [MONAI Label](https://github.com/Project-MONAI/MONAILabel) — AI-assisted annotation tool for medical images. Integrates with 3D Slicer and OHIF viewer.
- [TorchXRayVision](https://github.com/mlmed/torchxrayvision) — PyTorch library for chest X-ray analysis with pre-trained models across multiple datasets.
- [nnU-Net](https://github.com/MIC-DKFZ/nnUNet) — Self-configuring method for biomedical image segmentation. State-of-the-art across many medical segmentation tasks.
- [Medical Imaging Datasets](https://github.com/m-aryayi/Medical-Imaging-Datasets) — Curated list of publicly available medical imaging datasets organized by modality and anatomy.
- [Awesome Healthcare AI](https://github.com/medtorch/awesome-healthcare-ai) — Curated list of open-source healthcare AI tools, algorithms, datasets, and papers.

## Wearables & Biomarkers

*AI for continuous health monitoring, wearable data analysis, and digital biomarkers.*

- [WFDB Python](https://github.com/MIT-LCP/wfdb-python) — MIT Lab for Computational Physiology's toolbox for reading, writing, and processing wearable/physiological signals.
- [HeartPy](https://github.com/paulvangentcom/heartrate_analysis_python) — Python toolkit for heart rate analysis from PPG and ECG signals. Noise-resistant peak detection.
- [NeuroKit2](https://github.com/neuropsychology/NeuroKit) — Python toolbox for neurophysiological signal processing — ECG, EDA, EMG, EEG, PPG, and RSP analysis.
- [Apple HealthKit Data Analysis](https://github.com/Taehyeon-Kim/apple-health-data-analysis) — Tools for analyzing exported Apple Health data including activity, heart rate, and sleep.
- [Awesome Wearable AI](https://github.com/rstones/awesome-wearable-ai) — Curated list of papers on wearable and on-body AI computing.

## Synthetic Biology & AI

*AI-guided design of biological systems, metabolic engineering, and biosynthesis.*

- [iGEM Registry](https://parts.igem.org/) — Open repository of standard biological parts for synthetic biology. 20,000+ parts cataloged.
- [SynBioHub](https://synbiohub.org/) — Repository for synthetic biology designs. SBOL-compatible, supports sharing and collaboration.
- [Benchling](https://www.benchling.com/) — Cloud-based platform for life science R&D — sequence design, CRISPR, molecular biology workflows. Free academic tier.
- [CRISPR-ML](https://github.com/microsoft/CRISPR-ML) — Microsoft's ML tools for predicting CRISPR guide RNA efficiency and off-target effects.
- [Genome Compiler](https://github.com/Edinburgh-Genome-Foundry) — Edinburgh Genome Foundry's open-source tools for DNA assembly design and optimization.

## Bioinformatics Tools

*General-purpose bioinformatics tools enhanced with AI/ML.*

- [Biopython](https://github.com/biopython/biopython) — The foundational Python library for computational biology — sequence analysis, structure parsing, phylogenetics.
- [Nextflow](https://github.com/nextflow-io/nextflow) — Workflow orchestration for scalable, reproducible bioinformatics pipelines. Industry standard for genomics.
- [nf-core](https://github.com/nf-core) — Community-curated Nextflow pipelines for bioinformatics — RNA-seq, variant calling, metagenomics, and more.
- [Scanpy](https://github.com/scverse/scanpy) — Python toolkit for single-cell RNA-seq analysis. Part of the scverse ecosystem.
- [MultiQC](https://github.com/MultiQC/MultiQC) — Aggregate QC results from bioinformatics analyses into a single report. Supports 100+ tools.
- [Samtools](https://github.com/samtools/samtools) — Essential utilities for reading, writing, and manipulating SAM/BAM/CRAM sequence alignment files.

## Datasets

*Open datasets for AI-biology projects.*

| Dataset | Domain | Description |
|---------|--------|-------------|
| [MIMIC-IV](https://physionet.org/content/mimiciv/) | Clinical | De-identified EHR data from 300K+ ICU patients at Beth Israel Deaconess. The gold standard for clinical ML. |
| [MIMIC-CXR](https://physionet.org/content/mimic-cxr/) | Imaging | 377K chest X-ray images with free-text radiology reports from 65K patients. |
| [PhysioNet](https://physionet.org/) | Multi | Research resource with 100+ datasets for complex physiological signals. |
| [UK Biobank](https://www.ukbiobank.ac.uk/) | Multi-omics | 500K participants with genomics, imaging, EHR, and lifestyle data. Requires approved access. |
| [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/) | Genomics | Public archive of variant-disease relationships with clinical significance classifications. |
| [gnomAD](https://gnomad.broadinstitute.org/) | Genomics | Genome aggregation database — allele frequencies from 800K+ individuals across diverse populations. |
| [PharmGKB](https://www.pharmgkb.org/) | PGx | Pharmacogenomics knowledge base — gene-drug-disease associations and dosing guidelines. |
| [Human Microbiome Project](https://hmpdacc.org/) | Microbiome | Reference genomes, metagenomic data, and protocols from 300+ human subjects across 5 body sites. |
| [Open Genes](https://open-genes.com/) | Longevity | 2000+ genes associated with aging and longevity, with experimental evidence. |
| [PDB (Protein Data Bank)](https://www.rcsb.org/) | Protein | 200K+ experimentally determined 3D structures of proteins, nucleic acids, and complex assemblies. |
| [ChEMBL](https://www.ebi.ac.uk/chembl/) | Drug Discovery | Bioactivity data for 2.4M+ compounds. Essential for drug discovery ML. |
| [GEO (Gene Expression Omnibus)](https://www.ncbi.nlm.nih.gov/geo/) | Transcriptomics | Functional genomics data repository — microarray, NGS, and other high-throughput data. |

## Courses & Learning

*Free and paid courses for learning AI applied to biology and healthcare.*

- [AI for Medicine Specialization](https://www.coursera.org/specializations/ai-for-medicine) — Coursera (deeplearning.ai). Covers AI for diagnosis, prognosis, and treatment.
- [Deep Learning Specialization](https://www.coursera.org/specializations/deep-learning) — Andrew Ng's foundational deep learning course. Essential prerequisite for bio-AI work.
- [Computational Biology of Aging](https://github.com/ComputationalAgingLab/computational_aging_course) — Free online course from Skoltech on computational approaches to aging biology.
- [MIT Computational Biology](https://ocw.mit.edu/courses/6-047-computational-biology-fall-2015/) — MIT OCW course covering algorithms for genomics, evolution, and regulatory biology.
- [Protein Language Models - Getting Started](https://elisagdelope.rbind.io/post/plms/) — Excellent practical guide to ESM-2, AlphaFold, and protein language models.
- [DeepChem Tutorial](https://deepchem.io/tutorials/) — Hands-on tutorials for ML in drug discovery, genomics, and molecular design.
- [TeachOpenCADD](https://github.com/volkamerlab/teachopencadd) — Open-source Jupyter notebooks teaching computational drug design concepts.

## Newsletters & Blogs

*Worth following for staying current at the AI × biology intersection.*

- [Practical Cheminformatics](https://practicalcheminformatics.blogspot.com/) — Pat Walters' blog on cheminformatics and ML for drug discovery.
- [Charlie's AI Drug Discovery Substack](https://charlieh.substack.com/) — Charlie Harris on AI applications in drug discovery.
- [Reverie Labs Blog](https://www.reverielabs.com/blog) — ML-driven drug discovery insights.
- [Lowe's In the Pipeline](https://www.science.org/blogs/pipeline) — Derek Lowe's legendary commentary on drug discovery and pharma industry.
- [Nature AI in Genomics Collection](https://www.nature.com/collections/aidiiihjii) — Curated research from Nature journals on AI applications in genomics.
- [The DigitalBio Brief](https://www.linkedin.com/newsletters/the-digitalbio-brief-7314701355879657473/) — 5-min reads simplifying health & bio. *(That's me)*
- [Between Cells and Care](https://betweencellsandcare.substack.com/) — Deep dives on AI × biology × care delivery. *(Also me)*

## Related Awesome Lists

- [Awesome Healthcare AI](https://github.com/medtorch/awesome-healthcare-ai) — Open-source healthcare tools, algorithms, datasets, and papers.
- [Awesome AI Agents for Healthcare](https://github.com/AgenticHealthAI/Awesome-AI-Agents-for-Healthcare) — Survey and paper list on agentic AI in healthcare.
- [Awesome Protein Design Software](https://github.com/pansapiens/awesome-protein-design-software) — Protein structure prediction and design tools.
- [ML for Drug Discovery Resources](https://github.com/PatWalters/resources_2025) — Comprehensive drug discovery ML toolkit.
- [Awesome AI for Science](https://github.com/ai-boost/awesome-ai-for-science) — AI tools across physics, chemistry, biology, and materials science.
- [Folding Tools](https://github.com/biolists/folding_tools) — Collection of protein folding tools building on AlphaFold 2 and protein language models.

---

## Contributing

Found a resource that belongs here? PRs are welcome.

**Guidelines:**
- One resource per line: `[Name](link) — One-line description.`
- Must be actively maintained (last update within 12 months) or be a foundational resource
- Must be relevant to AI applied to biology, health, or life sciences
- No paywalled resources without a free tier or open alternative
- Please include the category where your resource fits

**Not sure if something fits?** Open an issue — I'm happy to discuss.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This list is released under CC0. Use it however you want.

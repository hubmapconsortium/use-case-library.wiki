# Purpose
Personas are representations of users whose goals and characteristics represent the needs of a larger group of users. Their purpose is to allow a development team to understand their target user groups and create a product that satisfies user needs. 

# Persona Development Process
Current HuBMAP personas were developed using past work related to general user research including: user interviews focusing on persona development, workshops and other related works. 

## Past Work
Personas were originally stored in the discussions section of the [portal-ui github repo](https://github.com/hubmapconsortium/portal-ui/discussions/categories/personas). They are now located here as there was a need to create a separate repo to track HuBMAP use cases. HuBMAP-related work and other works that helped shape our personas includes:
* [IU Persona Development](https://docs.google.com/document/d/1-nqvO81TQOO0Pod0SW1KMCd4i72IaW0EaGcQ3c4KxSc/edit#heading=h.rux5r4fr03tu)
* [HuBMAP 2022 Kick-Off Meeting Breakout Session](https://docs.google.com/presentation/d/16Yrs1G--MMXXR_J_3enxJY89kixlCXJ5/edit#slide=id.p3)
* [NIH Common Fund Data Ecosystem (CFDE)](https://github.com/nih-cfde/use-case-library-build/tree/latest/library)
* [Kidney Precision Medicine Project (KPMP)](https://www.kpmp.org/software-development)

# HuBMAP Personas
## Experimental Biologist
### Description
Uses data to conduct physical experiments on a specific tissue type.

### Assumptions
* Does not necessarily have the computational analysis skills as a computational biologist.
* Could also be a computational biologist. 

### Needs/Wants
* Need to easily find normal tissue or cellular data to compare against local samples.
* Need to easily download data for use in local tools for analysis or to use HuBMAP’s analysis tools.
* Need to work with the data to generate hypotheses for scientific research to meet grant requirements or for publication.
* Need 3D models and 2D samples to understand cellular level interactions.
* Need to be able to enable/disable technologies used on samples to see cell interactions and structures.


## Computational Biologist
### Description
Uses data to conduct computational analysis.

### Assumptions
* Does have computational analysis skills (e.g. Python, Matlab, R, etc.)

### Needs/Wants
* Need to easily find normal tissue or cellular data to compare against local samples.
* Need to easily download data for use in local tools for analysis or to use HuBMAP’s analysis tools.
* Need to work with the data to generate hypotheses for scientific research to meet grant requirements or for publication.
* Need 3D models and 2D samples to understand cellular level interactions.
* Need to be able to enable/disable technologies used on samples to see cell interactions and structures.

## Clinical Researcher
### Description
Uses data to understand the context of their system speciality and to validate patient diagnosis and/or treatments. This user understands biology, and is comfortable with point and click interfaces. However, they do not understand command line or know any programming languages [NIH-CFDE].  

### Needs/Wants
* Need to use healthy data as a baseline for clinical research/diagnosis so they need to understand the molecular and related clinical information at a glance, with references to any established databases. (e.g. NCBI Gene, UniProt)
* Need to interact with the data using a web browser/spreadsheets and expect data to be in a human-readable format.
* May need to turn human-readable formatted data into a format that can be used by data scientists collaborators/colleagues.
* Need to understand the quality assurance of the data presented. May use this data to validate a clinical conclusion/diagnosis. 

## Data Contributor
### Description
Provides others with high-quality standards based data.and ensures data meets standards for sharing with others.

### Needs/Wants
* Need to submit data and get it easily implemented into the ontology/CCF.
* Need to submit data and get it easily placed on a representative organ so that its location mirrors where the sample came from.
* Need to have standards for metadata and file format for submitting data; as well as helping to shape standards and to enforce them at the data generation level.
* Need to be able to download data sets from site and use in local tools for validation of process.

## Educator
### Description
Uses data with the goal of teaching or presenting data. While this role can span the other personas, its primary focus is on gathering content for teaching purposes.

### Needs/Wants
* Need to have access to high-quality data for learning about the human body from systems down to subcellular level, both through visuals and metadata.
* Need to have access to high-quality data in order to run experiments, in some cases ones that would not be possible without access to the data because there is no other reliable source, i.e., they do not have ready access compared to other users.
* Need access to the data for the purpose of demonstration or as a reference.

## Student
### Description
Uses data for learning about molecular or cellular information of a specific tissue type on a more general/broader perspective. Primary focus is not for research purposes, but for understanding more about a certain tissue. Could be using data for presentation purposes. 

### Needs/Wants
* Need to have access to high-quality data for learning about the human body from systems down to subcellular level, both through visuals and metadata.
* Need to have access to high-quality data in order to run experiments, in some cases ones that would not be possible without access to the data because there is no other reliable source, i.e., they do not have ready access compared to other users.
* Need access to the data for the purpose of demonstration or as a reference.

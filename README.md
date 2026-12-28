# Toward Semantic Publishing in Non-Invasive Brain Stimulation (ORKG / rTMS)

Data preparation scripts, import documentation, and curated datasets accompanying our peer-reviewed co-first-author paper in **Springer LNCS (*ICADL 2023*)**:

> **Anil S\*, D'Souza J\* (2023, co-first author).** Toward Semantic Publishing in Non-invasive Brain Stimulation: A Comprehensive Analysis of rTMS Studies. In: *ICADL 2023*, Lecture Notes in Computer Science, vol. 14458, Springer. https://doi.org/10.1007/978-981-99-8088-8_12

## Highlights

- **15-Property FAIR Semantic Template:** Implemented the 15-property non-invasive brain stimulation reporting schema (from Turi et al.) as a reusable Open Research Knowledge Graph (ORKG) template (`P78000`–`P78015`) using RDF/SPARQL standards.
- **600+ Structured rTMS Studies (1999–2020):** Prepared and imported over 600 repetitive transcranial magnetic stimulation studies into structured, machine-readable ORKG knowledge-graph records.
- **Metadata Heterogeneity Analysis:** Exposed systematic naming inconsistencies across coil and stimulator labels in the published literature, motivating standardised semantic publishing practices.

## Repository Contents

- `orkg_process.ipynb` — data cleaning and ORKG import preparation notebook
- `steps-to-import-data-in-orkg_new.txt` — ORKG predicate IDs (`P78000`–`P78015`), resource definitions, and CSV import instructions
- `rTMS_data_for_import*.csv` — partitioned tabular datasets formatted for ORKG ingestion

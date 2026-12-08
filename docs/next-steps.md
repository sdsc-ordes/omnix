## Recommended Next Steps

### 1. Define a minimal data model to represent a PDX

As a first step, we recommend agreeing on a minimal data model to represent the
essential information defining a Patient-Derived Xenograft (PDX). To follow best
research standards, we recommend adopting the published minimal data model for
[Patient-Derived Xenograft (PDX-MI)](https://doi.org/10.1158/0008-5472.CAN-17-0582)
by Meehan et al. in the November 2017 issue of Cancer Research. This standard
serves as the core data model for the [PDCM Finder](https://CancerModels.org),
an actively maintained global catalog co-developed by EMBL-EBI and The Jackson
Laboratory.  
While this alignment is not mandatory, it is strongly encouraged to enhance FAIR
principles (Findability, Accessibility, Interoperability, and Reusability) and
facilitate public data sharing and comparability with other PDX models.

Below is a structured breakdown of the essential fields and categories of this
PDX data model.

---

| **Module**                  | **Field**                                      | **Recommendation** | **Example/Standardized Entry or Choice**                                                                     |
| --------------------------- | ---------------------------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------ |
| **Clinical/Patient**        | Submitter patient ID                           | Essential          | PAT-123                                                                                                      |
|                             | Gender                                         | Essential          | Female, Male, Other                                                                                          |
|                             | Age                                            | Essential          | 30–35 (binned in 5-year age groups)                                                                          |
|                             | Diagnosis                                      | Essential          | Invasive breast cancer, Metastatic lung cancer, etc. (using standardized tumor type terminology)             |
|                             | Consent to share data                          | Essential          | Yes, No, Available to academic centers only                                                                  |
| **Clinical/Tumor**          | Submitter tumor ID                             | Essential          | TUM-123                                                                                                      |
|                             | Primary tumor tissue of origin                 | Essential          | Breast                                                                                                       |
|                             | Primary, metastasis, recurrence                | Essential          | Metastasis, Primary                                                                                          |
|                             | Specimen tumor tissue                          | Essential          | Liver, Brain, Bone, etc.                                                                                     |
|                             | Tissue histology                               | Essential          | Invasive ductal carcinoma, Adenocarcinoma, Squamous cell carcinoma, etc.                                     |
|                             | Tumor grade; classification                    | Essential          | Grade 3, Grade 2; Elston                                                                                     |
|                             | Disease stage; classification                  | Essential          | T3N2M1 (TNM) (or N/A for blood cancers or non-applicable cases)                                              |
|                             | Specific markers (diagnostic linked); platform | Essential          | ER+, PR+, HER2+ (IHC), BRCA1-mutant; NGS, etc. (using standardized marker names and platforms like IHC, NGS) |
|                             | Is tumor from untreated patient?               | Essential          | Yes, No                                                                                                      |
| **Model Creation**          | Submitter PDX ID                               | Essential          | PDX#123                                                                                                      |
|                             | Mouse strain (and source)                      | Essential          | NOD.Cg-_Prkdc_<sup>_scid_</sup>_Il2rg_<sup>_tm1Wjl_</sup>/SzJ, The Jackson Laboratory                        |
|                             | Strain immune system humanized?                | Essential          | Yes, No                                                                                                      |
|                             | Type of humanization                           | Essential          | CD34+ hematopoietic stem cell-engrafted, PBMC, Thymus, Thymus-fetal liver, iPSC, Other                       |
|                             | Tumor preparation                              | Essential          | Tumor solid, Cell suspension, Ascites                                                                        |
|                             | Injection type and site                        | Essential          | Subcutaneous; right flank                                                                                    |
| **Model Quality Assurance** | Tumor characterization technology              | Essential          | Histology, IHC                                                                                               |
|                             | Tumor confirmed not to be of mouse/EBV origin  | Essential          | Yes, No (specify test, e.g., Negative for murine CD45)                                                       |
|                             | Passage QA performed                           | Essential          | Passage P4                                                                                                   |

### 2. Standardize Metadata Entry in SLIMS

One of the key challenges revealed by the OMNIX PoC is the lack of
standardization of the PDX-related data fields in SLIMS. This makes it difficult
to aggregate, search, and display data accurately in a public-facing interface.

Thus, as next step to enable machine-readable and reproducible PDX model
sharing, we recommend standardizing the entry of data directly in SLIMS. This
ensures that all required information can be fetched and gathered
systematically, avoiding inconsistencies and manual errors. As it already
contains most of the fields required for the PDX data model, SLIMS is the best
candidate to serve as the primary tool for data entry.

#### Suggested Approach

1. **Standardize SLIMS Data Entries**:
   - Work with the SLIMS team to implement standardized dropdown menus,
     controlled vocabularies, or structured entry fields for critical metadata.
     This reduces the need for manual text input and ensures uniformity in data
     representation.
   - Request guidance on how to map existing data entries to standardized codes
     or terms. This could be done by a follow-up collaboration with the SDSC or
     by requesting support from the EPFL IT4Research. The idea would be to
     develop an AI-assisted metadata annotation tool to streamline the
     transformation of existing data entries into standardized formats.

2. **Use Exact Terms from Reference Vocabularies**: To avoid discrepancies like
   `estradiol`, `17beta-Estradiol`, or `E2`, we recommend using standardized
   terms for treatments and cancer-related metadata. This would enhance
   interoperability with other datasets and improves comparability across
   studies.
   - Example:
     - **Treatments**: [ChEMBL](https://www.ebi.ac.uk/chembl/) or
       [NCIt](https://evsexplore.semantics.cancer.gov/evsexplore/welcome).
     - **Diagnosis**:
       [NCIt](https://evsexplore.semantics.cancer.gov/evsexplore/welcome) or
       SNOMED CT
     - **Tumor Type**:
       [NCIt](https://evsexplore.semantics.cancer.gov/evsexplore/welcome) or
       [OncoTree](https://oncotree.mskcc.org/?version=oncotree_latest_stable&field=NAME)
       (e.g., Invasive Breast Carcinoma, Invasive Ductal Carcinoma).
     - **Tumor Grade**: reference the grading system if possible
     - **Disease Stage**: reference the staging system if possible

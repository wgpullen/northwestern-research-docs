# Feinberg Publications - Publication Format Specifications

## Overview

Standard formats and conventions for Northwestern University Feinberg School of Medicine publication data.

## Faculty Name Formats

### Northwestern Faculty (Bold)
**Format**: Last Name + Initials (no periods)
**Examples**:
- Ostrominski JW
- Shah SJ
- Khan SA
- Bailey SC

**Pattern**: `[A-Z][a-z]+ [A-Z]{1,3}`

### External Authors (Not Bold)
**Format**: Last Name + Initials or Full Name
**Examples**:
- Lu H
- Claggett BL
- Desai AS

## Publication Title Formats

### Standard Format
- **Case**: Sentence case or Title Case
- **Length**: 20-200 characters typical
- **Punctuation**: Period at end (usually)
- **Special Characters**: Allowed (Greek letters, symbols)

### Examples
```
Interplay Between Heart Failure Events, New-Onset Diabetes, and Finerenone in Heart Failure With Mildly Reduced or Preserved Ejection Fraction.

Characterization of the gut microbiota in patients with stage III colorectal cancer: A case-control study.

Control analysis of deep brain stimulation and optogenetics for Alzheimer's disease under the computational cortex model.
```

## Journal Name Formats

### Full Names
- Diabetes Care
- Circulation
- Journal of Cell Biology
- Emerging Microbes and Infections

### Abbreviated Names
- J Virol Methods
- Cogn Neurodyn
- Neural Regen Res
- Spectrochim Acta A Mol Biomol Spectrosc

### Format Rules
- **Italicized**: Usually in `<i>` or `<em>` tags
- **Case**: Title Case
- **Abbreviations**: Standard journal abbreviations

## Date Formats

### Format 1: Year + Month
**Pattern**: `YYYY Mon`
**Examples**:
- 2026 Dec
- 2026 Feb
- 2025 Nov

### Format 2: Year + Month + Day
**Pattern**: `YYYY Mon DD`
**Examples**:
- 2026 Dec 08
- 2026 Feb 05
- 2025 Nov 15

### Format 3: Month + Year
**Pattern**: `Mon YYYY`
**Examples**:
- Dec 2026
- Feb 2026
- Nov 2025

### Month Abbreviations
- Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec

### Conversion to ISO 8601
**Target Format**: YYYY-MM-DD

**Conversion Rules**:
- "2026 Dec" → "2026-12-01"
- "2026 Dec 08" → "2026-12-08"
- "Dec 2026" → "2026-12-01"

**Month Mapping**:
```python
month_map = {
    'Jan': '01', 'Feb': '02', 'Mar': '03', 'Apr': '04',
    'May': '05', 'Jun': '06', 'Jul': '07', 'Aug': '08',
    'Sep': '09', 'Oct': '10', 'Nov': '11', 'Dec': '12'
}
```

## Volume/Issue/Pages Format

### Standard Format
**Pattern**: `Volume(Issue):Pages`
**Examples**:
- 15(1):2601370
- 225(3)
- 21(5):2001-2002

### Variations
- Volume only: `15`
- Volume + Issue: `15(1)`
- Volume + Pages: `15:2001-2002`
- Complete: `15(1):2001-2002`

## DOI and Identifier Formats

### DOI (Digital Object Identifier)
**Pattern**: `doi:10.xxxx/xxxxx`
**Examples**:
- doi:10.1234/dc252540
- doi:10.1016/j.gene.2025.149913

### PII (Publisher Item Identifier)
**Pattern**: `pii:xxxxx`
**Examples**:
- pii:dc252540
- pii:2601370
- pii:100439

### PMID (PubMed ID)
**Pattern**: `PMID:xxxxxxxx`
**Examples**:
- PMID:12345678

## Complete Publication Examples

### Example 1: Full Format
```
Ostrominski JW, Lu H, Claggett BL, Desai AS, Jhund PS, Henderson AD, Lam CSP, Senni M, Shah SJ, Voors AA et al.
Interplay Between Heart Failure Events, New-Onset Diabetes, and Finerenone in Heart Failure With Mildly Reduced or Preserved Ejection Fraction.
Diabetes Care
2026 Dec 08;. pii:dc252540
```

**Parsed Output**:
```json
{
  "faculty_names": "Ostrominski JW, Shah SJ",
  "title": "Interplay Between Heart Failure Events, New-Onset Diabetes, and Finerenone in Heart Failure With Mildly Reduced or Preserved Ejection Fraction",
  "journal": "Diabetes Care",
  "publication_date": "2026-12-08",
  "doi": "pii:dc252540"
}
```

### Example 2: Minimal Format
```
Zhang Y, Zhang H, Shen Z
Control analysis of deep brain stimulation and optogenetics for Alzheimer's disease under the computational cortex model.
Cogn Neurodyn
2026 Dec;20(1):10. pii:10
```

**Parsed Output**:
```json
{
  "faculty_names": "",
  "title": "Control analysis of deep brain stimulation and optogenetics for Alzheimer's disease under the computational cortex model",
  "journal": "Cogn Neurodyn",
  "publication_date": "2026-12-01",
  "volume_issue": "20(1):10"
}
```

## Unified Schema Mapping

### Northwestern Unified Dataset (9 columns)

**Feinberg Publication Mapping**:
1. **Source** → "Feinberg Publications" (constant)
2. **Abstract** → Full text cleaned (max 300 chars)
3. **Title** → Publication title
4. **PI/Faculty Names** → Northwestern faculty (bold names)
5. **Grant Number** → "" (empty, publications don't have grants)
6. **Date** → Publication date (ISO 8601)
7. **Funding Amount** → "" (empty, publications don't have funding)
8. **Department** → Inferred from title keywords
9. **Record ID** → "FEIN_####" (generated)

## Data Quality Rules

### Required Fields
- **Title**: Must be present, min 20 characters
- **Date**: Must be parseable to YYYY-MM-DD
- **Source**: Always "Feinberg Publications"

### Optional Fields
- **Faculty Names**: May be empty if no Northwestern faculty
- **Journal**: May be missing for preprints
- **Volume/Issue**: May be missing for ahead-of-print

### Validation Rules
- Title length: 20-500 characters
- Faculty names: 0-10 per publication
- Date: Valid date between 2000-2030
- Journal: 0-100 characters

## Department Inference Keywords

### Oncology
- cancer, tumor, oncology, malignancy, chemotherapy, carcinoma

### Cardiology
- heart, cardiac, cardiovascular, cardiology, myocardial, coronary

### Neurology
- brain, neural, neurology, neurological, alzheimer, parkinson, cognitive

### Endocrinology
- diabetes, hormone, endocrine, metabolic, insulin, glucose

### Infectious Disease
- infection, pathogen, virus, bacteria, microbial, antimicrobial

### Immunology
- immune, immunology, antibody, antigen, lymphocyte, cytokine

## Special Cases

### Ahead-of-Print Articles
- May lack volume/issue/pages
- Date may be approximate
- DOI usually present

### Review Articles
- May have different formatting
- Often longer titles
- May lack specific page numbers

### Conference Abstracts
- Shorter format
- May lack full author list
- Conference name in journal field

## Update History

- **Last Updated**: January 16, 2026
- **Format Standards**: Based on 2024-2026 publications
- **Next Review**: April 2026

## References

- Feinberg Publications Page: https://www.feinberg.northwestern.edu/research/publications/recent-publications.html
- PubMed Format Standards: https://pubmed.ncbi.nlm.nih.gov/
- ISO 8601 Date Format: https://www.iso.org/iso-8601-date-and-time-format.html

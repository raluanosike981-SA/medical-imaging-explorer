# Medical Imaging Data Explorer

A data analysis project exploring CT imaging metadata from the 
[TCIA (The Cancer Imaging Archive)](https://www.cancerimagingarchive.net/).

## Dataset
- **Source:** TCIA Public Collections
- **Total Series:** 59 CT imaging series
- **Collections Analyzed:** CPTAC-CCRCC, TCGA-KIRC, CMB-OV, COVID-19-AR, C4KC-KiTS
- **Modality:** CT (Computed Tomography)

## Key Findings
- CPTAC-CCRCC is the largest collection with 22 series and 2,715 total images
- CMB-OV has the highest average images per series (195 images)
- Total dataset spans 3,544 MB across 5 collections
- Manufacturers include GE Medical Systems, Siemens, Toshiba, and Philips

## Files
- `medical_imaging_explorer.ipynb` — Main analysis notebook
- `series_by_collection.png` — Chart: Series count per collection
- `images_by_collection.png` — Chart: Total images per collection
- `filesize_by_collection.png` — Chart: Total file size per collection
- `summary_statistics.csv` — Summary table of all collections

## Tools Used
- Python 3
- pandas — data manipulation
- matplotlib — data visualization

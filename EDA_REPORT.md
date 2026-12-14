# NTUA Parkinson Dataset - Exploratory Data Analysis Report

## 1. Dataset Overview

The NTUA Parkinson dataset contains brain-imaging files organized into two
top-level diagnostic folders:

- `PD Patients`: 55 subjects
- `Non PD Patients`: 23 subjects
- **Total:** 78 subjects

Each subject folder may contain:

- `0.DAT`: DaT scan images
- `1.MRI`: MRI images

The two folder names distinguish Parkinson's disease subjects from control
subjects. Folder-based labels were used for this exploratory analysis.

## 2. Dataset Counts

| Dataset element | PD | NPD | Total |
|---|---:|---:|---:|
| Subjects | 55 | 23 | 78 |
| MRI subjects | 50 | 21 | 71 |
| DaT subjects | 46 | 20 | 66 |
| MRI PNG images | 32,706 | 10,381 | 43,087 |
| DaT PNG images | 590 | 330 | 920 |

The README-reported counts for the dataset were verified through the local
folder structure.

## 3. Class Distribution

The dataset is imbalanced at the subject level:

- 55 PD subjects: 70.51%
- 23 NPD subjects: 29.49%

The class imbalance should be considered during later evaluation and
subject-level splitting. PD subjects are more numerous than NPD subjects.

## 4. Modality Availability

### MRI availability

- 71 subjects have an MRI folder.
- 7 subjects do not have MRI images:
  - NPD: Subjects 20 and 59
  - PD: Subjects 27, 31, 37, 74, and 75

### DaT availability

- 66 subjects have a DaT folder.
- 12 subjects do not have DaT images:
  - NPD: Subjects 14, 16, and 58
  - PD: Subjects 5, 12, 29, 32, 34, 42, 46, 48, and 49

The subject list was evaluated separately for each modality. Missing files
were not treated as unusable or corrupted images.

## 5. Data Structure

The images are stored as PNG files inside subject-specific folders. In
addition to MRI and DaT PNGs, some MRI directories contain viewer software,
XML metadata, logs, or PDF documentation. These supporting files were excluded
from image counts and image-quality checks.

The MRI and DaT folders contain different numbers of images per subject.
Therefore, image count is not a reliable estimate of the number of participants.

## 6. Image-Quality Checks

The available image files were checked with Pillow:

- No unreadable or corrupted MRI/DaT PNG files were found.
- No missing labels were found because labels were assigned from subject folders.
- MRI dimensions vary substantially.
- DaT dimensions vary substantially.
- 512 x 512 was the largest common MRI dimension group, with 12,401 images.
- 256 x 256 was the second-largest MRI dimension group, with 7,084 images.
- 128 x 128 was a common DaT dimension, with 256 images.

## 7. Duplicate Analysis

Exact duplicate images were identified using MD5 file hashes.

- 2,102 exact duplicate groups were found across the dataset.
- Two exact duplicate groups were shared across subjects.

The MRI contact-sheet and DaT contact-sheet examinations showed that repeated
hashes do not affect every subject. Exact cross-subject duplicates must be
identified before splitting images into training and evaluation partitions.

## 8. MRI Sequence Distribution

MRI filenames contain many sequence identifiers, indicating that the dataset
includes multiple acquisition sequences rather than one standardized image
format.

Common sequence names include:

- `SAG_CUBE_T2`
- `SWI_IMAGES`
- `MIP_IMAGES(SW)`
- `MAG_IMAGES`
- `PHA_IMAGES`
- `DT_SSH3TH`
- `DTI_MEDIUM`
- `T1_MPR_TRA`
- `T1_MPRAGE_SAG_P2_ISO_1`
- `T2_TIRM_TRA_DARK-FLUID`

The presence of multiple sequences creates heterogeneity in the MRI portion
of the dataset. Sequence names should be retained as metadata when selecting
an MRI subset.

## 9. Image-Count Distribution

The number of available images differs substantially among subjects.

- Median MRI count:
  - NPD: 326 images per subject
  - PD: 490.5 images per subject
- Some subjects have fewer than 100 images.
- Some subjects have nearly 2,000 MRI images.
- DaT counts are generally small, but a few subjects contain repeated DaT
  series or many individual DaT frames.

This uneven distribution is important because image-level counts should not
be interpreted as participant counts.

## 10. Intensity Analysis

Basic mean-intensity distributions were calculated for both modalities.

- MRI mean intensities are concentrated around the lower-to-middle intensity
  range, with a smaller group of higher-intensity outliers.
- DaT mean intensities show greater separation between low-intensity and
  higher-intensity groups.
- The distributions overlap across PD and NPD classes.
- Mean intensity alone does not clearly separate the two diagnostic groups.

Intensity histograms do not establish a diagnostic relationship; they help
identify preprocessing and image-format differences.

## 11. Visual Inspection

Representative MRI and DaT contact sheets were inspected.

The visual samples include:

- Axial, coronal, sagittal, and derived MRI views
- Multiple MRI sequences
- DaT-style dopaminergic imaging
- Images with different dimensions and color presentations

Visual inspection confirmed that the data contains multiple acquisition views
and that the DaT images should not be combined directly with MRI images without
separate modality handling.

## 12. EDA Findings

The EDA produced the following main findings:

1. The dataset contains 78 subjects, with 55 PD and 23 NPD subjects.
2. MRI coverage is available for 71 subjects.
3. DaT coverage is available for 66 subjects.
4. All checked PNG files are readable.
5. MRI and DaT image dimensions are inconsistent.
6. Images do not represent independent participants.
7. The number of images varies greatly between subjects.
8. MRI sequences are heterogeneous.
9. Some exact duplicate groups exist, including two cross-subject groups.
10. Mean intensity distributions overlap between PD and NPD subjects.
11. MRI and DaT images should be analyzed as separate modalities.

## 13. Dataset Limitations

- The dataset has only 78 subjects.
- The subject classes are imbalanced.
- Modality availability is incomplete for some subjects.
- MRI images come from multiple sequences and views.
- MRI and DaT image counts should not be treated as independent samples.
- Participant-level metadata is limited in the converted PNG structure.
- The dataset should not be described as a clinical validation cohort.
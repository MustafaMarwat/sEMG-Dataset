# MUSED-I: Multi-Gesture Surface Electromyography (sEMG) Dataset for Stroke Rehabilitation

[![DOI](https://img.shields.io/badge/DOI-10.21227%2F04zq--yz45-blue)](https://ieee-dataport.org/documents/mused-i-multi-gesture-surface-electromyography-semg-dataset-stroke-rehabilitation)

**MUSED-I** is a public surface electromyography (sEMG) dataset developed for research in **stroke rehabilitation, hand-gesture recognition, machine learning, signal processing, and rehabilitation robotics**. The dataset was generated as part of the **REHABOTICS** project, which aims to support interactive, cost-effective, and patient-directed rehabilitation using machine learning and robotics.

The recordings were collected under the supervision of trained physiotherapists and doctors at **Mayo Hospital Lahore** and the **National University of Sciences & Technology (NUST), Pakistan**.

## Dataset at a Glance

| Item | Description |
|---|---|
| **Signal modality** | Surface electromyography (sEMG) |
| **Acquisition device** | Myo Armband |
| **Participants** | 10 healthy subjects and 2 upper-limb stroke patients |
| **Gestures** | 6 hand/wrist gestures |
| **Recording duration** | 5 seconds per gesture |
| **Repetitions** | 5 repetitions per gesture in each session |
| **Sessions** | 3 sessions per working day |
| **Data format** | CSV |
| **DOI** | `10.21227/04zq-yz45` |

## Gestures

The dataset contains recordings for the following six classes:

1. Wrist flexion
2. Wrist extension
3. Hand close
4. Wrist radial deviation
5. Wrist ulnar deviation
6. Rest

## Data Collection Protocol

Data collection followed a structured protocol designed for rehabilitation-oriented sEMG research:

- Three recording sessions were conducted on each working day.
- Each session contained **5 repetitions of 6 gestures**.
- Each gesture was recorded for **5 seconds**.
- A **10-minute rest period** was provided between consecutive sessions to reduce muscle fatigue.
- Healthy participants had no prior history of upper-limb pathology.
- Stroke-patient recordings were collected under clinical supervision.

## Ethical Approval

The study was conducted in accordance with the **Declaration of Helsinki** and the applicable World Medical Association procedures. Ethical approval was granted by the **Research Ethical Committee of the National University of Sciences & Technology (NUST)** under approval number **M-20221206**.

## Dataset Structure

The dataset is organized into two main groups:

```text
MUSED-I/
├── Healthy Subjects Data/
│   ├── 3_DOF.csv
│   ├── 4_DOF.csv
│   └── 6_DOF.csv
│
└── Stroke Patients Data/
    ├── patient_1/
    └── patient_2/
```

### Healthy Subjects Data

The healthy-subject recordings are provided for different gesture configurations:

- `3_DOF`
- `4_DOF`
- `6_DOF`

Here, **DOF** refers to the number of gestures used in the corresponding recording configuration.

### Stroke Patients Data

The stroke-patient data are organized by participant:

- `patient_1` — recordings from the first stroke patient
- `patient_2` — recordings from the second stroke patient, who was able to perform a subset of the gestures

## Access the Dataset

The dataset is publicly available from the following sources:

- **IEEE DataPort:** [MUSED-I dataset page](https://ieee-dataport.org/documents/mused-i-multi-gesture-surface-electromyography-semg-dataset-stroke-rehabilitation)
- **Kaggle:** [MUSED-I: Surface Electromyography (sEMG) Dataset](https://www.kaggle.com/datasets/mustafamarwat/mused-i-semg-dataset-for-stroke-rehabilitation)
- **DBLP bibliographic record:** [MUSED-I dataset record](https://dblp.org/rec/data/10/KhanFSQWG23)

**Canonical DOI:** `10.21227/04zq-yz45`

> Note: the DOI remains the canonical scholarly identifier. If the DOI resolver temporarily redirects to an outdated IEEE DataPort route, use the direct IEEE DataPort or Kaggle links above for dataset access.

## Citation

If you use MUSED-I in a publication, project, thesis, or other research output, please cite the IEEE DataPort dataset:

> Muhammad Mustafa Khan, Muhammad Farhan, Ammar Shahzad, Hamza Suhaib Qarni, Asim Waris, and Omer Gillani, **“MUSED-I: Multi-Gesture Surface Electromyography (sEMG) Dataset for Stroke Rehabilitation,”** IEEE DataPort, 2023. doi: `10.21227/04zq-yz45`.

### BibTeX

```bibtex
@dataset{khan2023musedi,
  author    = {Muhammad Mustafa Khan and Muhammad Farhan and Ammar Shahzad and Hamza Suhaib Qarni and Asim Waris and Omer Gillani},
  title     = {MUSED-I: Multi-Gesture Surface Electromyography (sEMG) Dataset for Stroke Rehabilitation},
  publisher = {IEEE DataPort},
  year      = {2023},
  doi       = {10.21227/04zq-yz45},
  url       = {https://ieee-dataport.org/documents/mused-i-multi-gesture-surface-electromyography-semg-dataset-stroke-rehabilitation}
}
```

## Research Using MUSED-I

MUSED-I has been cited, referenced, and used in subsequent research. Verified examples include:

- **Winursito, A., Arifin, F., Muslikhin, Artanto, H., & Caryn, F. H. (2024).** “Performance Analysis of EMG Signal Classification Methods for Hand Gesture Recognition in Stroke Rehabilitation.” *Elinvo (Electronics, Informatics, and Vocational Education)*, 8(2), 264–274. This study uses MUSED-I data and formally cites the IEEE DataPort dataset DOI `10.21227/04zq-yz45`. [https://doi.org/10.21831/elinvo.v8i2.76811](https://doi.org/10.21831/elinvo.v8i2.76811)
- **Liu, W., Wu, H., Feng, S.-F., & Luo, C.-L. (2026).** “Integrating contrastive cross-modal attention and stacked GRU for hand function rehabilitation robot control.” *PLOS ONE*, 21(3), e0342802. The study uses MUSED-I as the stroke-patient sEMG dataset for model evaluation. [https://doi.org/10.1371/journal.pone.0342802](https://doi.org/10.1371/journal.pone.0342802)
- **Rashid, A. S. D. (2026).** *The Role of Visual Inspection in SEMG Input Data Validation*, University of New Brunswick. The work includes MUSED-I in its review of publicly available sEMG datasets.

If you use MUSED-I in your research, please consider opening an issue or contacting the repository maintainer so the resulting publication can be added here.

## Potential Applications

MUSED-I can support research in areas including:

- Stroke rehabilitation and rehabilitation engineering
- sEMG signal processing
- Hand-gesture and motor-intent recognition
- Machine learning and deep learning
- Human-machine interfaces
- Rehabilitation robotics and assistive systems
- Biomedical signal analysis

## Acknowledgments

The authors acknowledge the contributions of the research team and the clinicians involved in the data-collection process. Special thanks are extended to **Muhammad Farhan, Ammar Shahzad, and Hamza Suhaib Qarni** for their contributions to the REHABOTICS project and the development of this dataset.

## Authors

- Muhammad Mustafa Khan
- Muhammad Farhan
- Ammar Shahzad
- Hamza Suhaib Qarni
- Asim Waris
- Omer Gillani

## Keywords

`Stroke Rehabilitation` · `sEMG` · `Electromyography` · `Biomedical Engineering` · `Signal Processing` · `Machine Learning` · `Hand Gesture Recognition` · `Rehabilitation Robotics`

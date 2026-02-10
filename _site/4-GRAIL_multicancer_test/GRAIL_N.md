The algorithm's development relied on the **Circulating Cell-free Genome Atlas (CCGA)** study. The "Identification Step" (Substudy 1) compared three sequencing methods to select methylation as the core technology. The "Classifier Training Step" (Substudy 2) then used a larger, targeted dataset to train the final machine learning model. [5][6][30][142]

## Step 1: Identification (Feature Discovery)

In this phase (CCGA Substudy 1), **1,628 cancer samples** and **1,172 non-cancer samples** were analyzed. The cancer samples were split into a training set (to identify methylation patterns) and a validation set (to confirm them). The counts below represent the specific number of **cancer cases** by type. [6][30]

| Cancer Type | Discovery Training (N) | Discovery Validation (N) | Total Samples |
| :--- | :--- | :--- | :--- |
| **Breast** | 339 | 170 | 509 |
| **Lung** | 118 | 46 | 164 |
| **Prostate** | 69 | 55 | 124 |
| Colon / Rectum | 45 | 39 | 84 |
| Lymphoma | 22 | 18 | 40 |
| Pancreas | 26 | 22 | 48 |
| Esophagus | 24 | 7 | 31 |
| Kidney | 26 | 13 | 39 |
| Uterus | 27 | 9 | 36 |
| Head & Neck | 19 | 12 | 31 |
| Ovary | 17 | 7 | 24 |
| Liver / Bile Duct | 13 | 14 | 27 |
| Other / Multiple | 88 | 60 | 148 |

## Step 2: Classifier Training (Model Development)

In **CCGA Substudy 2**, the final targeted methylation classifier was trained and validated. This phase used a significantly larger cohort covering **>50 cancer types**. [16][41][99][130]

*   **Total Participants**: 6,689
*   **Training Set Size**: 4,720
*   **Validation Set Size**: 1,969

> **Training Set Composition**
> While the *specific* number of samples per cancer type in the **4,720-person training set** is not publicly itemized in the study summaries, the total substudy included **2,482 cancer cases** across more than 50 types. These were randomly partitioned into training and validation sets, generally preserving the prevalence distribution seen in the Identification Step (e.g., Breast, Lung, and Colorectal being the most represented). [16][171]
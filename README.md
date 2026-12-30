# ChestXray-Atlas

**Hierarchy-Aware Chest X-ray Lung Disease Classification with Hybrid CNNs and Grad-CAM Localization**

Multi-label classification of 9 thoracic diseases (+ No Finding) on NIH ChestX-ray14 and PadChest, with Grad-CAM heatmaps showing where the model looked.

![Grad-CAM heatmaps on four chest X-rays: pneumonia, cardiomegaly, fibrosis, emphysema](assets/gradcam_examples.png)

<sub>Selected correct predictions from a ResNet18 model on PadChest, with predicted probabilities. Images: PadChest.</sub>

## Results

Macro AUC on the test set. Only Fold 1 of 5 was trained.

| Model | Data | Test AUC | Notebook |
|---|---|---|---|
| **Hybrid CNN** (EfficientNetB0) | NIH + PadChest | **0.885** | [hybrid_effnet](CustomModel/hybrid_effnet.ipynb) |
| DOLG + CBAM (EfficientNet) | NIH + PadChest | 0.881 | [DOLG-CBAM](CustomModel/DOLG-CBAM.ipynb) |
| ResNet18 (used for Grad-CAM) | PadChest | 0.867 | [PCv4_resnet18_GradCAM](GradCam/PCv4_resnet18_GradCAM.ipynb) |
| EfficientNetB0 baseline | NIH | 0.833 | [effnetb0](BaseModel/effnetb0.ipynb) |

Rows with different data are not directly comparable.

## Explore the repository

| I want to see... | Go to |
|---|---|
| Data exploration | [EDA.ipynb](EDA.ipynb), [Dataset/](Dataset) |
| Preprocessing and augmentation | [Denoising/](Denoising) |
| Lung segmentation | [Segmentation/](Segmentation) |
| Baseline models (ResNet, EfficientNet, ViT, CaiT) | [BaseModel/](BaseModel) |
| Attention modules | [Attention/](Attention) |
| Custom models (DOLG, Hybrid, Hierarchical) | [CustomModel/](CustomModel) |
| Contrastive embeddings and UMAP | [Embedding/](Embedding) |
| Heatmaps | [GradCam/](GradCam) |
| Experiment notes: augmentation, loss, optimizer | [Discuss/](Discuss) |

The notebooks were written for Kaggle and read data from `/kaggle/input/`. To run one, attach the datasets below.

## Data

| | NIH | PadChest |
|---|---|---|
| Download | [NIH Big Dataset](https://www.kaggle.com/datasets/seoyunje/nih-big-dataset) | [PC Dataset](https://www.kaggle.com/datasets/seoyunje/pc-dataset) |
| Original source | [NIH Chest X-rays](https://www.kaggle.com/datasets/nih-chest-xrays/data) | [PadChest](https://academictorrents.com/details/96ebb4f92b85929eadfb16761f310a6d04105797) |
| Images (PNG) | 29,884 (1024x1024) | 29,835 (224x224) |
| Patients | 14,939 | 23,305 |
| AP / PA views | 11,016 / 18,868 | 1,711 / 28,124 |

Train 47,775 (80%) / test 11,944 (20%).

<details>
<summary>Label counts</summary>

| Finding | NIH | PadChest |
|---|---|---|
| No Finding | 9,526 | 9,925 |
| Effusion | 7,320 | 4,165 |
| Atelectasis | 7,028 | 4,420 |
| Pneumothorax | 3,501 | 249 |
| Consolidation | 2,543 | 1,032 |
| Cardiomegaly | 1,904 | 8,722 |
| Emphysema | 1,667 | 962 |
| Edema | 1,131 | 458 |
| Fibrosis | 1,022 | 683 |
| Pneumonia | 690 | 3,625 |

</details>

<details>
<summary>How the original data was filtered</summary>

- Kept No Finding and 9 diseases: Atelectasis, Cardiomegaly, Consolidation, Edema, Effusion, Emphysema, Fibrosis, Pneumonia, Pneumothorax.
- Capped No Finding at 10,000 cases to reduce class imbalance.
- NIH labels are machine-generated and sometimes wrong, so for patients with multiple diseases, their No Finding records were removed.
- Excluded patients under 16, whose lung anatomy differs from adults.

</details>

<details>
<summary>View position, label distribution and split charts</summary>

![View position distribution](https://github.com/user-attachments/assets/c435fd1c-350e-4b27-94a9-61557a07baae)

![Label distribution of the datasets](https://github.com/user-attachments/assets/61482c15-7aaf-4707-aa68-ededd53d018f)

![Label distribution in train and test sets](https://github.com/user-attachments/assets/b073dc32-c8ad-4755-ae02-53177aadedfd)

</details>

## Method

### Preprocessing

![Data preprocessing pipeline](https://github.com/user-attachments/assets/74a35f27-d249-4587-aca6-023dec5ca3ef)

### Augmentation

![Data augmentation examples](https://github.com/user-attachments/assets/db88dfaa-f803-4640-ba7e-bc8d8590ac38)

### Hybrid CNN

![Hybrid CNN architecture](https://github.com/user-attachments/assets/97a77cdb-ac41-4e5f-aee1-dfc3b5888786)

### Disease hierarchy

![Hierarchical structure of lung diseases](https://github.com/user-attachments/assets/e6d867c7-4b8c-4d25-87a1-fd6ef0153b14)

![Hierarchical classification model architecture](https://github.com/user-attachments/assets/e0d5f679-8bd8-4ce2-bdde-0f034cf6b952)

<details>
<summary>More hierarchy diagrams</summary>

![Label hierarchy detail](https://github.com/user-attachments/assets/7da8910e-311a-49f6-b972-f0ec3bcf76f0)

![Label hierarchy detail, continued](https://github.com/user-attachments/assets/852fe680-98e1-4c7f-af2d-960955512d5c)

</details>

## Limitations

- The train/test split is by image, not by patient, so one patient can appear in both. Test AUC may be optimistic.
- Grad-CAM heatmaps were not evaluated against ground-truth lesion locations.
- Research project only. Not for clinical use.

## Citation and data licenses

- Wang X, Peng Y, Lu L, Lu Z, Bagheri M, Summers RM. *ChestX-ray8: Hospital-scale Chest X-ray Database and Benchmarks on Weakly-Supervised Classification and Localization of Common Thorax Diseases.* IEEE CVPR 2017. NIH Clinical Center, [original files](https://nihcc.app.box.com/v/ChestXray-NIHCC/folder/36938765345).
- Bustos A, Pertusa A, Salinas JM, de la Iglesia-Vayá M. *PadChest: A large chest x-ray image dataset with multi-label annotated reports.* Medical Image Analysis, 2020. License: CC BY-SA 4.0.

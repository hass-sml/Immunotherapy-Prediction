# 📄 README – Jeu de données

## 1. 📌 Description du jeu de données

Ce jeu de données est dédié à la **prédiction de la réponse à l’immunothérapie chez les patients atteints de** Non-Small Cell Lung Cancer.

Il s’agit d’un dataset **multimodal** comprenant :

* des **images médicales (CT scans)** du thorax
* des **données cliniques structurées**
* des **caractéristiques radiomics** extraites des images
* des **variables de sortie** indiquant la réponse au traitement (immunothérapie) et/ou la survie

L’objectif est de développer des modèles d’intelligence artificielle (Transformers, radiomics, XAI) pour prédire l’efficacité du traitement.

---

## 2. 📊 Description des variables

| **Nom de la variable** | **Type**            | **Unité / Modalité**      | **Description**                                                   |
| ---------------------- | ------------------- | ------------------------- | ----------------------------------------------------------------- |
| patient_id             | Identifiant         | -                         | Identifiant unique du patient                                     |
| age                    | Numérique           | années                    | Âge du patient                                                    |
| sex                    | Catégorielle        | M / F                     | Sexe du patient                                                   |
| tumor_stage            | Catégorielle        | I, II, III, IV            | Stade du cancer                                                   |
| PD_L1                  | Numérique           | %                         | Expression du biomarqueur PD-L1                                   |
| radiomics_features     | Numérique (vecteur) | -                         | Caractéristiques extraites des images (texture, forme, intensité) |
| response               | Catégorielle        | Responder / Non-responder | Réponse à l’immunothérapie                                        |
| PFS                    | Numérique           | mois                      | Progression-Free Survival                                         |
| OS                     | Numérique           | mois                      | Overall Survival                                                  |
| CT_scan                | Image               | DICOM / NIfTI             | Image scanner du thorax                                           |
| segmentation_mask      | Image               | NIfTI / PNG               | Masque de la tumeur                                               |

---

## 3. 🧪 Méthode de collecte

Les données proviennent de :

* **Corpus existants** (bases publiques et hospitalières, ex : The Cancer Imaging Archive)
* **Données rétrospectives** issues de patients ayant déjà reçu un traitement d’immunothérapie
* Extraction de **radiomics** à partir des images CT après segmentation tumorale
* (Optionnel) **évaluation par experts médicaux** pour l’interprétabilité des modèles (XAI)

Les données sont anonymisées conformément aux règles éthiques et de confidentialité.

---

## 4. 📅 Date de création

* **Date de création du dataset** : 2025 – 2026
* **Version** : v1.0

---

## 🧠 Remarque importante

Ce dataset est conçu pour un usage en recherche académique dans le cadre de la prédiction de la réponse à l’immunothérapie et peut être enrichi dans une approche **multimodale (image + tabulaire + XAI)**.


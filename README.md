# Topic Modelling in Business Intelligence

### BERTopic and FASTopic in Code

This repository contains the complete Python code and assets for the article:

**“Topic Modelling in Business Intelligence: BERTopic and FASTopic in Code”**
Published on *Towards Data Science* (January 22, 2025).

The project demonstrates how **BERTopic** and **FASTopic** can be used to extract, analyze, and visualize topics from real-world **customer review data** within a **Business Intelligence (BI)** workflow.

---

# Project Overview

Topic modeling is a powerful tool in **Business Intelligence and customer analytics**.

This repository demonstrates how modern topic modeling approaches can be applied to:

* Extract themes from large volumes of text
* Understand customer sentiment and concerns
* Track how topics evolve over time
* Compare the performance of different topic modeling techniques

The implementation compares two advanced models:

* **BERTopic** – Transformer-based topic modeling using embeddings
* **FASTopic** – Efficient neural topic modeling optimized for performance

The repository includes **full notebooks, dataset, evaluation metrics, and visualizations**.

---
## Topic Modeling Workflow

![Topic Modeling Pipeline](flowchart_horizontal_highres.png)

## Topic Development Over Time – FASTopic

![FASTopic Topic Development](FASTOPIC_time_development_8.png)

## Topic Development Over Time – BERTopic

![BERTopic Topic Development](BERtopic_time_development_8.png)

# Repository Structure

```
Topic-Modelling-in-Business-Intelligence/
│
├── BERTopic.ipynb
├── FASTopic.ipynb
│
├── amazon_dog_food_reviews_FASTopic_BERTopic.xlsx
├── Model comparison results.csv
│
├── flowchart_horizontal_highres.png
├── FASTOPIC_time_development_8.png
├── BERtopic_time_development_8.png
│
├── requirements_bertopic.txt
├── requirements_fastopic.txt
│
└── README.md
```

### Key Files

| File                                               | Description                                                    |
| -------------------------------------------------- | -------------------------------------------------------------- |
| **BERTopic.ipynb**                                 | End-to-end workflow implementing topic modeling using BERTopic |
| **FASTopic.ipynb**                                 | Complete FASTopic pipeline for topic extraction and comparison |
| **amazon_dog_food_reviews_FASTopic_BERTopic.xlsx** | Example dataset of Amazon dog food reviews                     |
| **Model comparison results.csv**                   | Quantitative comparison between BERTopic and FASTopic          |
| **flowchart_horizontal_highres.png**               | Pipeline diagram for the topic modeling workflow               |
| **FASTOPIC_time_development_8.png**                | FASTopic topic trend visualization                             |
| **BERtopic_time_development_8.png**                | BERTopic topic trend visualization                             |
| **requirements_bertopic.txt**                      | Dependencies required for BERTopic                             |
| **requirements_fastopic.txt**                      | Dependencies required for FASTopic                             |

---

# Installation

## 1. Clone the Repository

```bash
git clone <your-repo-url>.git
cd Topic-Modelling-in-Business-Intelligence
```

---

## 2. Create a Virtual Environment (Recommended)

```bash
python -m venv .venv
```

Activate the environment:

**Windows**

```bash
.venv\Scripts\activate
```

**Mac / Linux**

```bash
source .venv/bin/activate
```

---

## 3. Install Dependencies

To run **BERTopic**:

```bash
pip install -r requirements_bertopic.txt
```

To run **FASTopic**:

```bash
pip install -r requirements_fastopic.txt
```

You may install **both** if you want to run both notebooks in the same environment.

---

# Running the Notebooks

Start Jupyter Notebook:

```bash
jupyter notebook
```

Or open the notebooks directly using **VS Code** or **JupyterLab**.

---

## Available Notebooks

### BERTopic Pipeline

```
BERTopic.ipynb
```

Workflow includes:

* Data loading
* Text preprocessing
* Sentence embeddings
* Topic modeling
* Topic interpretation
* Topic visualization
* Time-based topic evolution

---

### FASTopic Pipeline

```
FASTopic.ipynb
```

Workflow includes:

* Data loading
* Text preprocessing
* Topic modeling using FASTopic
* Topic exploration
* Comparison with BERTopic
* Time-based topic development analysis

---

# Dataset Description

**Dataset:** Amazon Dog Food Reviews

File:

```
amazon_dog_food_reviews_FASTopic_BERTopic.xlsx
```

Typical columns include:

| Column           | Description                  |
| ---------------- | ---------------------------- |
| Review Text      | Customer review text         |
| Rating           | Product rating score         |
| Review Date      | Date of the review           |
| Product Metadata | Optional product information |

The notebooks perform:

* Data loading from Excel
* Text cleaning and preprocessing
* Tokenization
* Time-based filtering and analysis

---

# Visualizations

The repository contains multiple visualization outputs generated during the analysis.

### Topic Modeling Pipeline

```
flowchart_horizontal_highres.png
```

Shows the full **Business Intelligence topic modeling workflow**.

---

### Topic Evolution Over Time

FASTopic Visualization:

```
FASTOPIC_time_development_8.png
```

BERTopic Visualization:

```
BERtopic_time_development_8.png
```

These charts show **how topic prevalence changes across time**.

---

# Model Comparison

The file:

```
Model comparison results.csv
```

Contains evaluation metrics used in the article to compare the two models.

Typical metrics may include:

* Topic coherence
* Topic diversity
* Topic interpretability
* Model performance

This allows researchers or practitioners to **evaluate the trade-offs between BERTopic and FASTopic**.

---

# Extending the Project

You can apply the same pipeline to your own datasets.

Steps:

1. Replace the dataset file
2. Adjust the preprocessing pipeline
3. Run both notebooks
4. Compare model results

Possible use cases include:

* Customer feedback analysis
* Product review mining
* Social media topic discovery
* Market intelligence analysis

---

# Requirements

### Python Version

Recommended:

```
Python 3.9+
```

### Hardware

| Model    | Hardware Recommendation                     |
| -------- | ------------------------------------------- |
| BERTopic | GPU optional but helpful for large datasets |
| FASTopic | CPU sufficient for small to medium datasets |

If dependency conflicts occur, create a **clean virtual environment** and install packages directly from the provided requirements files.

---



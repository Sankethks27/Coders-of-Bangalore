<div align="center">

# 👨‍💻 Coders of Bangalore

### Exploring Bangalore's tech community through Instagram data and Python

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![JSON](https://img.shields.io/badge/Data-JSON-000000?style=for-the-badge&logo=json&logoColor=white)

**A notebook-based data processing and exploratory analysis project that transforms text-formatted Instagram profile data into structured insights.**

[Explore the Notebooks](#-project-workflow) · [Getting Started](#-getting-started) · [Key Findings](#-key-findings)

</div>

---

## 📖 Overview

**Coders of Bangalore** is a Python data analysis project built around a fictional 24-hour challenge: take a collection of Instagram profiles associated with Bangalore's tech scene and find out who posts the most, who has the most followers, who follows the most accounts, and how many different profile categories appear in the data.

The project progresses from a problem statement and data collection scenario to **text parsing, numeric normalization, JSON conversion, and exploratory analysis**. The implementation is documented across six Jupyter Notebook stages.

> **Data note:** The findings below describe the versioned dataset included in this repository. They are not live Instagram statistics or independently verified claims about real accounts.

## ✨ Features

- **Pure Python text parsing** — split raw profile records and extract individual fields.
- **Follower-count normalization** — convert counts with `K` and `M` suffixes into integers.
- **Structured data generation** — produce a JSON dataset for subsequent analysis.
- **Profile ranking** — identify accounts with the most posts, followers, and following.
- **Category analysis** — count distinct profile types using Python sets.
- **Step-by-step notebooks** — follow the work from the initial challenge to the final analysis.

## 🛠️ Tech Stack

| Technology | Purpose |
| --- | --- |
| **Python 3** | Parsing, transformation, and analysis |
| **Jupyter Notebook** | Interactive development and documentation |
| **`json` (Python standard library)** | Exporting structured profile data |
| **Text files (`.txt`)** | Input and intermediate datasets |
| **JSON (`.json`)** | Final structured dataset |

The notebooks use standard Python features such as file handling, loops, dictionaries, strings, and sets. No separate `requirements.txt` is included in the repository.

## 📁 Repository Structure

```text
Coders-of-Bangalore/
├── README.md
└── Coders of Bangalore/
    ├── 01_Welcome Sam Altman to Bangalore/
    │   └── 1763989387785-coders-of-blr-1.ipynb
    ├── 02_Data Collection in Indranagar/
    │   └── 1763990883282-coders-of-bangalore-2.ipynb
    ├── 03_Parsing Data in Pure Python/
    │   ├── coders-of-bangalore.ipynb
    │   ├── initialdata.txt
    │   └── finaldata.txt
    ├── 04_Finding People with Max Posts and Followers/
    │   ├── coders-of-bangalore.ipynb
    │   ├── initialdata.txt
    │   └── finaldata.txt
    ├── 05_Finding People with Max Posts, Followers and Categories/
    │   ├── coders-of-bangalore.ipynb
    │   ├── initialdata.txt
    │   └── finaldata.txt
    └── 06_Analyzing the Final Collected Data/
        ├── coders-of-bangalore.ipynb
        ├── initialdata.txt
        ├── finaldata.txt
        └── data.json
```

## 🔄 Project Workflow

| Stage | Focus | Outcome |
| --- | --- | --- |
| **01** | Welcome / challenge | Defines the analysis questions |
| **02** | Data collection | Introduces the data collection scenario |
| **03** | Parsing data | Splits text-formatted profiles into Python dictionaries |
| **04** | Posts and followers | Converts metric strings and finds the account with the most posts |
| **05** | Posts, followers, following, and categories | Adds further comparisons and counts unique categories |
| **06** | Final data analysis | Parses `finaldata.txt`, exports `data.json`, and prints the main results |

### How the data is processed

```text
Raw / intermediate profile records (.txt)
                  │
                  ▼
       Split profile blocks
                  │
                  ▼
  Extract username, metrics,
      name, category, bio
                  │
                  ▼
   Normalize numeric values
       (e.g., 9.8K → 9800)
                  │
                  ▼
    List of Python dictionaries
                  │
           ┌──────┴──────┐
           ▼             ▼
      data.json      Summary analysis
                        ├─ Most posts
                        ├─ Most followers
                        ├─ Most following
                        └─ Unique categories
```

Each parsed profile can include these fields:

```json
{
  "username": "techie_koramangala",
  "no_of_posts": 420,
  "no_of_followers": 9800,
  "no_of_following": 310,
  "name": "Arjun M.",
  "type_of_page": "Software Engineer",
  "bio": "..."
}
```

*Example adapted from the committed dataset; the bio is abbreviated for readability.*

## 📊 Key Findings

Based on the committed `data.json` dataset:

| Metric | Result |
| --- | --- |
| **Total profile records** | **107** |
| **Distinct profile categories** | **34** |
| **Most posts** | `startuphub_blr` — **2,300** |
| **Most followers** | `_anujsinghal` — **681,000** |
| **Most accounts followed** | `bangalore_tech_bro` — **890** |

These are **dataset-level results**, not live counts. Categories are counted as distinct stored labels, so differently worded labels may represent related types of profiles.

## 🚀 Getting Started

### Prerequisites

- Python 3
- Jupyter Notebook or an editor that can run `.ipynb` files (such as VS Code with Jupyter support)

### 1. Clone the repository

```bash
git clone https://github.com/Sankethks27/Coders-of-Bangalore.git
cd Coders-of-Bangalore
```

### 2. Install Jupyter Notebook (if needed)

```bash
python -m pip install notebook
```

### 3. Open the final analysis notebook

From the repository root, start Jupyter:

```bash
jupyter notebook
```

Navigate to:

```text
Coders of Bangalore/06_Analyzing the Final Collected Data/coders-of-bangalore.ipynb
```

Run the notebook cells **in order**. This notebook reads `finaldata.txt` using a relative path, so make sure the notebook's working directory is the `06_Analyzing the Final Collected Data` folder (Jupyter usually uses the notebook's folder when opened through its file browser).

The notebook parses the text records, writes `data.json`, and prints the usernames for the maximum-post, maximum-follower, and maximum-following profiles, along with the number of categories.

> **Tip:** To explore the intermediate steps, run the notebooks in folders `03`, `04`, and `05` in sequence. Folders `01` and `02` document the challenge and collection scenario.

## 🧠 What This Project Demonstrates

- Reading and transforming semi-structured text data
- Cleaning numeric strings such as `9.8K` and `1.2M`
- Working with Python dictionaries, lists, and sets
- Serializing data to JSON
- Answering basic exploratory questions with reproducible notebook code

## 🔮 Potential Improvements

- Add input validation for missing or malformed profile fields
- Standardize category names before counting
- Add automated tests for parsing and number conversion
- Create charts for follower distributions and category frequencies
- Provide a dedicated script/CLI to run the full pipeline

## 👤 Author

**[Sankethks27](https://github.com/Sankethks27)**

🔗 **Repository:** [github.com/Sankethks27/Coders-of-Bangalore](https://github.com/Sankethks27/Coders-of-Bangalore)

## 📄 License

No license file is currently included in this repository. If you intend others to reuse or contribute to the project, consider adding an appropriate open-source license.

---

<div align="center">

**If you find this project useful, consider giving it a ⭐ on GitHub!**

</div>

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---

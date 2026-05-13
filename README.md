# Love and Deepspace AI Interaction Project

## Project Title

**Beyond the Script: Perceived Responsiveness and AI-Mediated Parasocial Intimacy in *Love and Deepspace* Player Communities on Xiaohongshu**

## Author

Siya

## Research Question

How is perceived responsiveness expressed in AI-mediated interactions among *Love and Deepspace* players, and how is it associated with parasocial intimacy in Xiaohongshu posts?

## Project Overview

This project examines how *Love and Deepspace* players discuss AI-mediated character interactions on Xiaohongshu. The project focuses on user-generated posts and comments related to AI character agents, such as Doubao agents, DeepSeek-based interaction, AI chatting, and character simulation.

The main purpose is to prepare a dataset that can be used to analyze psychological expressions related to:

- AI-mediated character interaction
- character authenticity / role consistency
- perceived responsiveness
- emotional response
- parasocial intimacy / emotional attachment
- immersion / habitual engagement

The current repository is prepared for the Assignment 3 data collection and research readiness stage. The classification labels are preliminary and will be manually reviewed and refined before the final analysis.

## Data Source

The data were collected from Xiaohongshu posts related to *Love and Deepspace*, AI chatting, Doubao agents, DeepSeek, and AI-mediated interaction with game characters.

The raw individual posts were manually selected and exported as structured JSON files using a Xiaohongshu content-export browser extension. These JSON files were saved in the `raw individual posts/` folder.

## Repository Structure

```text
love-deepspace-ai-interaction/
├── README.md
├── code/
│   ├── 1.Merge the individual posts into a single CSV file..ipynb
│   └── 02_classification_directly_from_raw_csv_v2_updated.ipynb
├── data/
│   ├── 1. Original data set (unclassified).csv
│   ├── xhs_excerpt_classification_by_post_v2.csv
│   ├── xhs_excerpt_classification_by_variable_v2.csv
│   └── xhs_variable_grouped_review_v2.csv
├── docs/
│   └── data_description.md
└── raw individual posts/
    └── individual exported JSON files
```

## Code Files

### `1.Merge the individual posts into a single CSV file..ipynb`

This notebook reads the individual JSON files exported from Xiaohongshu and merges them into one post-level CSV file:

```text
1. Original data set (unclassified).csv
```

### `02_classification_directly_from_raw_csv_v2_updated.ipynb`

This notebook reads the raw unclassified CSV file and creates three excerpt-level classification files:

```text
xhs_excerpt_classification_by_post_v2.csv
xhs_excerpt_classification_by_variable_v2.csv
xhs_variable_grouped_review_v2.csv
```

The notebook uses Method A: if one excerpt belongs to more than one concept, the excerpt is duplicated into multiple rows, with one row for each concept label.

## Data Files

### `1. Original data set (unclassified).csv`

This is the merged raw post-level dataset. It contains the original post titles, post texts, like/comment count fields, and collected comments.

### `xhs_excerpt_classification_by_post_v2.csv`

This is the main excerpt-level classification dataset. It is sorted by post order, from the first post to the last post.

### `xhs_excerpt_classification_by_variable_v2.csv`

This file contains the same excerpt-level classification data, but it is sorted by `main_variable` and `sub_concept`.

### `xhs_variable_grouped_review_v2.csv`

This is a human-review version. It groups excerpts under each variable/sub-concept for easier manual review.

## How to Run the Notebooks

1. Open the project folder in VS Code or Jupyter Notebook.
2. Make sure the raw JSON files are placed in the `raw individual posts/` folder.
3. Run `1.Merge the individual posts into a single CSV file..ipynb`.
4. Check that `1. Original data set (unclassified).csv` is created in the `data/` folder.
5. Run `02_classification_directly_from_raw_csv_v2_updated.ipynb`.
6. Check that the three classified CSV files are created in the `data/` folder.

## Required Packages

The first notebook may use:

```text
pandas
json
re
pathlib
```

The second notebook uses only Python built-in libraries:

```text
csv
re
pathlib
```

No API key or login credential is required to run the notebooks, assuming the raw exported JSON files are already available locally.

## Notes

The current classification labels are preliminary. They are intended for the Assignment 3 data collection and research readiness stage. Because Chinese social-media language is diverse and context-dependent, the excerpt-level labels will be manually reviewed and refined before final analysis.

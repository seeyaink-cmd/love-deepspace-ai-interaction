# Data Description

## Project Title

**Beyond the Script: Perceived Responsiveness and AI-Mediated Parasocial Intimacy in *Love and Deepspace* Player Communities on Xiaohongshu**

## Data Source

The data were collected from Xiaohongshu posts related to *Love and Deepspace*, AI chatting, Doubao agents, DeepSeek, AI character simulation, and AI-mediated interaction with game characters.

Platform: Xiaohongshu  
Platform URL: `https://www.xiaohongshu.com/`

The posts were manually selected based on their relevance to the research topic. The selected posts were then exported as structured JSON files using a Xiaohongshu content-export browser extension. The exported JSON files were stored in the `raw individual posts/` folder.

## Collection Method

The data collection process involved three steps:

1. Manual selection of relevant Xiaohongshu posts.
2. Browser-extension-assisted export of accessible post and comment content into structured JSON files.
3. Python-based merging and preliminary excerpt-level classification using Jupyter notebooks.

The data were not collected through an official Xiaohongshu API. The browser extension was used to export accessible post content and comments for research preparation and offline analysis.

## Collection Date and Time Period Covered

The raw JSON files were exported and organized in May 2026. The merged and classified CSV files were created on May 12–13, 2026.

The current merged dataset does not consistently preserve the original publication date of every Xiaohongshu post. Therefore, the precise posting time period covered by the dataset is treated as a data limitation at this stage.

## Data Files

### `raw individual posts/`

This folder contains the individual JSON files exported from Xiaohongshu. Each JSON file represents one manually selected Xiaohongshu post and its available comments.

### `1. Original data set (unclassified).csv`

This is the merged raw post-level dataset. It was created by merging the individual JSON files into one CSV file.

Dataset size:

- 59 posts
- 176 columns
- post titles
- post texts
- original like count field
- original comment count field
- collected comment columns from `comment1` to `comment172`

### `xhs_excerpt_classification_by_post_v2.csv`

This is the main excerpt-level classification dataset. It is sorted by post order, from the first post to the last post.

This file follows Method A: if one excerpt belongs to more than one concept, the excerpt appears in multiple rows, with one row for each concept label.

Dataset size:

- 2,121 excerpt-label rows
- 15 variables

### `xhs_excerpt_classification_by_variable_v2.csv`

This file contains the same excerpt-level classification data as `xhs_excerpt_classification_by_post_v2.csv`, but it is sorted by `main_variable` and `sub_concept`.

This version is useful for reviewing all excerpts under the same psychological concept.

Dataset size:

- 2,121 excerpt-label rows
- 15 variables

### `xhs_variable_grouped_review_v2.csv`

## Main Classification Variables

The preliminary classification system includes the following main variables:

1. AI-mediated character interaction
2. Character authenticity / role consistency
3. Perceived responsiveness
4. Emotional response
5. Parasocial intimacy / emotional attachment
6. Immersion / habitual engagement
7. Technical / prompt-related discussion
8. Irrelevant / ordinary fandom discussion

The first six variables are directly related to the psychological focus of the research. The last two variables are used to identify technical discussions or less relevant ordinary fandom/game discussions.

## Variable Descriptions

### Variables in `1. Original data set (unclassified).csv`

| Variable Name | Data Type | Description | Example |
|---|---|---|---|
| `title` | String | Title of the Xiaohongshu post | `多希望是夏以昼上身了` |
| `post-text` | String | Main body text of the post | `不知道为什么，和设置好的ai聊天就想哭...` |
| `likedCount` | Numeric/String | Original like count field exported from the source | Missing or unavailable |
| `commentCount` | Numeric/String | Original comment count field exported from the source | `52` |
| `comment1`, `comment2`, ... | String | Collected comments under each post | `老师可以求求设定吗` |

### Variables in `xhs_excerpt_classification_by_post_v2.csv` and `xhs_excerpt_classification_by_variable_v2.csv`

| Variable Name | Data Type | Description | Example |
|---|---|---|---|
| `excerpt_id` | Integer | Unique ID for each classified excerpt-label row | `1` |
| `post_id` | Integer | ID of the original post | `14` |
| `source_type` | String | Whether the excerpt comes from title, post text, or comment | `post_text` |
| `source_id` | String | Original source column | `comment8` |
| `source_order` | Integer | Order of the source text within a post | `2` |
| `unit_order` | Integer | Order of the split text unit within a source text | `3` |
| `excerpt_text` | String | Extracted text fragment used for classification | `一试就停不下来` |
| `matched_pattern` | String | Regex or keyword pattern matched by the notebook | `停不下来` |
| `matched_text` | String | Actual matched word or phrase | `停不下来` |
| `main_variable` | String | Main classification category | `Immersion / habitual engagement` |
| `sub_concept` | String | More specific concept under the main variable | `compulsive_or_sustained_engagement` |
| `keep_for_analysis` | Integer/String | Whether the excerpt should be kept for later psychological analysis | `1` |
| `intensity` | String | Preliminary intensity level | `high` |
| `coding_note` | String | Explanation of why the excerpt was classified this way | `The excerpt shows prolonged engagement.` |
| `source_text` | String | Original longer text where the excerpt came from | Full post text or comment text |

### Variables in `xhs_variable_grouped_review_v2.csv`

| Variable Name | Data Type | Description | Example |
|---|---|---|---|
| `main_variable` | String | Main classification category | `Emotional response` |
| `sub_concept` | String | Specific sub-category | `positive_affect` |
| `keep_for_analysis` | Integer/String | Whether this category is useful for analysis | `1` |
| `excerpt_count` | Integer | Number of excerpts in this variable/sub-concept group | `45` |
| `post_ids` | String | IDs of posts that contain this type of excerpt | `2; 14; 20` |
| `grouped_excerpts` | String | Excerpts grouped together for human review | `[post 14 | post_text] 一试就停不下来` |

## Data Quality Issues

Several data quality issues were identified:

1. Some original `likedCount` values are missing.
2. Some original `commentCount` values are unreliable or incorrectly formatted after export.
3. The number of available comments varies across posts.
4. The current dataset does not consistently preserve the original publication date of every post.
5. Chinese social-media language is highly diverse, informal, and implicit, so keyword-based classification may miss some relevant expressions.
6. Some comments are about technical setup, prompt sharing, platform access, or AI limitations rather than psychological experience.
7. Some excerpts may fit more than one psychological concept. Therefore, Method A was used: one excerpt can appear in multiple rows if it belongs to multiple variables.
8. The current labels are preliminary and require manual review before final analysis.

## Research Readiness

The dataset is ready for the Assignment 3 research readiness stage because it includes:

- a raw post-level dataset,
- exported comments,
- excerpt-level classification datasets,
- concept-based preliminary variables,
- a human-review grouped version,
- and documented data quality issues.

The next step is to manually review the classified excerpts, refine the classification labels, and conduct descriptive and thematic analysis.

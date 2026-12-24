---
title: How to prepare a GitHub repository?
linktitle: GitHub Repository
icon: code-branch
summary: Protocols for preparing a GitHub repository for a lab project.
authors:
- Qiang-Qiqi
- admin
tags:
- lab
date: '2025-11-28'
type: book
toc: true
weight: 1
---

## Create a GitHub account

Before getting started, sign up for a GitHub account at https://github.com.

{{< figure src="fig_github.png" title="GitHub profile of lab member Qiqi Qiang" >}}

## Run the code locally

Before making any changes on GitHub, make sure the entire project runs smoothly on your local machine. In particular:

- all scripts run without errors;
- all required packages and dependencies are installed;
- the inputs and outputs are correct;
- there are no unexpected warnings or crashes.

Verifying the code locally ensures that the version you publish is stable and reproducible.

Note: If you need data that are not included in the project, email Dr. Chao with a list of all the data you need. If you are unsure whether a particular dataset is needed, email Dr. Chao to confirm.

## Code cleaning

Code cleaning is one of the most important steps before publishing your project.

### Pay attention to spacing

Follow the spacing rules in the [Google R Style Guide](https://google.github.io/styleguide/Rguide.html):

- Add spaces around all binary operators (`=`, `+`, `-`, `<-`, etc.).
- Never put a space **before** a comma, and always put a space **after** it.
- Do not add unnecessary spaces inside parentheses.
- Extra spaces may be used to align code for readability.

GOOD:

```R
total <- sum(x[1, ])
if (debug)
```

BAD:

```R
total<-sum(x[,1])
if( debug )
```


### Remove nonessential code

Scripts often contain commented-out code. Delete it.

GOOD:

```R
a <- 5
b <- 3
# Then we can calculate c
c <- a * b
```

BAD:

```R
a <- 5
b <- 3
# Then we can calculate c
# c <- a + b
c <- a*b
```


### Use structured comments

Follow the "Commenting Guidelines" and "Function Documentation" sections of the [Google R Style Guide](https://google.github.io/styleguide/Rguide.html):

#### Rules for structured comments

- Full-line comments start with `#` followed by a space.
- Inline comments are preceded by two spaces and `#`.
- Comments should explain **why**, not just **what**.

#### Recommended function documentation template

```R
FunctionName <- function(arg1, arg2, verbose = TRUE) {
  # One-sentence description of what the function does.
  #
  # Args:
  #   arg1: Description and expected type.
  #   arg2: Description and expected type.
  #   verbose: Logical flag indicating whether to print additional information.
  #
  # Returns:
  #   Description of the returned value.

  ...
}
```

A complete example is available in the lab's GitHub repository.

## Add README.md

The following template can be used for the repository's `README.md` file. Copy it into your repository and adapt it as needed.

```markdown
# Project Title

**[Your Project Title Here]**

## Project Summary

This repository contains the analysis and modeling work for **[brief description]**.
The project applies **[method/model]** to study **[topic]**, using data collected from **[source(s)]**.
The aim of the analysis is to **[research goal / context]**.

Please refer to the related publication for details on the background, methodology, data sources, and broader implications:

**Main paper:**

[Author 1], [Author 2] (Year). *Paper Title*. Journal Name, Volume(Issue), pages.

---

## Repository Structure

The repository contains two main components: **code** and **data**.

### Running the Code

- Add an example here and explain how to run it.

### Input Data

- Describe the input data here.

---

## Research Context

This project investigates **[research question/topic]** using a **[model description]** approach.
Unlike previous studies that focus on **[existing limitations]**, this project provides **[contributions]**.
The goal is to **[research objective]** using a structured database and statistical modeling.

We estimate/project **[variable]** for **[units / time range]** using a **[model type]**.
The database includes **[description of data]** compiled from **[sources]**.

---

## Methodology

- Describe the methodology of the project.

### Key Scripts Related to the Model

- Describe the key scripts.
```


## Contributors of this page

- Qiqi Qiang, last updated on 28 Nov 2025
- Fengqing Chao, last updated on 24 Dec 2026

<div align="right">Chao Lab Documentation</div>
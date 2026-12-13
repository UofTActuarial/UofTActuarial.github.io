---
title: Reverse Sensitivity Analysis for Risk Modelling

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Silvana M. Pesenti

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2022-01-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.383700Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*Risks*'
publication_short: ''

doi: 10.3390/risks10070141

abstract: We consider the problem where a modeller conducts sensitivity analysis of
  a model consisting of random input factors, a corresponding random output of interest,
  and a baseline probability measure. The modeller seeks to understand how the model
  (the distribution of the input factors as well as the output) changes under a stress
  on the output’s distribution. Specifically, for a stress on the output random variable,
  we derive the unique stressed distribution of the output that is closest in the
  Wasserstein distance to the baseline output’s distribution and satisfies the stress.
  We further derive the stressed model, including the stressed distribution of the
  inputs, which can be calculated in a numerically efficient way from a set of baseline
  Monte Carlo samples and which is implemented in the R package SWIM on CRAN. The
  proposed reverse sensitivity analysis framework is model-free and allows for stresses
  on the output such as (a) the mean and variance, (b) any distortion risk measure
  including the Value-at-Risk and Expected-Shortfall, and (c) expected utility type
  constraints, thus making the reverse sensitivity analysis framework suitable for
  risk models.

# Summary. An optional shortened abstract.
summary: ''

tags: []

# Display this page in a list of Featured pages?
featured: false

# Links
url_pdf: ''
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Custom links (uncomment lines below)
# links:
# - name: Custom Link
#   url: http://example.org

# Publication image
# Add an image named `featured.jpg/png` to your page's folder then add a caption below.
image:
  caption: ''
  focal_point: ''
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects: ['internal-project']` links to `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []
links:
- name: URL
  url: https://doi.org/10.3390/risks10070141
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

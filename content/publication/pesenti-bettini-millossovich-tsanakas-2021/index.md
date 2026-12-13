---
title: Scenario Weights for Importance Measurement (SWIM) – an R package for sensitivity
  analysis

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Silvana M. Pesenti
- Alberto Bettini
- Pietro Millossovich
- Andreas Tsanakas

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2021-01-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.401805Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*Annals of Actuarial Science*'
publication_short: ''

doi: 10.1017/S1748499521000130

abstract: The Scenario Weights for Importance Measurement (SWIM) package implements
  a flexible sensitivity analysis framework, based primarily on results and tools
  developed by Pesenti et al. (2019). SWIM provides a stressed version of a stochastic
  model, subject to model components (random variables) fulfilling given probabilistic
  constraints (stresses). Possible stresses can be applied on moments, probabilities
  of given events, and risk measures such as Value-At-Risk and Expected Shortfall.
  SWIM operates upon a single set of simulated scenarios from a stochastic model,
  returning scenario weights, which encode the required stress and allow monitoring
  the impact of the stress on all model components. The scenario weights are calculated
  to minimise the relative entropy with respect to the baseline model, subject to
  the stress applied. As well as calculating scenario weights, the package provides
  tools for the analysis of stressed models, including plotting facilities and evaluation
  of sensitivity measures. SWIM does not require additional evaluations of the simulation
  model or explicit knowledge of its underlying statistical and functional relations;
  hence, it is suitable for the analysis of black box models. The capabilities of
  SWIM are demonstrated through a case study of a credit portfolio model.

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
  url: https://doi.org/10.1017/S1748499521000130
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

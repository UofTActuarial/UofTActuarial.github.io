---
title: A Unified Bayesian Collective Reserving Framework with Hierarchical Temporal
  Smoothing

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Hassan Abdelrahman
- Andrei Badescu
- X. Sheldon Lin

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2026-01-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.644968Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- manuscript

# Publication name and optional abbreviated publication name.
publication: '*SSRN*'
publication_short: ''

doi: 10.2139/ssrn.6410160

abstract: This paper develops a unified Bayesian reserving framework built upon the
  foundations of the Collective Reserving Model (CRM). Rather than proposing a single
  fixed specification, we introduce a modular probabilistic architecture that enables
  the principled integration of structural components commonly encountered in actuarial
  practice. These include hierarchical partial pooling across claim types, smooth
  temporal dynamics, spline-based development patterns, calendar effects, seasonal
  components, reporting--payment delay interactions, and portfolio-level risk covariates.
  By utilizing Hamiltonian Monte Carlo implemented in textttStan, all framework components
  are estimated jointly within a single coherent likelihood, allowing for a separate
  estimation of the RBNS and IBNR reserves. This unified formulation ensures full
  propagation of parameter and process uncertainty across modeling layers and yields
  robust posterior predictive distributions for reserve risk assessment. Applied to
  a large European automobile physical damage portfolio, the framework demonstrates
  a strong ability to extract stable, high-resolution signals from granular monthly
  data. A rolling-origin backtest shows that the proposed approach substantially outperforms
  traditional deterministic benchmarks. Ultimately, the results demonstrate that a
  structured Bayesian approach provides a flexible, interpretable, and practically
  effective alternative to traditional reserving models.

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
  url: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6410160
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

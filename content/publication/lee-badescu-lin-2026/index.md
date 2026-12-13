---
title: A portfolio-anchored frequency–severity behavioral risk index for trip and
  driver assessment using telematics signals

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Jongtaek Lee
- Andrei L. Badescu
- X. Sheldon Lin

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2026-01-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.662728Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*ASTIN Bulletin*'
publication_short: ''

doi: 10.1017/asb.2026.10112

abstract: In this paper, we propose a frequency--severity joint trip-level behavioral
  risk index that combines the frequency of driving patterns with a signal severity
  component reflecting how extreme such patterns are relative to a portfolio-level
  baseline. The severity is quantified through an inverse-probability penalty that
  increases with the extremeness/rarity of tail observations, not claim size. For
  high-frequency telematics data, we construct a multi-scale representation using
  the Maximal Overlap Discrete Wavelet Transform (MODWT), which preserves driving
  patterns across multiple time scales. To capture severity as tail extremeness/rarity,
  we model the portfolio distribution using a Gaussian--Uniform mixture with a layered
  tail structure, where Gaussian components describe typical driving patterns, and
  the tail is partitioned into ordered severity layers that reflect increasing extremeness.
  We develop a likelihood-based estimation procedure that makes inference feasible
  for this mixture model. The estimated severity layers are used to construct multi-layer
  tail counts (MLTCs) at the trip level, which are modeled within a Poisson--Gamma
  framework to yield a closed-form posterior risk index that jointly reflects frequency
  and severity. This conjugate structure supports sequential updating, enabling the
  construction of evolving driver-level risk profiles. Using the UAH-DriveSet controlled
  dataset, we demonstrate that the proposed index separates instructed behavioral
  states, such as textttnormal, textttaggressive, and textttdrowsy, and identifies
  high-risk trips. The proposed model improves binary classification of textttnormal
  versus textttrisky trips, with sensitivity analyses showing that its performance
  is stable with respect to the choices of hyperparameters, including the severity
  weighting function, frequency distribution, and the data thinning phase.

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
  url: 
    https://www.cambridge.org/core/journals/astin-bulletin-journal-of-the-iaa/article/portfolioanchored-frequencyseverity-behavioral-risk-index-for-trip-and-driver-assessment-using-telematics-signals/B126D1D692B1F4162C7F8D18FDAB9A63
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

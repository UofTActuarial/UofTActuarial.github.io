---
title: Fitting the Erlang mixture model to data via a GEM-CMM algorithm

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Wenyong Gui
- Rongtan Huang
- X. Sheldon Lin

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2018-01-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.351402Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*Journal of Computational and Applied Mathematics*'
publication_short: ''

doi: 10.1016/j.cam.2018.04.032

abstract: The Erlang mixture model with common scale parameter is flexible and analytically
  tractable. As such, it is a useful model to fit insurance loss data and to calculate
  quantities of interest for insurance risk management. In this paper, we propose
  a generalized expectation–maximization (GEM) algorithm along with a clusterized
  method of moments (CMM) to estimate the model parameters. The GEM algorithm not
  only estimates the mixing weights and scale parameter of the model but also estimates
  the shape parameters of the model using a local search method. The CMM method enables
  to produce quality initial estimates for the GEM algorithm. As a result, the proposed
  approach provides an efficient algorithm that can fit the model to the body and
  the tail of truncated and censored loss data well and converges fast. We examine
  the performance of the proposed approach through several simulation studies and
  apply it to fit the Erlang mixture model to two real loss data sets.

# Summary. An optional shortened abstract.
summary: ''

tags:
- Erlang mixture model
- Insurance loss data
- Generalized EM algorithm
- Clusterized method of moments
- Local search method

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
  url: https://www.sciencedirect.com/science/article/pii/S0377042718302140
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

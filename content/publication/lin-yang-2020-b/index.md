---
title: 'Fast and efficient nested simulation for large variable annuity portfolios:
  A surrogate modeling approach'

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- X. Sheldon Lin
- Shuai Yang

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2020-01-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.321669Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*Insurance: Mathematics and Economics*'
publication_short: ''

doi: 10.1016/j.insmatheco.2020.01.002

abstract: The nested-simulation is commonly used for calculating the predictive distribution
  of the total variable annuity (VA) liabilities of large VA portfolios. Due to the
  large numbers of policies, inner-loops and outer-loops, running the nested-simulation
  for a large VA portfolio is extremely time consuming and often prohibitive. In this
  paper, the use of surrogate models is incorporated into the nested-simulation algorithm
  so that the relationship between the inputs and the outputs of a simulation model
  is approximated by various statistical models. As a result, the nested-simulation
  algorithm can be run with much smaller numbers of different inputs. Specifically,
  a spline regression model is used to reduce the number of outer-loops and a model-assisted
  finite population estimation framework is adapted to reduce the number of policies
  in use for the nested-simulation. From simulation studies, our proposed algorithm
  is able to accurately approximate the predictive distribution of the total VA liability
  at a significantly reduced running time.

# Summary. An optional shortened abstract.
summary: ''

tags:
- Variable annuity portfolio
- Nested-simulation
- Surrogate modeling
- Spline regression
- Population sampling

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
  url: https://www.sciencedirect.com/science/article/pii/S0167668720300020
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

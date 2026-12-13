---
title: An Effective Bayesian GLM Approach for IBNR Claim Count Estimation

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
publishDate: '2026-12-13T19:46:11.638766Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*North American Actuarial Journal*'
publication_short: ''

doi: 10.1080/10920277.2025.2587884

abstract: 'Estimating the count of incurred but not reported (IBNR) claims is a fundamental
  challenge in loss reserving. The Chain Ladder method, a widely used macro-level
  approach, relies on aggregated claims data and provides a simple framework for reserve
  estimation. However, it can be inaccurate in many cases as it does not leverage
  detailed claims information and may introduce biases under certain conditions. To
  address these limitations, micro-level models have been developed to incorporate
  individual claim data, capturing claim occurrence and reporting dynamics more effectively.
  Recent literature has shown that these models outperform the Chain Ladder method
  in predictive accuracy. Despite their better performance, micro-level models remain
  largely unused in practice due to their computational complexity and various modeling
  challenges, such as fitting right-truncated reporting delay distributions and maximizing
  likelihood functions with interdependent components. The aim of this article is
  twofold: first, to provide a comprehensive analysis of existing micro-level models,
  and second, to propose a highly flexible Bayesian framework that builds on the Chain
  Ladder method while incorporating key micro-level elements such as temporal dynamics
  and portfolio-level covariates. Crucially, our framework is designed for practical
  adoption: Thanks to modern probabilistic programming tools like Stan and the complete,
  reproducible code provided, practitioners can readily implement and adapt the model
  without dealing with complex estimation routines. Through a case study, we demonstrate
  that our framework not only outperforms the classical Chain Ladder method but also
  surpasses micro-level models adopted in recent literature, offering a scalable,
  interpretable, and easily implementable solution for IBNR claim count estimation.'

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
  url: https://www.tandfonline.com/doi/full/10.1080/10920277.2025.2587884
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

---
title: Improving risk classification and ratemaking using mixture-of-experts models
  with random effects

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Spark C. Tseung
- Ian Weng Chan
- Tsz Chai Fung
- Andrei L. Badescu
- X. Sheldon Lin

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2023-01-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.483785Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*Journal of Risk and Insurance*'
publication_short: ''

doi: 10.1111/jori.12436

abstract: In the underwriting and pricing of nonlife insurance products, it is essential
  for the insurer to utilize both policyholder information and claim history to ensure
  profitability and proper risk management. In this paper, we apply a flexible regression
  model with random effects, called the textitMixed Logit-weighted Reduced Mixture-of-Experts,
  which leverages both policyholder information and their claim history, to categorize
  policyholders into groups with similar risk profiles, and to determine a premium
  that accurately captures the unobserved risks. Estimates of model parameters and
  the posterior distribution of random effects can be obtained by a stochastic variational
  algorithm, which is numerically efficient and scalable to large insurance portfolios.
  Our proposed framework is shown to outperform the classical benchmark models (Logistic
  and Lognormal GL(M)M) in terms of goodness-of-fit to data, while offering intuitive
  and interpretable characterization of policyholders' risk profiles to adequately
  reflect their claim history.

# Summary. An optional shortened abstract.
summary: ''

tags:
- mixture-of-experts
- random effects
- ratemaking
- risk classification
- variational inference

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
  url: https://onlinelibrary.wiley.com/doi/10.1111/jori.12436
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

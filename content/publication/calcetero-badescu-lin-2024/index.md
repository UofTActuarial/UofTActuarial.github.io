---
title: Effective experience rating for large insurance portfolios via surrogate modeling

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Sebastián Calcetero Vanegas
- Andrei L. Badescu
- X. Sheldon Lin

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2024-09-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.602505Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*Insurance: Mathematics and Economics*'
publication_short: ''

doi: 10.1016/j.insmatheco.2024.05.004

abstract: Experience rating in insurance uses a Bayesian credibility model to upgrade
  the current premiums of a contract by taking into account policyholders' attributes
  and their claim history. Most data-driven models used for this task are mathematically
  intractable, and premiums must be obtained through numerical methods such as simulation
  via MCMC. However, these methods can be computationally expensive and even prohibitive
  for large portfolios when applied at the policyholder level. Additionally, these
  computations become “black-box” procedures as there is no analytical expression
  showing how the claim history of policyholders is used to upgrade their premiums.
  To address these challenges, this paper proposes a surrogate modeling approach to
  inexpensively derive an analytical expression for computing the Bayesian premiums
  for any given model, approximately. As a part of the methodology, the paper introduces
  a emphlikelihood-based summary statistic of the policyholder's claim history that
  serves as the main input of the surrogate model and that is sufficient for certain
  families of distribution, including the exponential dispersion family. As a result,
  the computational burden of experience rating for large portfolios is reduced through
  the direct evaluation of such analytical expression, which can provide a transparent
  and interpretable way of computing Bayesian premiums.

# Summary. An optional shortened abstract.
summary: ''

tags:
- Credibility
- Surrogate modeling
- Ratemaking
- Bayesian regression
- Experience rating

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
  url: https://www.sciencedirect.com/science/article/pii/S016766872400060X
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

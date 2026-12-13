---
title: Discrimination-insensitive pricing

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Kathleen E. Miao
- Silvana M. Pesenti

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2026-01-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.674970Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- manuscript

# Publication name and optional abbreviated publication name.
publication: ''
publication_short: ''

doi: 10.48550/arXiv.2603.16720

abstract: Rendering fair prices for financial, credit, and insurance products is of
  ethical and regulatory interest. In many jurisdictions, discriminatory covariates,
  such as gender and ethnicity, are prohibited from use in pricing such instruments.
  In this work, we propose a discrimination-insensitive pricing framework, where we
  require the pricing principle to be insensitive to the (exogenously determined)
  protected covariates, that is the sensitivity of the pricing principle to the protected
  covariate is zero. We formulate and solve the optimisation problem that finds the
  nearest (in Kullback-Leibler (KL) divergence) \"pricing\" measure to the real world
  probability, such that under this pricing measure the principle is discrimination-insensitive.
  We call the solution the discrimination-insensitive measure and provide conditions
  for its existence and uniqueness. In situations when there are more than one protected
  covariates, the discrimination-insensitive pricing measure might not exist, and
  we propose a two-step procedure. First, for each protected covariate separately,
  we find the measure under which the pricing principle becomes insensitivity to that
  covariate. Second we reconcile these measures through a constrained barycentre model.
  We provide a close-form solution to this problem and give conditions for existence
  and uniqueness of the constrained barycentre pricing measure. As an intermediary
  result, we prove the representation, existence, and uniqueness of the KL barycentre
  of general probability measures, which may be of independent interest. Finally,
  in a numerical illustration, we compare our discrimination-insensitive premia and
  the constrained barycentre pricing measure with recently proposed fair premia from
  the actuarial literature.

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
- name: arXiv
  url: https://arxiv.org/abs/2603.16720
- name: URL
  url: https://arxiv.org/abs/2603.16720
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

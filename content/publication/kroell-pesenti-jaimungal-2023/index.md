---
title: Stressing dynamic loss models

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Emma Kroell
- Silvana M. Pesenti
- Sebastian Jaimungal

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2024-01-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.489774Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*Insurance: Mathematics and Economics*'
publication_short: ''

doi: 10.1016/j.insmatheco.2023.11.002

abstract: 'Stress testing, and in particular, reverse stress testing, is a prominent
  exercise in risk management practice. Reverse stress testing, in contrast to (forward)
  stress testing, aims to find an alternative but plausible model such that under
  that alternative model, specific adverse stresses (i.e. constraints) are satisfied.
  Here, we propose a reverse stress testing framework for dynamic models. Specifically,
  we consider a compound Poisson process over a finite time horizon and stresses composed
  of expected values of functions applied to the process at the terminal time. We
  then define the stressed model as the probability measure under which the process
  satisfies the constraints and which minimizes the Kullback-Leibler divergence to
  the reference compound Poisson model. We solve this optimization problem, prove
  existence and uniqueness of the stressed probability measure, and provide a characterization
  of the Radon-Nikodym derivative from the reference model to the stressed model.
  We find that under the stressed measure, the intensity and the severity distribution
  of the process depend on time and state, and hence the stressed model is not a compound
  Poisson process. We illustrate the dynamic stress testing by considering stresses
  on VaR and both VaR and CVaR jointly and provide illustrations of how the stochastic
  process is altered under these stresses. We generalize the framework to multivariate
  compound Poisson processes and stresses at times other than the terminal time. We
  illustrate the applicability of our framework by considering “what if” scenarios,
  where we answer the question: What is the severity of a stress on a portfolio component
  at an earlier time such that the aggregate portfolio exceeds a risk threshold at
  the terminal time? Furthermore, for general constraints, we propose an algorithm
  to simulate sample paths under the stressed measure, thus allowing to compare the
  effects of stresses on the dynamics of the process.'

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
  url: https://doi.org/10.1016/j.insmatheco.2023.11.002
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

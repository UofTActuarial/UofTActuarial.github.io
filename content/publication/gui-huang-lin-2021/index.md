---
title: 'Fitting multivariate Erlang mixtures to data: A roughness penalty approach'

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

date: '2021-01-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.303494Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*Journal of Computational and Applied Mathematics*'
publication_short: ''

doi: 10.1016/j.cam.2020.113216

abstract: The class of multivariate Erlang mixtures with common scale parameter has
  many desirable properties and has widely been used in insurance loss modeling. The
  parameters of a multivariate Erlang mixture are normally estimated using an expectation–maximization
  (EM) algorithm as shown in Lee and Lin (2012) and Verbelen et al. (2016). However,
  when fitting the mixture to data of high dimension, the fitted density surface is
  often not smooth (with deep peaks and valleys) and the tail fitting may also be
  rather unsatisfactory. In this paper, we propose a generalized expectation conditional
  maximization (GECM) algorithm that maximizes a penalized likelihood with a proposed
  roughness penalty. The roughness penalty is based on integrated squared second derivative
  of the density function of aggregate data, which is used in functional data analysis.
  We illustrate the performance of the proposed method through some numerical experiments
  and real data applications.

# Summary. An optional shortened abstract.
summary: ''

tags:
- Multivariate Erlang mixtures
- Truncated and censored data
- GECM algorithm
- Roughness penalty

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
  url: https://www.sciencedirect.com/science/article/pii/S0377042720305070
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

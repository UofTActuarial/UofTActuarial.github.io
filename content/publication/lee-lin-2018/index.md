---
title: Delta Boosting Machine with Application to General Insurance

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Simon C. K. Lee
- Sheldon Lin

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2018-01-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.357321Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*North American Actuarial Journal*'
publication_short: ''

doi: 10.1080/10920277.2018.1431131

abstract: In this article, we introduce Delta Boosting (DB) as a new member of the
  boosting family. Similar to the popular Gradient Boosting (GB), this new member
  is presented as a forward stagewise additive model that attempts to reduce the loss
  at each iteration by sequentially fitting a simple base learner to complement the
  running predictions. Instead of relying on the negative gradient, as is the case
  for GB, DB adopts a new measure called delta as the basis. Delta is defined as the
  loss minimizer at an observation level. We also show that DB is the optimal boosting
  member for a wide range of loss functions. The optimality is a consequence of DB
  solving for the split and adjustment simultaneously to maximize loss reduction at
  each iteration. In addition, we introduce an asymptotic version of DB that works
  well for all twice-differentiable strictly convex loss functions. This asymptotic
  behavior does not depend on the number of observations, but rather on a high number
  of iterations that can be augmented through common regularization techniques. We
  show that the basis in the asymptotic extension differs from the basis in GB only
  by a multiple of the second derivative of the log-likelihood. The multiple is considered
  to be a correction factor, one that corrects the bias toward the observations with
  high second derivatives in GB. When negative log-likelihood is used as the loss
  function, this correction can be interpreted as a credibility adjustment for the
  process variance. Simulation studies and real data application we conducted suggest
  that DB is a significant improvement over GB. The performance of the asymptotic
  version is less dramatic, but the improvement is still compelling. Like GB, DB provides
  a high transparency to users, and we can review the marginal influence of variables
  through relative importance charts and the partial dependence plots. We can also
  assess the overall model performance through evaluating the losses, lifts, and double
  lifts on the holdout sample.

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
  url: https://www.tandfonline.com/doi/full/10.1080/10920277.2018.1431131
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

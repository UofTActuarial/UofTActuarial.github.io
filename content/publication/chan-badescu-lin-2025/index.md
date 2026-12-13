---
title: Assessing driving risk through unsupervised detection of anomalies in telematics
  time series data

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Ian Weng Chan
- Andrei L. Badescu
- X. Sheldon Lin

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2025-01-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.632659Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*ASTIN Bulletin*'
publication_short: ''

doi: 10.1017/asb.2025.14

abstract: Vehicle telematics provides granular data for dynamic driving risk assessment,
  but current methods often rely on aggregated metrics (e.g., harsh braking counts)
  and do not fully exploit the rich time-series structure of telematics data. In this
  paper, we introduce a flexible framework using continuous-time hidden Markov model
  (CTHMM) to model and analyse trip-level telematics data. Unlike existing methods,
  the CTHMM models raw time-series data without predefined thresholds on harsh driving
  events or assumptions about accident probabilities. Moreover, our analysis is based
  solely on telematics data, requiring no traditional covariates such as driver or
  vehicle characteristics. Through unsupervised anomaly detection based on pseudo-residuals,
  we identify deviations from normal driving patterns---defined as the prevalent behaviour
  observed in a driver’s history or across the population---which are linked to accident
  risk. Validated on both controlled and real-world datasets, the CTHMM effectively
  detects abnormal driving behaviour and trips with increased accident likelihood.
  In real data analysis, higher anomaly levels in longitudinal and lateral accelerations
  consistently correlate with greater accident risk, with classification models using
  this information achieving ROC-AUC values as high as 0.86 for trip-level analysis
  and 0.78 for distinguishing drivers with claims. Furthermore, the methodology reveals
  significant behavioural differences between drivers with and without claims, offering
  valuable insights for insurance applications, accident analysis, and prevention.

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
    https://www.cambridge.org/core/journals/astin-bulletin-journal-of-the-iaa/article/assessing-driving-risk-through-unsupervised-detection-of-anomalies-in-telematics-time-series-data/3E84AF8926F86916929FA9BEA807DC93
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

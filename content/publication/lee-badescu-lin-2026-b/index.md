---
title: Trigger-Blind Collision Identification from Routine Vehicle Telematics Using
  Kinematic and Post-Trip Evidence

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Jongtaek Lee
- Andrei L. Badescu
- X. Sheldon Lin

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2026-12-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.692471Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- manuscript

# Publication name and optional abbreviated publication name.
publication: ''
publication_short: ''

doi: 10.48550/arXiv.2612.10073

abstract: The fleet vehicles studied here retain routine Global Positioning System
  records across trips. Separately, a threshold crossing in the onboard accelerometer
  signal, called a trigger, prompts the device to save a short high-frequency recording
  for collision assessment. A review limited to these recordings misses collisions
  on trips with no recorded trigger, even though their trip records remain available.
  We therefore propose a retrospective, trigger-blind framework that scans each trip
  using speed and acceleration derived from those records. Boosted multiple-instance
  learning produces local kinematic evidence scores from trip-level labels without
  collision-time annotations. Maximum pooling summarizes trip-level evidence and estimates
  the collision time. A ridge-logistic classifier combines kinematic evidence with
  subsequent vehicle activity relative to the preceding 90 days. In 30 train-holdout
  splits of 4,400 trigger-selected trips, the proposed framework achieves mean sensitivity
  of 80.01% and precision of 77.84%. The estimated collision time falls within 60
  seconds of the reference trigger time for 89.8% of collision-positive holdout trips.
  In a separate claim-based dataset, 76 of 118 collisions lack recorded triggers,
  limiting the maximum sensitivity of a trigger-required approach to 35.6% in this
  sample. Under an 80% training sensitivity floor, mean holdout sensitivity is 94.58%
  for triggered and 71.04% for untriggered collisions, with an overall precision of
  13.17%. These results demonstrate broader collision assessment while highlighting
  the need to improve the identification of minor collisions and control false positives.
  More complete collision-trip linkage and collision-time localization can support
  fleet safety and road-network crash analysis.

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
  url: https://arxiv.org/abs/2612.10073
- name: URL
  url: https://arxiv.org/abs/2612.10073v1
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

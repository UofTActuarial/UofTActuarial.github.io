---
title: "Trigger-Blind Collision Identification from Routine Vehicle Telematics Using Kinematic and Post-Trip Evidence"
subtitle: ''
summary: ''
authors:
- "Jongtaek Lee"
- "Andrei Badescu"
- "Sheldon Lin"
tags: []
categories: []
date: "2026-12-06"
lastmod: "2026-12-13"
featured: false
draft: false
image:
  caption: ''
  focal_point: ''
  preview_only: false
projects: []
publishDate: "2026-12-06T22:41:57Z"
publication_types:
- "3"
abstract: >-
  The fleet vehicles studied here retain routine Global Positioning System records across trips.
  Separately, a threshold crossing in the onboard accelerometer signal, called a trigger, prompts
  the device to save a short high-frequency recording for collision assessment. A review limited to
  these recordings misses collisions on trips with no recorded trigger, even though their trip
  records remain available. We therefore propose a retrospective, trigger-blind framework that scans
  each trip using speed and acceleration derived from those records. Boosted multiple-instance
  learning produces local kinematic evidence scores from trip-level labels without collision-time
  annotations. Maximum pooling summarizes trip-level evidence and estimates the collision time. A
  ridge-logistic classifier combines kinematic evidence with subsequent vehicle activity relative to
  the preceding 90 days. In 30 train-holdout splits of 4,400 trigger-selected trips, the proposed
  framework achieves mean sensitivity of 80.01% and precision of 77.84%. The estimated collision
  time falls within 60 seconds of the reference trigger time for 89.8% of collision-positive holdout
  trips. In a separate claim-based dataset, 76 of 118 collisions lack recorded triggers, limiting
  the maximum sensitivity of a trigger-required approach to 35.6% in this sample. Under an 80%
  training sensitivity floor, mean holdout sensitivity is 94.58% for triggered and 71.04% for
  untriggered collisions, with an overall precision of 13.17%. These results demonstrate broader
  collision assessment while highlighting the need to improve the identification of minor collisions
  and control false positives. More complete collision-trip linkage and collision-time localization
  can support fleet safety and road-network crash analysis.
publication: "*arXiv preprint arXiv:2612.10073*"
doi: "10.48550/arXiv.2612.10073"
url_pdf: "https://arxiv.org/pdf/2612.10073v1"
links:
- name: arXiv
  url: "https://arxiv.org/abs/2612.10073v1"
---

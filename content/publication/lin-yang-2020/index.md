---
title: Efficient dynamic hedging for large variable annuity portfolios with multiple
  underlying assets

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- X. Sheldon Lin
- Shuai Yang

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2020-01-01'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-13T19:46:11.315216Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*ASTIN Bulletin*'
publication_short: ''

doi: 10.1017/asb.2020.26

abstract: 'A variable annuity (VA) is an equity-linked annuity that provides investment
  guarantees to its policyholder and its contributions are normally invested in multiple
  underlying assets (e.g., mutual funds), which exposes VA liability to significant
  market risks. Hedging the market risks is therefore crucial in risk managing a VA
  portfolio as the VA guarantees are long-dated liabilities that may span decades.
  In order to hedge the VA liability, the issuing insurance company would need to
  construct a hedging portfolio consisting of the underlying assets whose positions
  are often determined by the liability Greeks such as partial dollar Deltas. Usually,
  these quantities are calculated via nested simulation approach. For insurance companies
  that manage large VA portfolios (e.g., 100k+ policies), calculating those quantities
  is extremely time-consuming or even prohibitive due to the complexity of the guarantee
  payoffs and the stochastic-on-stochastic nature of the nested simulation algorithm.
  In this paper, we extend the surrogate model-assisted nest simulation approach in
  Lin and Yang [(2020) textitInsurance: Mathematics and Economics, textbf91, 85–103]
  to efficiently calculate the total VA liability and the partial dollar Deltas for
  large VA portfolios with multiple underlying assets. In our proposed algorithm,
  the nested simulation is run using small sets of selected representative policies
  and representative outer loops. As a result, the computing time is substantially
  reduced. The computational advantage of the proposed algorithm and the importance
  of dynamic hedging are further illustrated through a profit and loss (P&L) analysis
  for a large synthetic VA portfolio. Moreover, the robustness of the performance
  of the proposed algorithm is tested with multiple simulation runs. Numerical results
  show that the proposed algorithm is able to accurately approximate different quantities
  of interest and the performance is robust with respect to different sets of parameter
  inputs. Finally, we show how our approach could be extended to potentially incorporate
  stochastic interest rates and estimate other Greeks such as Rho.'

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
    https://www.cambridge.org/core/product/identifier/S0515036120000264/type/journal_article
---

Add the **full text** or **supplementary notes** for the publication here using Markdown formatting.

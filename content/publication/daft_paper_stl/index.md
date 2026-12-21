---
title: "Task-Driven Sparse Latent Planning without Future World-State Supervision for Autonomous Driving"
authors:
- Shiyao Sang
date: "2026-05-30T00:00:00Z"
doi: ""

# Schedule page publish date (NOT publication's date).
publishDate: "2026-05-30T00:00:00Z"

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ["draft"]

# Publication name and optional abbreviated publication name.
publication: "None"
publication_short: ""

abstract: | 
  Recent learning-based autonomous driving planners often rely on strong structured planning priors or auxiliary supervision on future world states, such as future scene reconstruction and latent future-state alignment. We ask a direct question: does planning-oriented latent learning require auxiliary future world-state supervision, or can sparse latent bottlenecks trained only with trajectory loss discover action-relevant structure? We propose the **Sparse Task-Driven Latent (STL) Planner**, a raster-based planning framework that learns sparse planning-oriented latent representations directly from the trajectory objective. STL combines temporal raster representation, sparse latent selection, and spatiotemporal scene aggregation to organize historical motion changes, current dynamic observations, and static map structure in a compact latent space. On nuPlan, STL improves open-loop performance over RasterModel references and ablated STL variants within the matched raster-planning setting, demonstrating the effectiveness of sparse latent selection, temporal raster representation, and spatiotemporal scene aggregation. In low-data closed-loop evaluation on nuPlan val14, we further find that STL can support closed-loop planning, with qualitative case studies showing recovery, interaction-sensitive maneuvers, and attention reorganization. These results suggest that task-driven sparse latent planning is a promising direction for weakly structured, raster-based autonomous-driving planning without auxiliary future world-state supervision.

# Summary. An optional shortened abstract.
summary: "Sparse Task-Driven Latent (STL) Planner"

tags:
- Robot

featured: true

links:
# - name: Custom Link
#   url: http://example.org
url_pdf: 'https://github.com/fengmao31/fengmao31.github.io/blob/main/content/publication/daft_paper_stl/STL_research_summary.pdf'
# url_code: 'https://github.com/HugoBlox/hugo-blox-builder'
# url_dataset: '#'
# url_poster: '#'
# url_project: ''
# url_slides: ''
# url_source: '#'
# url_video: 'https://youtu.be/s_mk4BGU_Yw'

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder. 
image:
  caption: ''
  focal_point: ""
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []
# - robotaxi

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: ""
---

<!-- This work is driven by the results in my [previous paper](/publication/conference-paper/) on LLMs.

{{% callout note %}}
Create your slides in Markdown - click the *Slides* button to check out the example.
{{% /callout %}}

Add the publication's **full text** or **supplementary notes** here. You can use rich formatting such as including [code, math, and images](https://docs.hugoblox.com/content/writing-markdown-latex/). -->

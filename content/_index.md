---
# Leave the homepage title empty to use the site title
title: ''
date: 2022-10-24
type: landing

sections:
  - block: hero
    demo: false # Only display this section in the Hugo Blox Builder demo site
    content:
      title: Chao Lab
      image:
        filename: hero-lab.png
      cta:
        label: '**Download CV**'
        icon: external-link-alt
        url: https://chaofengqing.github.io/chao_lab/files/cv_CHAOFENGQING.pdf
      cta_alt:
        label: Get in touch
        url: contact
      text: |-
        **Welcome! Chao Lab is about everything related to Bayesian modeling, demography, and global health.**

        On this website, you can get to know my research and my lab.
        
        <style>
          #section-people .alert {
            display: inline-block;
            color: #dbe9f7;
            background-color: rgba(25, 118, 210, 0.18);
            border: 1px solid #1976d2;
            border-left: 4px solid #ffc857;
          }
          #section-people .alert > div:first-child::before { color: #ffc857; }
          #section-people .alert a { color: #ffc857; border-bottom: none; }
          #section-people .alert a:hover { border-bottom: 1px solid #ffc857; }
        </style>

        {{% callout note %}}
        I am hiring one postdoc. Check out the job ads <a href="https://www.cuhk.edu.cn/zh-hans/recruitment/17643" target="_blank" rel="noopener">here <i class="fas fa-external-link-alt" aria-hidden="true"></i><span class="sr-only"> (opens in a new tab)</span></a>.
        {{% /callout %}}


        <!--Custom spacing-->
        <div class="mb-3"></div>
    design:
      background:
        image:
          filename: background_cuhksz.jpg
          # Apply image filters?
          filters:
            # Darken the image? Range 0-1 where 1 is transparent and 0 is opaque.
            brightness: 0.5
          #  Image fit. Options are `cover` (default), `contain`, or `actual` size.
          size: cover
          # Image focal point. Options include `left`, `center` (default), or `right`.
          position: center
          # Use a fun parallax-like fixed background effect on desktop? true/false
          parallax: true
          # # Text color (true=light, false=dark, or remove for the dynamic theme color).
          text_color_light: true
        # gradient_end: '#1976d2'
        # gradient_start: '#004ba0'
  - block: about.biography
    id: about
    content:
      title: About
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
  - block: skills
    content:
      title: Skills
      text: ''
      # Choose a user to display skills from (a folder name within `content/authors/`)
      username: admin
    design:
      columns: '1'
      background:
        image:
          filename: background_cuhksz.jpg
          # Apply image filters?
          filters:
            # Darken the image? Range 0-1 where 1 is transparent and 0 is opaque.
            brightness: 0.8
  # - block: markdown
  #   content:
  #     title: Gallery
  #     subtitle: ''
  #     text: |-
  #       {{< gallery album="demo" >}}
  #   design:
  #     columns: '1'
  # - block: collection
  #   id: featured
  #   content:
  #     title: Featured Publications
  #     filters:
  #       folders:
  #         - publication
  #       featured_only: true
  #   design:
  #     columns: '2'
  #     view: card
  - block: collection
    content:
      title: Recent Publications
      text: |-
        {{% callout note %}}
        Quickly discover relevant content by [filtering publications](./publication/).
        {{% /callout %}}
      # Choose how many pages you would like to display (0 = all pages)
      count: 3
      filters:
        folders:
          - publication
        exclude_featured: true
    design:
      columns: '2'
      view: citation
  # - block: collection
  #   id: talks
  #   content:
  #     title: Recent & Upcoming Talks
  #     filters:
  #       folders:
  #         - talk
  #   design:
  #     columns: '2'
  #     view: compact
  # - block: collection
  #   id: posts
  #   content:
  #     title: Recent Posts
  #     subtitle: ''
  #     text: ''
  #     # Choose how many pages you would like to display (0 = all pages)
  #     count: 1
  #     # Filter on criteria
  #     filters:
  #       folders:
  #         - post
  #       author: ""
  #       category: ""
  #       tag: ""
  #       exclude_featured: false
  #       exclude_future: false
  #       exclude_past: false
  #       publication_type: ""
  #     # Choose how many pages you would like to offset by
  #     offset: 0
  #     # Page order: descending (desc) or ascending (asc) date.
  #     order: desc
  #   design:
  #     # Choose a layout view
  #     view: compact
  #     columns: '2'
  - block: tag_cloud
    content:
      title: Popular Topics
    design:
      # Minimum and maximum font sizes (1.0 = 100%).
      font_size_min: 0.7
      font_size_max: 2.0
      columns: '2'
      background:
        image:
          filename: background_cuhksz.jpg
          # Apply image filters?
          filters:
            # Darken the image? Range 0-1 where 1 is transparent and 0 is opaque.
            brightness: 0.8
            # Use a fun parallax-like fixed background effect on desktop? true/false
            parallax: true
            # # Text color (true=light, false=dark, or remove for the dynamic theme color).
            # text_color_light: true
---

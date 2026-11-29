---
# Leave the homepage title empty to use the site title
title: ""
date: 2026-04-15
type: landing

design:
  # Default section spacing
  spacing: "6rem"

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ""
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/resume.pdf
    design:
      css_class: dark
      background:
        color: black
        image:
          # Add your image background to `assets/media/`.
          filename: stacked-peaks.svg
          filters:
            brightness: 1.0
          size: cover
          position: center
          parallax: false
  - block: markdown
    content:
      title: My Story 📕
      text: |
          I am a BEng graduate in Mechatronics and Robotic Systems from Xi’an Jiaotong-Liverpool University, where I graduated with Upper Second Class Honours in July 2026. My research interests include human-computer interaction (HCI), virtual and augmented reality (VR/AR), gaze interaction, 3D user interfaces, and text entry systems.
          
            
          My research explores how people interact with immersive environments, combining interaction technique design, prototype development, empirical studies, and computational modeling.
          
            
          I am a <strong>Visiting Researcher</strong> with the [Interactive Content Design Lab](https://www.icd.riec.tohoku.ac.jp/en/) at Tohoku University, where I lead a collaboration on gaze-assisted text entry in VR. I am also a <strong>Research Assistant</strong> with the [FIT-AWE Lab](https://fitawe.github.io/) at the Hong Kong University of Science and Technology (Guangzhou), under the mentorship of [Hai-Ning Liang](https://cma.hkust-gz.edu.cn/faculty-regular/hai-ning-liang/), and a <strong>Research Intern</strong> with the HCI-Tech Lab at the Institute of Software, Chinese Academy of Sciences, under the mentorship of [Jin Huang](http://jin-huang.net/).
          
            
          My published work spans gaze interaction, 3D selection, pointing models, virtual-environment navigation, AR text entry, and VR tutorial design, with papers at <strong>ACM TOG, CHI, IEEE TVCG, ISMAR, SUI, and PACM CGIT</strong>.
          
            
          My earlier work in robotics and embedded systems includes developing a ROS2-based control framework for multi-robot coordination. This engineering background continues to inform my approach to human-centered interaction research.
          
            
          I hold an IELTS overall score of 7.0. I am actively seeking Ph.D. and research opportunities in HCI, XR, and interactive computing. For inquiries or potential opportunities, please contact me at [contact@xinan-yan.com](mailto:contact@xinan-yan.com).
          

  # - block: collection
  #   id: papers
  #   content:
  #     title: Featured Publications
  #     filters:
  #       folders:
  #         - publication
  #       featured_only: true
  #   design:
  #     view: article-grid
  #     columns: 2
  - block: collection
    id: papers
    content:
      title: Recent Publications
      text: ""
      filters:
        folders:
          - publication
        exclude_featured: false
    design:
      view: citation

  # - block: collection
  #   id: news
  #   content:
  #     title: Recent News
  #     subtitle: ''
  #     text: ''
  #     # Page type to display. E.g. post, talk, publication...
  #     page_type: post
  #     # Choose how many pages you would like to display (0 = all pages)
  #     count: 5
  #     # Filter on criteria
  #     filters:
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
  #     view: date-title-summary
  #     # Reduce spacing
  #     spacing:
  #       padding: [0, 0, 0, 0]
---

---
title: ''
summary: 'Cesare Barbera — PhD candidate working on uncertainty quantification, probabilistic calibration, conformal prediction, and human-AI decision making.'
date: 2026-10-04
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: ''
      button:
        text: Download CV
        url: uploads/resume.pdf
      headings:
        about: 'Some due introductions'
        education: ''
        interests: ''
    design:
      spacing:
        padding: ['0.5rem', '0', '1rem', '0']
        padding_sm: ['0.5rem', '1rem']
        margin: ['0', '0', '0', '0']
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: medium
        shape: circle

  - block: collection
    id: papers
    content:
      title: Selected Publications
      text: ''
      filters:
        folders:
          - publications
        featured_only: true
      archive:
        enable: true
        link: /publications/
        text: See all my papers
    design:
      view: citation

  - block: collection
    id: news
    content:
      title: News
      subtitle: ''
      text: ''
      page_type: blog
      count: 20
      filters:
        author: ''
        category: ''
        tag: ''
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ''
      offset: 0
      order: desc
    design:
      view: news-list
      spacing:
        padding: [0, 0, 0, 0]

  - block: resume-experience
    id: experience
    content:
      username: me
    design:
      date_format: 'January 2006'
      is_education_first: false

  - block: resume-awards
    id: grants-awards
    content:
      title: Grants & Awards
      username: me
---

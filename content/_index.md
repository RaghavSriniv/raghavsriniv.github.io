---
# Leave the homepage title empty to use the site title
title: ""
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: "6rem"

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      current_roles:
        internal:
          - role: "Director, Higher Diploma in Financial Analysis (DFA)"
            org: "J.E. Cairnes School of Business & Economics, University of Galway"
          - role: "Executive Committee, B.Sc. Financial Mathematics and Economics"
            org: "University of Galway"
        external:
          - role: "Executive Council"
            org: "European Association for Evolutionary Political Economy (EAEPE)"
            link: "https://eaepe.org"
          - role: "Executive Committee"
            org: "Development Macroeconomics Research Network (DevMac), India"
      text: ""
      # Show a call-to-action button under your biography? (optional)
      # button:
      #   text: Download CV
      #   url: uploads/resume.pdf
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
    id: latest
    content:
      title: 'Latest'
      text: |-
        <div class="hbb-latest-deck">
          <a class="hbb-deck-card hbb-deck-book" href="https://www.routledge.com/Violence-Against-Women-and-the-Economy-Economic-and-Social-Implications/Duvvury-Raghavendran-Scriver/p/book/9781032776897" target="_blank" rel="noopener">
            <img class="hbb-deck-cover" src="/uploads/books/vaw_cover.jpg" alt="Cover of Violence Against Women and the Economy">
            <span class="hbb-deck-body">
              <span class="hbb-deck-type">New book</span>
              <span class="hbb-deck-outlet">Routledge</span>
              <span class="hbb-deck-meta">2026</span>
              <span class="hbb-deck-sub">with Nata Duvvury and Stacey Scriver</span>
              <span class="hbb-deck-title">Violence Against Women and the Economy: Economic and Social Implications</span>
              <span class="hbb-deck-quote">&ldquo;A comprehensive volume on how violence against women impacts countries' economies and hinders development.&rdquo;<span class="hbb-deck-quote-by">Silvana Tapia Tapia, Birmingham Law School</span></span>
            </span>
            <span class="hbb-deck-arrow" aria-hidden="true">&rarr;</span>
          </a>
          <a class="hbb-deck-card hbb-deck-media" href="https://www.techinasia.com/gift/cb5dd97a106ace32764780b73981321a2df08c0ad5a19c2a413e67b46312488f" target="_blank" rel="noopener">
            <span class="hbb-deck-type">In the Media</span>
            <span class="hbb-deck-outlet">Tech in Asia</span>
            <span class="hbb-deck-meta">December 2026</span>
            <span class="hbb-deck-sub">Interview with Pranav Balakrishnan</span>
            <span class="hbb-deck-quote">&ldquo;Every API call, cloud subscription, and software license that Indian firms and government departments pay for is a payment abroad, and this bill grows as AI spreads through the economy&rdquo; &mdash; a &ldquo;permanent drain of foreign exchange&rdquo; that will weaken the rupee.</span>
            <span class="hbb-deck-arrow" aria-hidden="true">&rarr;</span>
          </a>
          <a class="hbb-deck-card hbb-deck-article" href="https://www.socialeurope.eu/spain-voted-on-rents-and-the-right-won-on-migration" target="_blank" rel="noopener">
            <span class="hbb-deck-type">Commentary</span>
            <span class="hbb-deck-outlet">Social Europe</span>
            <span class="hbb-deck-meta">December 2026</span>
            <span class="hbb-deck-title">Spain voted on rents and the right won on migration</span>
            <span class="hbb-deck-quote">&ldquo;A crisis about who owns homes became a quarrel about who deserves one.&rdquo;</span>
            <span class="hbb-deck-arrow" aria-hidden="true">&rarr;</span>
          </a>
          <a class="hbb-deck-card hbb-deck-blog" href="/post/myth-underlying-economy-ireland/">
            <span class="hbb-deck-type">Blog</span>
            <span class="hbb-deck-outlet">Personal Blog</span>
            <span class="hbb-deck-meta">December 2026</span>
            <span class="hbb-deck-title">The myth behind the 'underlying' economy in Ireland</span>
            <span class="hbb-deck-arrow" aria-hidden="true">&rarr;</span>
          </a>
          <a class="hbb-deck-card hbb-deck-paper" href="https://www.postkeynesian.net/working-papers/2626/" target="_blank" rel="noopener">
            <span class="hbb-deck-type">Working paper</span>
            <span class="hbb-deck-outlet hbb-deck-paper-title">Rethinking the Macroeconomics of IP-Hosting Economies: A Stock-Flow Consistent Framework for Ireland</span>
            <span class="hbb-deck-paper-series">Post-Keynesian Economics Society Working Paper 2626</span>
            <span class="hbb-deck-meta">November 2026</span>
            <span class="hbb-deck-quote">An IP-hosting economy can show the same multinational net worth as a conventional host, yet its foreign-financed IP assets raise national income and saving without raising residents' wealth.</span>
            <span class="hbb-deck-tags"><span class="hbb-deck-tag">Stock-flow consistent</span><span class="hbb-deck-tag">Multinationals</span><span class="hbb-deck-tag">Intellectual property</span><span class="hbb-deck-tag">GNI*</span><span class="hbb-deck-tag">Ireland</span></span>
            <span class="hbb-deck-arrow" aria-hidden="true">&rarr;</span>
          </a>
        </div>
        <p class="hbb-deck-more"><a href="/pub_engagement/">Beyond Academia</a> · <a href="/projects/">Research</a> · <a href="/post/">Blog</a></p>
    design:
      columns: '1'
  # - block: markdown
  #   content:
  #     title: 'My Research'
  #     subtitle: ''
  #     text: |-
  #       Use this area to speak to your mission. I'm a research scientist in the Moonshot team at DeepMind. I blog about machine learning, deep learning, and moonshots.

  #       I apply a range of qualitative and quantitative methods to comprehensively investigate the role of science and technology in the economy.
        
  #       Please reach out to collaborate 😃
  #   design:
  #     columns: '1'
  # - block: collection
  #   id: research
  #   content:
  #     title: Featured Publications
  #     filters:
  #       folders:
  #         - publication
  #       featured_only: true
  #   design:
  #     view: article-grid
  #     columns: 2
  # - block: collectiontest
  #   id: publications
  #   content:
  #     title: Books
  #     subtitle: aaa
  #     filters:
  #       folders:
  #         - books
  #       exclude_featured: false
  #   design:
  #     view: community/list_of_publications
  # - block: collection
  #   # id: publications
  #   content:
  #     title: Selected Journal Articles
  #     filters:
  #       folders:
  #         - articles
  #       exclude_featured: false
  #   design:
  #     view: community/list_of_publications
  # - block: collection
  #   # id: publications
  #   content:
  #     title: Selected Chapters in Books
  #     filters:
  #       folders:
  #         - chapters
  #       exclude_featured: false
  #   design:
  #     view: community/list_of_publications
  # - block: collection
  #   id: talks
  #   content:
  #     title: Recent & Upcoming Talks
  #     filters:
  #       folders:
  #         - event
  #   design:
  #     view: article-grid
  #     columns: 1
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
  # - block: cta-card
  #   demo: true # Only display this section in the Hugo Blox Builder demo site
  #   content:
  #     title: 👉 Build your own academic website like this
  #     text: |-
  #       This site is generated by Hugo Blox Builder - the FREE, Hugo-based open source website builder trusted by 250,000+ academics like you.

  #       <a class="github-button" href="https://github.com/HugoBlox/hugo-blox-builder" data-color-scheme="no-preference: light; light: light; dark: dark;" data-icon="octicon-star" data-size="large" data-show-count="true" aria-label="Star HugoBlox/hugo-blox-builder on GitHub">Star</a>

  #       Easily build anything with blocks - no-code required!
        
  #       From landing pages, second brains, and courses to academic resumés, conferences, and tech blogs.
  #     button:
  #       text: Get Started
  #       url: https://hugoblox.com/templates/
  #   design:
  #     card:
  #       # Card background color (CSS class)
  #       css_class: "bg-primary-700"
  #       css_style: ""
---

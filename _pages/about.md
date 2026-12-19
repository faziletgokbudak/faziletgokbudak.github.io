---
layout: about
title: about
permalink: /
subtitle: Postdoctoral Researcher at the University of Cambridge
cover_image: baloonview.JPG
cover_style: overlap column # banner | fade | contained | overlap | column; styles combine (column falls back to full width on phones)

profile:
  align: right
  image: profile_pic.jpg
  image_circular: true # crops the image to make it circular
  video: profile_relight_light # assets/video/profile_relight_light.*: relit photo, cut out on white (light mode); remove to go back to the photo
  video_dark: profile_relight_dark # assets/video/profile_relight_dark.*: same, on black (dark mode)
  more_info: >
    

[comment]: <> (    <p>Apple Research</p>)

[comment]: <> (    <p>Cambridge, UK</p>)

# relight_medallion: neutral # (off for now) profile photo in a cursor-lit orb, neutral (no colour tint); options: sunset|glass|frosted|chrome|gold|crystal|water|holo|amber (or 'demo' for the switcher); remove to disable
news: true # includes a list of news items
selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # social icons under the profile photo (add social_bottom: true for the large row at the end)
---

Hello, welcome to my website! 

**Research:** I am currently a postdoctoral researcher at the University of Cambridge, working at the intersection of visual computing, 3D computer vision, and machine learning. My research interests span generative models, 3D scene representations, and computational photography, with a broader interest in learning rich, realistic representations of the visual world. During my PhD in the Computer Laboratory, supervised by Prof. Cengiz Öztireli, I developed machine learning methods for image manipulation and material representations.

**Industry:** Before returning to Cambridge, I spent nearly 2 years at Apple, working on diffusion models and generative AI features for iPhone cameras 📸, including end-to-end GenAI frameworks and dataset pipelines for scene editing tasks. During my PhD, I also interned at Amazon, working with GANs on a conditional image generation task.

Outside of work, I volunteer with Women in CS initiatives and enjoy photography, running, and swimming.

I am always happy to discuss interesting research problems and collaborations. Feel free to reach out!

<h2 id="research" class="section-heading"><span>research</span><a class="section-link" href="{{ '/publications/' | relative_url }}">all publications &rarr;</a></h2>

{% include selected_papers.liquid %}

{% assign experience = site.data.cv | where: "title", "Experience" | first %}
<h2 id="experience" class="section-heading"><span>industry experience</span></h2>
<ol class="home-timeline">
  {% for content in experience.contents %}
    {% if content.institution contains 'Apple' or content.institution contains 'Amazon' %}
      <li class="tl-row">
        <div class="tl-logo">{% if content.logo %}<img src="{{ '/assets/img/logos/' | append: content.logo | relative_url }}" alt="{{ content.institution }} logo" loading="lazy" />{% endif %}</div>
        <div class="tl-body">
          <div class="tl-head">
            <h3 class="tl-title">{{ content.title }} <span class="tl-org">&middot; {{ content.institution }}</span></h3>
            <span class="tl-date">{{ content.year | replace: ' - ', ' &ndash; ' | replace: '-', '&ndash;' }}</span>
          </div>
          <ul class="tl-items">
            {% for item in content.description %}<li>{{ item }}</li>{% endfor %}
          </ul>
        </div>
      </li>
    {% endif %}
  {% endfor %}
</ol>

{% assign education = site.data.cv | where: "title", "Education" | first %}
<h2 id="education" class="section-heading"><span>education</span></h2>
<ol class="home-timeline">
  {% for content in education.contents %}
    <li class="tl-row">
      <div class="tl-logo">{% if content.logo %}<img src="{{ '/assets/img/logos/' | append: content.logo | relative_url }}" alt="{{ content.institution }} logo" loading="lazy" />{% endif %}</div>
      <div class="tl-body">
        <div class="tl-head">
          <h3 class="tl-title">{{ content.title }}{% if content.institution %} <span class="tl-org">&middot; {{ content.institution }}</span>{% endif %}</h3>
          <span class="tl-date">{{ content.year | replace: ' - ', ' &ndash; ' | replace: '-', '&ndash;' }}</span>
        </div>
        {% if content.description %}
          <ul class="tl-items">
            {% for item in content.description %}<li>{{ item }}</li>{% endfor %}
          </ul>
        {% endif %}
      </div>
    </li>
  {% endfor %}
</ol>

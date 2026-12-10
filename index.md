---
permalink: /
layout: custom-default
author_profile: true
---

<section id="about">
  <!-- Banner image (not cropped) -->
  <div class="figure-container" style="margin-bottom: 2.25rem;" data-aos="fade-in">
    <img src="{{ '/assets/images/banner_pole.JPG' | relative_url }}" alt="South Pole Station Banner" style="max-height: none;">
    <div class="figure-caption">
      <strong>Amundsen–Scott South Pole Station:</strong> On-ice deployment and calibration work with the IceCube Neutrino Observatory in Antarctica. Credits: Ilya Bodo, IceCube/NSF
    </div>
  </div>

  <div class="about-layout">
    <!-- Sticky Left Rail: Headshot + Compact Tags -->
    <aside class="about-sidebar" data-aos="fade-up">
      <img class="about-headshot" src="{{ '/assets/images/Pole_Headshot_2.png' | relative_url }}" alt="Vedant Basu">
      <div style="font-weight: 700; font-size: 1.05rem; color: #1e293b;">Vedant Basu</div>
      <div style="font-size: 0.85rem; color: #64748b; margin-top: 0.15rem;">Salt Lake City, UT</div>
      <div class="about-tag-list">
        <a href="mailto:vbasu@icecube.wisc.edu" class="research-pill" style="padding: 0.3rem 0.7rem; font-size: 0.8rem;"><i class="fas fa-envelope"></i> Email</a>
        <a href="https://github.com/vedant8" target="_blank" rel="noopener" class="research-pill" style="padding: 0.3rem 0.7rem; font-size: 0.8rem;"><i class="fab fa-github"></i> GitHub</a>
        <a href="https://www.linkedin.com/in/vedant-basu-12b87611a/" target="_blank" rel="noopener" class="research-pill" style="padding: 0.3rem 0.7rem; font-size: 0.8rem;"><i class="fab fa-linkedin"></i> LinkedIn</a>
        <a href="#cv" class="research-pill" style="padding: 0.3rem 0.7rem; font-size: 0.8rem;"><i class="fas fa-file-alt"></i> CV</a>
      </div>
    </aside>
    <!-- Right Column: Actual Story -->
    <div class="about-story" data-aos="fade-up">
      <h2 style="margin-top: 0;">Hey there, I'm Vedant</h2>
      <p>
        I’m an experimental astrophysicist and hardware tinkerer, currently working as a postdoctoral researcher at the University of Utah, Salt Lake City. Most days, I spend my time studying the cosmos, usually by designing equipment meant to survive places where nothing should, like a mile and a half beneath the South Pole.
      </p>
      <p>
        As a member of the <a href="https://icecube.wisc.edu/" target="_blank" rel="noopener">IceCube Collaboration</a>, I study ghostly particles from deep space, called neutrinos! Every second, trillions of these travel through our body, rarely interacting with anything in their path. I'm particularly interested in cosmic neutrinos from the most extreme environments in the Universe, such as supermassive black holes, neutron star mergers, or gamma ray bursts. 
      </p>
      <p>
        I’ve always been drawn to the practical side of science, taking ideas from a rough sketch to functional prototypes. A couple of field deployments to Antarctica has also sparked an active research interest in designing robust alternative energy systems built to survive off-grid remote polar environments.
      </p>
      <h3>Outside the Lab</h3>
      <p>
        Away from my workbench, I like to stay in motion, whether that’s falling off climbing walls, camping in the canyons, carving down ski slopes, or catching sunset sails across the Great Lakes. I’m also an active dancer and a fixture at local indie bookstores (tell me about your latest read!).
      </p>
      <p>
        If you want the technical side of what I build and analyze, jump down to <a href="#research">Research</a>, or check out <a href="#outreach">Outreach</a> for public talks and Polar stories.
      </p>
    </div>
  </div>
</section>

<hr class="section-divider">

{% assign section_files = "research.md,outreach.md,cv.md" | split: "," %}

{% for file in section_files %}
  {% assign p = site.pages | where: "name", file | first %}
  {% if p %}
    {{ p.content }}
    {% unless forloop.last %}<hr class="section-divider">{% endunless %}
  {% endif %}
{% endfor %}
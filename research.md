---
title: "Research"
permalink: /research/
layout: custom-default
author_profile: true
---
<section id="research">
  <h2 style="margin-top: 0;">Research</h2>
I work on large-scale data analysis and instrumentation development in high-energy astrophysics, with a focus on particle detection and signal processing. My recent collaborations include work on the [IceCube](https://icecube.wisc.edu/) Neutrino Observatory at the South Pole. I am particularly interested in measurements of the astrophysical neutrino spectrum and what this tells us about cosmic ray accelerators from a multimessenger perspective.

<div style="display: flex; flex-wrap: wrap; gap: 0.6rem; margin-bottom: 2rem;">
  <a href="#astroparticle" class="research-pill"><i class="fas fa-atom"></i> Astroparticle Physics with Cosmic Neutrinos</a>
  <a href="#instrumentation" class="research-pill"><i class="fas fa-microchip"></i> Instrumentation Development for IceCube-Gen2</a>
  <a href="#ice-calibration" class="research-pill"><i class="fas fa-camera"></i> South Pole Ice Imaging and Calibration</a>
  <a href="#solarpanels" class="research-pill"><i class="fas fa-sun"></i> Off-grid and hybrid power systems</a>
</div>

---
<div id="nobel" class="research-card" data-aos="fade-up">
  <div style="flex: 2 1 380px;">
    <div style="display: flex; align-items: flex-start; gap: 0.85rem; border-left: 4px solid #c59b27; background: #fbfaf5; border-top: 1px solid #efe9d5; border-right: 1px solid #efe9d5; border-bottom: 1px solid #efe9d5; padding: 0.85rem 1.1rem; border-radius: 0 8px 8px 0; margin-bottom: 1.25rem; font-size: 0.95rem; line-height: 1.55;">
      <img src="{{ '/assets/images/Nobel_Prize.png' | relative_url }}" alt="Nobel Prize Medal" style="width: 40px; height: 40px; object-fit: contain; flex-shrink: 0; margin-top: 2px;">
      <div>
        <span style="display: inline-block; font-weight: 700; letter-spacing: 0.04em; text-transform: uppercase; font-size: 0.78rem; color: #9a7414; margin-bottom: 0.2rem;">
          2026 Nobel Prize in Physics &bull; IceCube Collaboration
        </span><br>
        Building on the Nobel-recognized discovery of high-energy astrophysical neutrinos, led by IceCube Principal Investigator Francis Halzen, my work maps the fine spectral structure of this cosmic flux to uncover its hidden engines. For more information, read the Nobel Committee's <a href="https://www.nobelprize.org/uploads/2026/10/advanced-physicsprize2026.pdf" target="_blank" rel="noopener noreferrer">Scientific Background</a> to the 2026 Nobel Prize in Physics.
      </div>
    </div>
  </div>
</div>

---

## Astroparticle Physics with Cosmic Neutrinos

<div id="astroparticle" class="research-card" data-aos="fade-up">
  <div class="card-media">
    <div class="figure-container">
      <img src="{{ '/assets/images/EnergySpectrum.png' | relative_url }}" alt="Cosmic Neutrino Energy Spectrum">
      <div class="figure-caption">
        <strong>Spectral Curvature:</strong> IceCube's fit to neutrino spectral data, revealing deviations from a single unbroken power law. We observe that the flux is much higher than the most luminous resolved sources, implying that the bulk of neutrino sources are still unresolved. <a href="https://doi.org/10.1103/2gh9-d4q7" target="_blank" rel="noopener noreferrer">DOI</a>
      </div>
    </div>
  </div>
  <div style="flex: 2 1 380px;">
    <!-- <div style="display: flex; align-items: flex-start; gap: 0.85rem; border-left: 4px solid #c59b27; background: #fbfaf5; border-top: 1px solid #efe9d5; border-right: 1px solid #efe9d5; border-bottom: 1px solid #efe9d5; padding: 0.85rem 1.1rem; border-radius: 0 8px 8px 0; margin-bottom: 1.25rem; font-size: 0.95rem; line-height: 1.55;">
      <img src="{{ '/assets/images/Nobel_Prize.png' | relative_url }}" alt="Nobel Prize Medal" style="width: 40px; height: 40px; object-fit: contain; flex-shrink: 0; margin-top: 2px;">
      <div>
        <span style="display: inline-block; font-weight: 700; letter-spacing: 0.04em; text-transform: uppercase; font-size: 0.78rem; color: #9a7414; margin-bottom: 0.2rem;">
          2026 Nobel Prize in Physics &bull; IceCube Collaboration
        </span><br>
        Building on the Nobel-recognized discovery of high-energy astrophysical neutrinos, led by IceCube Principal Investigator Francis Halzen, my work maps the fine spectral structure of this cosmic flux to uncover its hidden engines. For more information, read the Nobel Committee's <a href="https://www.nobelprize.org/uploads/2026/10/advanced-physicsprize2026.pdf" target="_blank" rel="noopener" class="research-pill" style="padding: 0.2rem 0.65rem; font-size: 0.8rem;"><i class="fas fa-newspaper"></i> Scientific Background</a> to the 2026 Nobel Prize in Physics.
      </div>
    </div>
 -->    <p style="margin-top: 0;">
      Neutrinos are almost massless neutral particles that interact only weakly with matter, traveling through the Universe unimpeded by dust and undeflected by magnetic fields to point directly back to extreme cosmic-ray accelerators. The IceCube Neutrino Observatory instruments a cubic kilometer of deep glacial ice at the South Pole to detect the Cherenkov radiation produced by these rare interactions.
    </p>
    <p>
      My research focuses on isolating astrophysical neutrino signals in IceCube data and precision-mapping their energy spectrum and origins. Using advanced selection and modeling techniques, including machine learning methods and multidimensional likelihood estimation, my collaborators and I uncovered evidence that the cosmic neutrino spectrum deviates from a simple power law, revealing spectral curvature that constrains the radiation fields and physical environments of their sources.
    </p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem; margin-top: 1rem;">
      <a href="https://icecube.wisc.edu/" target="_blank" rel="noopener" class="research-pill"><i class="fas fa-external-link-alt"></i> IceCube Collaboration</a>
    </div>
  </div>
</div>

---

## Instrumentation Development for IceCube-Gen2

<div id="instrumentation" class="research-card" data-aos="fade-up">
  <div class="card-media">
    <div class="figure-container">
      <img src="{{ '/assets/images/LOM_deployment.JPG' | relative_url }}" alt="LOM Deployment in Antarctica">
      <div class="figure-caption">
        <strong>Long Optical Module (LOM):</strong> Candidate IceCube-Gen2 optical sensor deployed during the 2025–26 Antarctic field season. Credits: Yuya Makino, IceCube/NSF.
      </div>
    </div>
  </div>
  <div style="flex: 2 1 380px;">
    <p style="margin-top: 0;">
      I have been a lead member of a team developing new optical detector prototypes for IceCube-Gen2, a high-energy expansion to the current IceCube detector aiming to boost sensitivity to PeV-scale neutrinos and dramatically enhance neutrino source detection capabilities.
    </p>
    <p style="margin-bottom: 0;">
      I have contributed to modeling, design, testing, and firmware development for the Long Optical Module (LOM), a candidate sensor for IceCube-Gen2. These prototypes were successfully deployed during the 2025–26 IceCube Upgrade field season, providing critical in-ice validation toward full-scale Gen2 production.
    </p>
  </div>
</div>

---

## South Pole Ice Imaging and Calibration

<div id="ice-calibration" class="research-card" data-aos="fade-up">
  <div class="card-media">
    <div class="figure-container" style="max-width: 100%;">
      <img src="{{ '/assets/images/mDOM_descent.jpeg' | relative_url }}" alt="Module Deployment in Antarctica">
      <div class="figure-caption">
        <strong>In-Ice Camera Calibration:</strong> The multi-PMT mDOM descending into a South Pole borehole to map refreeze geometry. The disco-ball appearance of an mDOM is due to the 24 photomultiplier tubes (PMTs) arrayed around its surface. Credits: Yuya Makino, IceCube/NSF.
      </div>
    </div>
  </div>
  <div style="flex: 2 1 380px;">
    <p style="margin-top: 0;">
      Precision neutrino oscillation and low-energy reconstruction in the <a href="https://icecube.wisc.edu/news/press-releases/2026/02/the-icecube-neutrino-observatory-gets-a-major-upgrade-beneath-the-ice/" target="_blank" rel="noopener">IceCube Upgrade</a> require exact knowledge of sensor positions, orientations, and local optical properties in the refrozen ice. 
      I lead the image-based geometry and optical calibration of South Pole ice using cameras integrated directly into the deployed modules.
    </p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem; margin-top: 1rem;">
      <a href="https://icecube.wisc.edu/news/press-releases/2026/02/the-icecube-neutrino-observatory-gets-a-major-upgrade-beneath-the-ice/" target="_blank" rel="noopener" class="research-pill"><i class="fas fa-newspaper"></i> IceCube Upgrade Press Release (Feb 2026)</a>
    </div>
  </div>
</div>

---

## Off-Grid & Hybrid Power Systems

<div id="ice-calibration" class="research-card" data-aos="fade-up">
  <div class="card-media">
    <div class="figure-container" style="max-width: 100%;">
      <img src="{{ '/assets/images/SolarPanels.JPG' | relative_url }}" alt="Solar Panels in Antarctica">
      <div class="figure-caption">
        <strong>Hybrid Power in Antarctica:</strong> High-efficiency photovoltaic arrays augment station power capacity during the 24-hour austral summer daylight. Credits: VB, IceCube/NSF.
      </div>
    </div>
  </div>
  <div style="flex: 2 1 380px;">
    <p style="margin-top: 0;">
      Antarctica provides an ideal testbed for ruggedized off-grid and hybrid power systems that supplement existing diesel generators and reduce extreme-logistics fuel demand. Low ambient temperatures increase photovoltaic cell efficiency, while continuous 24-hour sunlight during the austral summer enables reliable power generation. I am interested in applying my field experience with polar photovoltaics to engineer resilient, autonomous power systems for remote instrumentation and off-grid sites in harsh environments.
    </p>
  </div>
</div>
</section>
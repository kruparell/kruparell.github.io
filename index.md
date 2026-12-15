---
layout: default
title: Karan Ruparell
---

<section id="about" aria-labelledby="heading-about">
  <h2 id="heading-about">About</h2>

  <p>
    I am a final-year PhD student in the <a href="https://ourresearch.reading.ac.uk/earth-system-prediction/">AFESP programme</a> at the <a href="https://research.reading.ac.uk/meteorology/people/karan-ruparell/">Department of Meteorology, University of Reading</a>, and a Visiting Scientist at the <a href="https://www.ecmwf.int/">European Centre for Medium-Range Weather Forecasts (ECMWF)</a>. My research focuses on deep learning for global and operational river discharge forecasting—building architectures that generalise across diverse catchments while incorporating local observations (<a href="https://doi.org/10.1175/AIES-D-24-0103.1">Hydra-LSTM</a>), generating temporally and spatially coherent ensemble forecasts (<a href="https://doi.org/10.22541/essoar.176798041.13131338/v2">rollout ensembles</a>, <a href="https://arxiv.org/abs/2607.03217">joint upstream runoff sampling</a>), and studying how models behave in human-regulated systems such as <a href="https://doi.org/10.5194/egusphere-2026-2909">reservoir-influenced rivers</a>. I am supervised by <a href="https://research.reading.ac.uk/meteorology/person/kieran-hunt/">Dr Kieran Hunt</a>, <a href="https://research.reading.ac.uk/meteorology/person/hannah-cloke/">Prof. Hannah Cloke</a>, <a href="https://www.ecmwf.int/en/about/who-we-are/staff-profiles/christel-prudhomme">Prof. Christel Prudhomme</a>, <a href="https://www.ecmwf.int/en/about/who-we-are/staff-profiles/florian-pappenberger">Dr Florian Pappenberger</a>, and <a href="https://www.ecmwf.int/en/about/who-we-are/staff-profiles/matthew-chantry">Dr Matthew Chantry</a>.
  </p>

  <p>
    During my PhD, I was also a Student Researcher at <a href="https://sites.research.google/floods/">Google Flood Hub</a> in Zurich (July–October 2026, supervised by Dr Grey Nearing, working on multi-country real-time hydrological data tooling and localising global flood forecasts) and a Student Trainee at <a href="https://www.riken.jp/en/">RIKEN</a> in Kobe (May–July 2026, with Dr Tristan Hascoet and Prof. Takemasa Miyoshi on the PREVENIR flash-flood early warning project), alongside research visits at <a href="https://hydro.iis.u-tokyo.ac.jp/index_en.html">Yamazaki Lab, University of Tokyo</a> as a JSPS Summer Fellow and at <a href="https://ncar.ucar.edu/">NCAR</a> in Boulder with Prof. Andy Wood.
  </p>

  <p>
    Before starting my doctorate, I completed an MMath in Mathematics and Statistics at Wadham College, University of Oxford (2023). I want my work to help operational forecasters and humanitarian agencies act earlier before floods and droughts hit; outside research, I spend my time on public speaking, media outreach, and organising charity swing dance and community events.
  </p>
</section>

<section id="updates" aria-labelledby="heading-updates">
  <h2 id="heading-updates">Updates</h2>

  <table class="updates-table" id="updates-table">
    <tbody>
      {% for item in site.data.updates %}
      <tr{% if forloop.index > 10 %} class="update-extra"{% endif %}>
        <th scope="row">{{ item.date }}</th>
        <td>{{ item.text | markdownify }}</td>
      </tr>
      {% endfor %}
    </tbody>
  </table>

  {% if site.data.updates.size > 10 %}
  <div class="updates-toggle-wrap">
    <button
      type="button"
      id="toggle-updates-btn"
      class="btn-rect"
      aria-expanded="false"
      aria-controls="updates-table"
      data-total="{{ site.data.updates.size }}"
    >Show all {{ site.data.updates.size }} updates</button>
  </div>
  {% endif %}
</section>

<section id="publications" aria-labelledby="heading-publications">
  <h2 id="heading-publications">Publications</h2>

  <ol class="pub-list">
    {% for pub in site.data.publications %}
    <li class="pub-item">
      <div class="pub-meta">
        <span class="venue-tag">{{ pub.tag }}</span>
        <span class="pub-year">{{ pub.year }}</span>
      </div>
      <div class="pub-body">
        <h3 class="pub-title">{{ pub.title }}</h3>
        <p class="pub-authors">{{ pub.authors }}</p>
        <p class="pub-venue">{{ pub.venue }}</p>
        <div class="pub-actions">
          {% for link in pub.links %}
          <a class="btn-rect" href="{{ link.url }}" target="_blank" rel="noopener">{{ link.label }}</a>
          {% endfor %}
          <button
            type="button"
            class="btn-rect"
            data-bibtex-toggle="bib-{{ pub.id }}"
            aria-expanded="false"
            aria-controls="bib-{{ pub.id }}"
          >BibTeX</button>
        </div>
        <div class="bibtex-drawer" id="bib-{{ pub.id }}" hidden>
          <div class="bibtex-drawer-header">
            <span class="bibtex-label">BibTeX</span>
            <button type="button" class="btn-rect" data-bibtex-copy="bib-code-{{ pub.id }}">Copy</button>
          </div>
          <pre id="bib-code-{{ pub.id }}">{{ pub.bibtex | escape }}</pre>
        </div>
      </div>
    </li>
    {% endfor %}
  </ol>
</section>

<section id="experience" aria-labelledby="heading-experience">
  <h2 id="heading-experience">Experience &amp; Education</h2>

  <table class="timeline-table">
    <tbody>
      {% for pos in site.data.experience.positions %}
      <tr>
        <th scope="row">{{ pos.dates }}</th>
        <td>
          <div class="timeline-heading">
            {{ pos.role }} &mdash; <a class="timeline-org" href="{{ pos.institution_url }}" target="_blank" rel="noopener">{{ pos.institution }}</a>
            <span class="timeline-location">· {{ pos.location }}</span>
          </div>
          <div class="timeline-summary">{{ pos.summary | markdownify }}</div>
        </td>
      </tr>
      {% endfor %}
    </tbody>
  </table>

  <h3 class="sub-heading">Education</h3>

  <table class="timeline-table">
    <tbody>
      {% for edu in site.data.experience.education %}
      <tr>
        <th scope="row">{{ edu.dates }}</th>
        <td>
          <div class="timeline-heading">
            {{ edu.degree }} &mdash; <a class="timeline-org" href="{{ edu.institution_url }}" target="_blank" rel="noopener">{{ edu.institution }}</a>
            <span class="timeline-location">· {{ edu.location }}</span>
          </div>
          <div class="timeline-summary">{{ edu.summary | markdownify }}</div>
        </td>
      </tr>
      {% endfor %}
    </tbody>
  </table>
</section>

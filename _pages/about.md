---
layout: about
title: about
permalink: /
subtitle: Operations Research · Mathematical Optimization · Applied AI
description: Danny D'Agostino, PhD — Lead Data Scientist and operations research specialist based in Singapore.
profile:
  align: right
  image: my_pic.jpg
  image_circular: false
news: False
latest_posts: False
selected_papers: False
social: true
---

<section class="home-section" aria-labelledby="interests-heading">
  <h2 id="interests-heading">Research interests</h2>
  <div class="interest-grid">
    <div class="interest-item"><span class="interest-index">01</span><div><h3>Mathematical optimization</h3><p>Combinatorial models and large-scale decision problems.</p></div></div>
    <div class="interest-item"><span class="interest-index">02</span><div><h3>Global optimization</h3><p>Deterministic algorithms for complex objective functions.</p></div></div>
    <div class="interest-item"><span class="interest-index">03</span><div><h3>Optimization under uncertainty</h3><p>Decision-making in uncertain environments.</p></div></div>
    <div class="interest-item"><span class="interest-index">04</span><div><h3>Machine learning</h3><p>Explainable AI and supervised dimensionality reduction.</p></div></div>
  </div>
</section>

<section class="home-section" aria-labelledby="research-heading">
  <div class="section-heading">
    <h2 id="research-heading">Featured research</h2>
    <a href="{{ '/publications/' | relative_url }}">All publications <span aria-hidden="true">↗</span></a>
  </div>
  <div class="research-grid">
    <article class="research-card">
      <div class="research-visual" role="img" aria-label="Conceptual illustration of adaptive rectangular partitioning and sampled points in a two-dimensional objective landscape">
        <svg viewBox="0 0 400 164" xmlns="http://www.w3.org/2000/svg" aria-hidden="true" focusable="false">
          <defs><clipPath id="halo-plot-clip"><rect x="86" y="13" width="228" height="138" rx="2"/></clipPath></defs>
          <g clip-path="url(#halo-plot-clip)">
            <rect x="86" y="13" width="228" height="138" fill="currentColor" opacity=".035"/>
            <g fill="none" stroke="currentColor" stroke-width="1.15" opacity=".42">
              <ellipse cx="222" cy="78" rx="24" ry="13" transform="rotate(-28 222 78)"/><ellipse cx="222" cy="78" rx="46" ry="25" transform="rotate(-28 222 78)"/><ellipse cx="222" cy="78" rx="70" ry="39" transform="rotate(-28 222 78)"/><ellipse cx="222" cy="78" rx="95" ry="54" transform="rotate(-28 222 78)"/><ellipse cx="222" cy="78" rx="123" ry="71" transform="rotate(-28 222 78)"/>
            </g>
            <rect x="200" y="59" width="38" height="23" fill="currentColor" opacity=".12"/>
            <g fill="none" stroke="currentColor" stroke-width=".85" opacity=".68"><path d="M86 13H314V151H86Z M162 13V151 M238 13V151 M162 59H238 M162 105H238 M200 59V105 M200 82H238 M219 59V82"/></g>
            <g fill="currentColor" opacity=".7"><circle cx="124" cy="82" r="2.8"/><circle cx="200" cy="36" r="2.8"/><circle cx="181" cy="82" r="2.8"/><circle cx="200" cy="128" r="2.8"/><circle cx="276" cy="82" r="2.8"/><circle cx="219" cy="94" r="2.8"/><circle cx="209.5" cy="70.5" r="2.8"/></g>
            <circle cx="228.5" cy="70.5" r="7" fill="none" stroke="currentColor" stroke-width="1.2"/><circle cx="228.5" cy="70.5" r="3.6" fill="currentColor"/>
          </g>
          <g fill="none" stroke="currentColor" stroke-width="1" opacity=".38"><path d="M72 151H327 M86 157V6"/></g>
          <g fill="currentColor" font-size="9" opacity=".85"><text x="328" y="154">x₁</text><text x="74" y="12">x₂</text></g>
        </svg>
      </div>
      <p class="research-kicker">Journal of Global Optimization · 2026</p>
      <h3>Adaptive Lipschitzian Global Optimization</h3>
      <p>A deterministic global optimization algorithm that adaptively estimates local Lipschitz constants to improve search efficiency.</p>
      <div class="research-links"><a href="https://doi.org/10.1007/s10898-025-01555-9">Read paper ↗</a><a href="https://github.com/dannyzx/HALO">Source code ↗</a></div>
    </article>
    <article class="research-card">
      <div class="research-visual" role="img" aria-label="Conceptual illustration of a two-dimensional active subspace, with data points projected onto a principal direction">
        <svg viewBox="0 0 400 164" xmlns="http://www.w3.org/2000/svg" aria-hidden="true" focusable="false">
          <path d="M97 127H312 M108 139V22" fill="none" stroke="currentColor" stroke-width="1" opacity=".38"/>
          <g transform="translate(205 78) rotate(-27)">
            <ellipse rx="91" ry="29" fill="currentColor" opacity=".055"/>
            <ellipse rx="91" ry="29" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" opacity=".35"/>
            <g stroke="currentColor" stroke-dasharray="3 3" stroke-width="1" opacity=".38">
              <path d="M-76 -8V0 M-58 16V0 M-46 -17V0 M-27 11V0 M-12 -21V0 M7 14V0 M25 -11V0 M43 18V0 M56 -9V0 M75 7V0"/>
            </g>
            <path d="M-112 0H113 M106 -5L113 0 106 5" fill="none" stroke="currentColor" stroke-width="1.7"/>
            <g fill="currentColor" opacity=".28"><circle cx="-76" r="2.7"/><circle cx="-58" r="2.7"/><circle cx="-46" r="2.7"/><circle cx="-27" r="2.7"/><circle cx="-12" r="2.7"/><circle cx="7" r="2.7"/><circle cx="25" r="2.7"/><circle cx="43" r="2.7"/><circle cx="56" r="2.7"/><circle cx="75" r="2.7"/></g>
            <g fill="currentColor" opacity=".8"><circle cx="-76" cy="-8" r="3.3"/><circle cx="-58" cy="16" r="3.3"/><circle cx="-46" cy="-17" r="3.3"/><circle cx="-27" cy="11" r="3.3"/><circle cx="-12" cy="-21" r="3.3"/><circle cx="7" cy="14" r="3.3"/><circle cx="25" cy="-11" r="3.3"/><circle cx="43" cy="18" r="3.3"/><circle cx="56" cy="-9" r="3.3"/><circle cx="75" cy="7" r="3.3"/></g>
          </g>
          <g fill="currentColor" font-size="9" opacity=".85"><text x="314" y="130">x₁</text><text x="96" y="20">x₂</text><text x="306" y="28">w₁</text></g>
        </svg>
      </div>
      <p class="research-kicker">Neural Networks · 2024</p>
      <h3>Interpretable Neural Networks and Active Subspaces</h3>
      <p>A machine learning framework for supervised dimensionality reduction and feature importance estimation using Gaussian radial basis functions.</p>
      <div class="research-links"><a href="https://doi.org/10.1016/j.neunet.2024.106335">Read paper ↗</a><a href="https://github.com/dannyzx/GRBF-NNs">Source code ↗</a></div>
    </article>
  </div>
</section>

<section class="home-section" aria-labelledby="experience-heading">
  <h2 id="experience-heading">Professional experience</h2>
  <div class="experience-list">
    <div class="experience-item"><span class="institution-mark mark-sia" aria-hidden="true">SIA</span><div class="experience-copy"><h3>Singapore Airlines</h3><p>Lead Data Scientist</p></div><span class="experience-period">Dec 2026 – Present</span></div>
    <div class="experience-item"><span class="institution-mark mark-swat" aria-hidden="true">SWAT</span><div class="experience-copy"><h3>SWAT Mobility</h3><p>Data Scientist</p><p>Production optimization systems, mathematical modeling, solver design and scalable Python implementation.</p></div><span class="experience-period">Mar 2025 – Dec 2026</span></div>
    <div class="experience-item"><span class="institution-mark mark-nus" aria-hidden="true">NUS</span><div class="experience-copy"><h3>National University of Singapore</h3><p>Research Fellow</p><p>Machine learning, optimization, forecasting and interpretable AI.</p></div><span class="experience-period">Mar 2022 – Feb 2025</span></div>
    <div class="experience-item"><span class="institution-mark mark-cnr" aria-hidden="true">CNR</span><div class="experience-copy"><h3>National Research Council of Italy (CNR)</h3><p>Machine Learning Researcher</p><p>Bayesian recurrent neural networks for multivariate time series forecasting, applied to ship motion prediction.</p></div><span class="experience-period">Dec 2021 – Apr 2022</span></div>
    <div class="experience-item"><span class="institution-mark mark-huawei" aria-hidden="true">HW</span><div class="experience-copy"><h3>Huawei Research</h3><p>Machine Learning Research Intern</p><p>Machine learning for high-dimensional time series, combining deep learning, feature selection and optimization.</p></div><span class="experience-period">Sep 2020 – Mar 2021</span></div>
  </div>
</section>

<section class="home-section" aria-labelledby="education-heading">
  <h2 id="education-heading">Education</h2>
  <div class="experience-list">
    <div class="experience-item"><span class="institution-mark mark-sapienza" aria-hidden="true">S</span><div class="experience-copy"><h3>PhD in Operations Research</h3><p>Sapienza University of Rome</p><p><em>Thesis: A Lipschitzian Global Optimization Algorithm and Machine Learning for Fluid Dynamics</em></p></div><span class="experience-period">2017–2020</span></div>
    <div class="experience-item"><span class="institution-mark mark-sapienza" aria-hidden="true">S</span><div class="experience-copy"><h3>MSc in Management Engineering</h3><p>Sapienza University of Rome</p><p><em>Thesis: Non-Linear Dimensionality Reduction Models for Simulation-based Design Optimization</em></p></div><span class="experience-period">2014–2017</span></div>
    <div class="experience-item"><span class="institution-mark mark-sapienza" aria-hidden="true">S</span><div class="experience-copy"><h3>BSc in Engineering / Industrial Management</h3><p>Sapienza University of Rome</p><p><em>Thesis: A Combinatorial Optimization Model for the Hub Location Problem</em></p></div><span class="experience-period">2010–2014</span></div>
  </div>
</section>

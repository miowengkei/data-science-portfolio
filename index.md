---
layout: default
title: Mio Weng Kei — data science portfolio
description: Data science portfolio of Mio Weng Kei, Master's student at the University of Macau. City-scale bike-share analysis, demand forecasting, and reproducible pipelines.
---

<section class="hero">
  <div class="wrap">
    <p class="eyebrow">Data science portfolio · University of Macau</p>
    <h1>Mio Weng Kei</h1>
    <p class="lede">I work on city-scale movement data — where it is messy, geospatial, and close enough to a real decision that being wrong has a cost.</p>

    <div class="hero-meta">
      <span>Master's student, University of Macau</span>
      <span class="dot" aria-hidden="true">·</span>
      <span>CISC7204 Data Science</span>
      <span class="dot" aria-hidden="true">·</span>
      <span>Macao</span>
    </div>

    <div class="stats" aria-label="Selected numbers">
      <div class="stat"><b>212,680</b><span>trips reconstructed from 441,350 raw lock events</span></div>
      <div class="stat"><b>2.85&nbsp;M</b><span>GPS fixes parsed and cleaned across five mornings</span></div>
      <div class="stat"><b>2.73</b><span>MAE on a held-out future day, bikes per fence per 30&nbsp;min</span></div>
    </div>
  </div>
</section>

<section class="section" id="project">
  <div class="wrap">
    <div class="section-head">
      <h2>Project showcase</h2>
      <p class="note">CISC7204 semester project · Class B, Team 02</p>
    </div>

    <div class="showcase">
      <div class="showcase-text">
        <p class="badge">Completed</p>
        <h3>The 8&nbsp;a.m. tide: shared bicycles in Xiamen</h3>

        <p><strong>Research question.</strong> Every weekday morning a free-floating bike-share fleet drains out of residential edges and piles up downtown. How is that net flow distributed across the city's 10,517 electronic fences, how much further must a rebalancing van drive than the straight line, and can tomorrow's demand be forecast fence by fence?</p>

        <p><strong>What the figure shows.</strong> Each marker is one electronic fence, coloured by its morning tidal index. Over five weekdays <strong>1,075 fences lose bicycles</strong> (red) and <strong>1,049 gain them</strong> (blue); only 781 stay close to balance. The pattern is a fine mosaic rather than a downtown-versus-suburb split, and it reverses between 08:00 and 08:30 — which is why rebalancing is a routing problem, not a one-way shuttle.</p>

        <dl class="facts">
          <dt>Repository</dt>
          <dd><a href="https://github.com/miowengkei/data-science-project">github.com/miowengkei/data-science-project</a></dd>
          <dt>Data</dt>
          <dd>441,350 lock events · 2,849,243 GPS fixes · 10,517 fences (Zenodo, CC BY-NC 4.0)</dd>
          <dt>Stack</dt>
          <dd>Python · pandas · SciPy · scikit-learn · networkx · folium</dd>
        </dl>

        <div class="actions">
          <a class="btn" href="https://github.com/miowengkei/data-science-project">Code and results</a>
          <a class="btn btn--ghost" href="project.html">Read the case study →</a>
        </div>
      </div>

      <figure class="showcase-figure">
        <img src="assets/img/fig_tidal_map.png" alt="Scatter map of Xiamen electronic fences, sized by total flow and coloured red for net sources and blue for net sinks.">
        <figcaption>Morning tidal index by fence, 06:00–10:00 over five weekdays. Red fences lose bicycles, blue fences gain them; radius scales with total flow.</figcaption>
      </figure>
    </div>
  </div>
</section>

<section class="section">
  <div class="wrap">
    <div class="section-head">
      <h2>Two more findings, in pictures</h2>
      <p class="note">Both from the same project repository.</p>
    </div>

    <div class="fig-row">
      <figure>
        <img src="assets/img/fig_omega_dist.png" alt="Histogram and CDF of the detour factor omega, with mean 1.493 and the borrowed value 1.529 marked.">
        <figcaption><strong>A borrowed constant was wrong for most rides.</strong> The study this project reproduces assumed a detour factor of 1.529 taken from earlier work. Measured on 29,668 reconstructed rides, the mean is 1.493 and 73.5% of rides fall below 1.529 — the assumption overstates the cost of rebalancing for most journeys.</figcaption>
      </figure>
      <figure>
        <img src="assets/img/fig_pred_scatter.png" alt="Predicted versus actual pickups per fence per 30 minutes, for out-of-fold days and for the held-out future day.">
        <figcaption><strong>The forecast is useful but shy at the peak.</strong> Predicted against actual pickups per fence per 30 minutes. On a day the model never saw, MAE is 2.734 bicycles (R² 0.704); the busiest cells are systematically under-predicted, which a dispatcher needs to know before trusting the number.</figcaption>
      </figure>
    </div>
  </div>
</section>

<section class="section" id="work">
  <div class="wrap">
    <div class="section-head">
      <h2>Coursework behind it</h2>
      <p class="note">Two assignment repositories.</p>
    </div>

    <div class="cards--split">
      <a class="card" href="assignment-01.html">
        <div class="card-body">
          <p class="card-kicker">Assignment 01 · Regression</p>
          <h3>From a CSV to a model I can defend</h3>
          <p>Twelve notebooks working the full path: import, wrangling, EDA, simple and multiple regression, polynomial terms, Ridge and Lasso, and cross-validated selection — ending with a King County house-price model.</p>
          <div class="card-foot">
            <div class="tags"><span class="tag">pandas</span><span class="tag">scikit-learn</span><span class="tag">seaborn</span></div>
            <span class="arrow">See the work →</span>
          </div>
        </div>
      </a>

      <a class="card" href="assignment-02.html">
        <div class="card-body">
          <p class="card-kicker">Assignment 02 · Visualisation</p>
          <h3>Charts that survive a second look</h3>
          <p>Ten notebooks of chart craft — line, area, histogram, box, scatter, bubble, waffle, word cloud, regression plots, choropleths and Folium maps — closing with a Matplotlib, Seaborn and Folium final project.</p>
          <div class="card-foot">
            <div class="tags"><span class="tag">Matplotlib</span><span class="tag">Seaborn</span><span class="tag">Folium</span><span class="tag">Plotly</span></div>
            <span class="arrow">See the work →</span>
          </div>
        </div>
      </a>
    </div>
  </div>
</section>

<section class="section" id="about">
  <div class="wrap two-col">
    <div class="prose">
      <h2>About</h2>
      <p>Most of what I know, I learned by rebuilding things from scratch. In the Xiamen project that meant writing point-in-polygon tests on matplotlib's path object because geopandas was not installed, and checking the first four bytes of every “CSV” after discovering that all of them were really Excel workbooks.</p>
      <p>I care about the gap between a number that looks good and a number that is true. The demand model fits the training data with an R² of 0.78; across held-out days it reaches 0.43. I report the second number, and explain why the first one is not the interesting one.</p>
      <p>What I want this site to show is not only the results, but the judgement behind them: choosing a date-grouped validation split so tomorrow is never used to predict today, measuring a detour factor on trajectory geometry rather than assuming it, and writing down the limitations before someone else finds them.</p>
    </div>

    <aside class="sidebox" aria-label="Technical skills">
      <h3>Technical skills</h3>
      <dl>
        <dt>Analysis</dt><dd>pandas, NumPy, SciPy, scikit-learn</dd>
        <dt>Visual</dt><dd>Matplotlib, Seaborn, Plotly, Folium, Dash</dd>
        <dt>Methods</dt><dd>regression, cross-validation, bootstrap, spatial autocorrelation</dd>
        <dt>Data</dt><dd>CSV, Excel, HDF5, ZIP archives, caching layers</dd>
        <dt>Tools</dt><dd>Jupyter, Git, GitHub Pages</dd>
      </dl>
    </aside>
  </div>
</section>

<section class="section" id="contact">
  <div class="wrap prose">
    <h2>Contact</h2>
    <p>The quickest way to reach me is email: <a href="mailto:mc564464@um.edu.mo">mc564464@um.edu.mo</a>. Code and notebooks live on <a href="https://github.com/miowengkei">GitHub</a>.</p>
    <div class="actions">
      <a class="btn" href="cv.html">Read my CV</a>
      <a class="btn btn--ghost" href="project.html">Start with the bike-share study</a>
    </div>
  </div>
</section>

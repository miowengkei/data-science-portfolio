---
layout: default
title: Assignment 02 — charts that survive a second look
description: Ten notebooks on data visualisation: Matplotlib, Seaborn, Plotly, Folium, geospatial maps, waffle charts, word clouds and regression plots.
---

  <article>

    <section class="hero">
      <div class="wrap">
        <p class="eyebrow">Assignment 02 · Data visualisation</p>
        <h1>Charts that survive a second look</h1>
        <p class="lede">Ten notebooks of chart craft — from a single line plot to interactive maps — closing with a final project where the choice of chart, not the choice of library, does the work.</p>
        <div class="hero-meta">
          <span>Matplotlib · Seaborn · Plotly · Folium</span><span class="dot" aria-hidden="true">·</span>
          <span>Autumn 2026</span>
        </div>
        <div class="actions">
          <a class="btn" href="https://github.com/miowengkei/cisc7204-assignment-02">Notebooks on GitHub</a>
          <a class="btn btn--ghost" href="https://github.com/miowengkei/cisc7204-assignment-02/blob/main/notebooks/09-final-project-visualisation.ipynb">Open the final project →</a>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="wrap two-col">
        <div class="prose">
          <h2>Why this assignment mattered</h2>
          <p>It is easy to produce a chart that is technically correct and practically useless: a pie chart with nine slices, a bar chart with a truncated axis, a map with no scale. This assignment is the opposite discipline — every notebook asks not only <em>can you draw it</em> but <em>should you</em>.</p>
          <p>By the end I had a working vocabulary of encodings: position for precise comparison, length for ranking, area and colour only for magnitude, and small multiples when the honest answer is "it depends on the group".</p>
        </div>

        <aside class="sidebox" aria-label="Assignment facts">
          <h3>At a glance</h3>
          <dl>
            <dt>Notebooks</dt><dd>10</dd>
            <dt>Libraries</dt><dd>Matplotlib, Seaborn, Plotly, Folium, Dash</dd>
            <dt>Chart types</dt><dd>line, area, histogram, bar, pie, box, scatter, bubble, waffle, word cloud, regression, choropleth, marker map</dd>
            <dt>Final project</dt><dd>Matplotlib, Seaborn and Folium on one dataset</dd>
          </dl>
        </aside>
      </div>
    </section>

    <section class="section">
      <div class="wrap">
        <h2 style="font-family:'Iowan Old Style',Georgia,serif;font-weight:600;">The ten notebooks</h2>
        <div class="table-wrap">
          <table>
            <caption>Executed notebooks with outputs, in the <code>cisc7204-assignment-02</code> repository.</caption>
            <thead>
              <tr><th scope="col">#</th><th scope="col">Notebook</th><th scope="col">What it demonstrates</th></tr>
            </thead>
            <tbody>
              <tr><td>01</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-02/blob/main/notebooks/01-pandas-preprocessing.ipynb">Pre-processing with pandas</a></td><td>Selecting, filtering, grouping and reshaping a dataset before anything is drawn.</td></tr>
              <tr><td>02</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-02/blob/main/notebooks/02-matplotlib-line-plots.ipynb">Line plots</a></td><td>Time on the x-axis, labels, legends, line styles, and why a line implies continuity.</td></tr>
              <tr><td>03</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-02/blob/main/notebooks/03-area-histogram-bar.ipynb">Area, histogram and bar charts</a></td><td>Stacked area for composition over time, histograms for distribution, bars for categories.</td></tr>
              <tr><td>04</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-02/blob/main/notebooks/04-pie-box-scatter-bubble.ipynb">Pie, box, scatter and bubble plots</a></td><td>When a pie is acceptable, reading a box plot, and encoding a third variable with size.</td></tr>
              <tr><td>05</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-02/blob/main/notebooks/05-matplotlib-direct.ipynb">Direct Matplotlib</a></td><td>Figure and axes objects, subplots, gridspec — control without the pandas wrapper.</td></tr>
              <tr><td>06</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-02/blob/main/notebooks/06-waffle-wordcloud-regression.ipynb">Waffle, word cloud and regression plots</a></td><td>Unit charts, text as data, and regression plots with confidence bands.</td></tr>
              <tr><td>07</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-02/blob/main/notebooks/07-geospatial-maps.ipynb">Geospatial visualisation</a></td><td>Choropleths and marker maps with Folium, GeoJSON joins, and sensible colour ramps.</td></tr>
              <tr><td>08</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-02/blob/main/notebooks/08-plotly-basics.ipynb">Plotly basics</a></td><td>Interactive figures, hover information, and when interactivity earns its file size.</td></tr>
              <tr><td>09</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-02/blob/main/notebooks/09-final-project-visualisation.ipynb">Final project</a></td><td>One dataset, several encodings: static Matplotlib, statistical Seaborn, spatial Folium.</td></tr>
              <tr><td>10</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-02/blob/main/notebooks/10-practice-wildfire-australia.ipynb">Practice project — Australian wildfires</a></td><td>Area charts over time, regional comparison, and mapping fire extent.</td></tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="wrap prose">
        <h2>Three rules I now apply without thinking</h2>
        <ul>
          <li><strong>Start the axis at zero when the mark is a length or an area.</strong> Bars and bubbles carry meaning in their size; truncating them is a lie. Lines may be truncated, because they encode position, not magnitude.</li>
          <li><strong>Every chart needs one sentence of caption stating what the reader should notice.</strong> If I cannot write that sentence, the chart is decoration.</li>
          <li><strong>Colour is the last variable to add, not the first.</strong> A greyscale version that still reads correctly is the sign the encoding is sound.</li>
        </ul>

        <div class="actions">
          <a class="btn" href="https://github.com/miowengkei/cisc7204-assignment-02">All notebooks</a>
          <a class="btn btn--ghost" href="index.html#work">Back to work</a>
        </div>
      </div>
    </section>

  </article>

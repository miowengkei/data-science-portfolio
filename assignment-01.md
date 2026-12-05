---
layout: default
title: Assignment 01 — from a CSV to a model I can defend
description: Twelve notebooks covering data import, wrangling, exploratory analysis, regression, regularisation and cross-validated model selection on King County house prices.
---

  <article>

    <section class="hero">
      <div class="wrap">
        <p class="eyebrow">Assignment 01 · Applied data science labs</p>
        <h1>From a CSV to a model I can defend</h1>
        <p class="lede">Twelve notebooks that walk the whole path — import, wrangle, look, fit, regularise, validate — and end with a house-price model for a fictional real-estate trust.</p>
        <div class="hero-meta">
          <span>Python · pandas · scikit-learn · seaborn</span><span class="dot" aria-hidden="true">·</span>
          <span>Autumn 2026</span>
        </div>
        <div class="actions">
          <a class="btn" href="https://github.com/miowengkei/cisc7204-assignment-01">Notebooks on GitHub</a>
          <a class="btn btn--ghost" href="https://github.com/miowengkei/cisc7204-assignment-01/blob/main/notebooks/11-final-project-king-county.ipynb">Open the final project →</a>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="wrap two-col">
        <div class="prose">
          <h2>What the assignment covers</h2>
          <p>Five teaching modules, each with a guided laboratory and an unguided practice laboratory, plus two project notebooks. The guided labs introduce a technique on a small dataset; the practice labs repeat it on a different one, which is where the skill actually forms — the second time, nobody tells you which column is the target.</p>
          <p>The final project is a real-estate brief: a trust wants to buy residential property in King County, Washington, and needs to know <em>what drives price</em> and <em>what it should pay</em>. It uses 21,613 sales from 2014–2015 and asks for a defensible model rather than a high score.</p>
        </div>

        <aside class="sidebox" aria-label="Assignment facts">
          <h3>At a glance</h3>
          <dl>
            <dt>Notebooks</dt><dd>12 (10 labs + 2 projects)</dd>
            <dt>Datasets</dt><dd>auto, laptops, used cars, insurance, King County housing</dd>
            <dt>Methods</dt><dd>imputation, binning, correlation, simple and multiple OLS, polynomial features, Ridge, Lasso, cross-validation</dd>
            <dt>Final model</dt><dd>Ridge on log price, test R² ≈ 0.70</dd>
          </dl>
        </aside>
      </div>
    </section>

    <section class="section">
      <div class="wrap">
        <h2 style="font-family:'Iowan Old Style',Georgia,serif;font-weight:600;">The twelve notebooks</h2>
        <div class="table-wrap">
          <table>
            <caption>Each row links to the executed notebook, outputs included, in the <code>cisc7204-assignment-01</code> repository.</caption>
            <thead>
              <tr><th scope="col">#</th><th scope="col">Notebook</th><th scope="col">What it demonstrates</th></tr>
            </thead>
            <tbody>
              <tr><td>01</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-01/blob/main/notebooks/01-importing-datasets.ipynb">Importing datasets</a></td><td>Reading CSV with and without headers, dtype control, <code>head</code>/<code>dtypes</code>/<code>describe</code>.</td></tr>
              <tr><td>02</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-01/blob/main/notebooks/02-importing-datasets-laptops.ipynb">Importing datasets — practice</a></td><td>The same inspection workflow on laptop pricing, unaided.</td></tr>
              <tr><td>03</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-01/blob/main/notebooks/03-data-wrangling.ipynb">Data wrangling</a></td><td>Missing-value detection, drop versus impute, <code>replace</code>, <code>astype</code>, binning continuous price into bands.</td></tr>
              <tr><td>04</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-01/blob/main/notebooks/04-data-wrangling-practice.ipynb">Data wrangling — practice</a></td><td>Same operations on laptops, deciding the imputation rule myself.</td></tr>
              <tr><td>05</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-01/blob/main/notebooks/05-exploratory-data-analysis.ipynb">Exploratory data analysis</a></td><td>Correlation matrices, <code>groupby</code> summaries, box plots, <code>value_counts</code>, pivot tables.</td></tr>
              <tr><td>06</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-01/blob/main/notebooks/06-eda-laptops.ipynb">EDA — practice</a></td><td>Descriptive statistics and plots for a second dataset.</td></tr>
              <tr><td>07</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-01/blob/main/notebooks/07-model-development.ipynb">Model development</a></td><td>Simple linear regression, slope and intercept by hand, multiple regression, polynomial features, R² and MSE.</td></tr>
              <tr><td>08</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-01/blob/main/notebooks/08-model-development-practice.ipynb">Model development — practice</a></td><td>Fitting and interpreting a price model on a fresh dataset.</td></tr>
              <tr><td>09</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-01/blob/main/notebooks/09-model-evaluation.ipynb">Model evaluation and refinement</a></td><td>Train/test split, cross-validation, overfitting, Ridge and Lasso, grid search.</td></tr>
              <tr><td>10</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-01/blob/main/notebooks/10-model-evaluation-practice.ipynb">Model evaluation — practice</a></td><td>Selecting a model on held-out data and justifying the choice.</td></tr>
              <tr><td>11</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-01/blob/main/notebooks/11-final-project-king-county.ipynb">Final project — King County</a></td><td>End-to-end: cleaning, feature engineering, model comparison, Ridge/Lasso, coefficient interpretation.</td></tr>
              <tr><td>12</td><td><a href="https://github.com/miowengkei/cisc7204-assignment-01/blob/main/notebooks/12-practice-project-insurance.ipynb">Practice project — insurance cost</a></td><td>The same pipeline on medical insurance charges.</td></tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="wrap prose">
        <h2>What I take from it</h2>
        <p>The final project has 21,613 rows and a target that is heavily skewed: a handful of waterfront estates pull the mean far above the median. Modelling log price instead of price fixes most of that, and it also changes how the coefficients should be read — a unit change in a feature multiplies price rather than adding to it.</p>
        <p>Three habits came out of this assignment and stayed with me:</p>
        <ul>
          <li><strong>Inspect before you transform.</strong> The <code>floors</code> column contains 1.5 and 2.5; a model that assumes integers will silently round them away.</li>
          <li><strong>Regularise, then look at the coefficients.</strong> Ridge and Lasso do not just improve the score, they tell you which features are redundant. Ridge on the log target reaches a test R² of about 0.70 on 3,242 held-out homes; the interesting part is which predictors shrink.</li>
          <li><strong>A test score is a claim about the future.</strong> A cross-validated mean with a spread is a weaker, more useful statement than a single best number.</li>
        </ul>

        <div class="actions">
          <a class="btn" href="https://github.com/miowengkei/cisc7204-assignment-01">All notebooks</a>
          <a class="btn btn--ghost" href="index.html#work">Back to work</a>
        </div>
      </div>
    </section>

  </article>

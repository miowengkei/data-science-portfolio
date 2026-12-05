---
layout: default
title: The 8 a.m. tide: shared bicycles in Xiamen — Mio Weng Kei
description: Case study: reconstructing 212,680 bike-share trips from 441,350 lock events to measure tidal imbalance, rebalancing cost, community structure and next-day demand in Xiamen.
---

  <article>

    <section class="hero">
      <div class="wrap">
        <p class="eyebrow">Semester project · CISC7204 · Class B, Team 02</p>
        <h1>The 8&nbsp;a.m. tide: shared bicycles in Xiamen</h1>
        <p class="lede">Every weekday morning, a city's shared bicycles drain out of its residential edges and pile up downtown. This project asks how big that tide is, what it costs to push back, and whether tomorrow can be predicted from today.</p>
        <div class="hero-meta">
          <span>Python 3.11</span><span class="dot" aria-hidden="true">·</span>
          <span>pandas · NumPy · SciPy · scikit-learn · folium</span><span class="dot" aria-hidden="true">·</span>
          <span>December 2026</span>
        </div>
        <div class="actions">
          <a class="btn" href="https://github.com/miowengkei/data-science-project">Code and results on GitHub</a>
          <a class="btn btn--ghost" href="https://github.com/miowengkei/data-science-project/blob/main/report/CISC7204-ClassB-Team02-FinalReport.pdf">Read the full report (PDF)</a>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="wrap two-col">
        <div class="prose">
          <h2>The question</h2>
          <p>A dockless bike-share operator in Xiamen published five weekday mornings of data: every lock and unlock event, the GPS traces of the bicycles, the polygons of the 10,517 electronic fences where a bicycle is allowed to end a trip, and hourly weather. The fleet is free-floating, so the useful unit is not the bicycle but the <em>fence</em>: a small polygon of pavement that either gains bicycles or loses them.</p>
          <p>We split the brief into four questions, ordered so that each answer feeds the next:</p>
          <ol>
            <li>How is net inflow and outflow distributed across fences, and how does the pattern evolve through the morning?</li>
            <li>How much further must a rebalancing van drive than the straight line between a pickup and a drop-off — and is that penalty constant?</li>
            <li>Which fences belong together, so that a single van route can serve a whole group?</li>
            <li>Can next-day demand per fence be forecast from history, time of day and weather?</li>
          </ol>
        </div>

        <aside class="sidebox" aria-label="Project facts">
          <h3>At a glance</h3>
          <dl>
            <dt>Team</dt><dd>Six students, Class B Team 02</dd>
            <dt>My part</dt><dd>Reporter and liaison; pipeline runs, validation and figure production</dd>
            <dt>Data</dt><dd>441,350 lock events · 10,517 fences · 2,849,243 GPS fixes · 144 weather rows</dd>
            <dt>Stack</dt><dd>Python, pandas, SciPy, scikit-learn, networkx, folium</dd>
            <dt>Source</dt><dd>Zenodo, CC BY-NC 4.0 (10.5281/zenodo.17415891)</dd>
          </dl>
        </aside>
      </div>
    </section>

    <section class="section">
      <div class="wrap prose">
        <h2>Two surprises before any modelling</h2>
        <p>The archive looks ordinary and is not. Every file with a <code>.csv</code> extension is in fact an Office Open XML workbook — the byte stream begins with <code>PK\x03\x04</code>. A loader that trusts the extension fails on line one, so the pipeline sniffs the container and dispatches to the right reader. The trajectory files also contain clock times only; the date lives in the filename, and reading them naively silently stacks five days on top of each other.</p>
        <p>The second surprise is the geometry. Fences are stored as closed five-vertex rings in <code>[longitude, latitude]</code> order, and about a third of trip endpoints fall outside every polygon. Rather than drop them, we accept an endpoint if it is inside a fence or within 50&nbsp;m of one, which lifts the match rate to <strong>67.07%</strong>. That number is a limitation, not a footnote: a third of the trips are assigned to the nearest plausible fence, and every downstream count inherits that error.</p>

        <div class="pull">A model is only as honest as the join that feeds it. We report the 67% match rate on the first page of the report rather than in an appendix.</div>
      </div>
    </section>

    <section class="section">
      <div class="wrap prose">
        <h2>Results</h2>

        <h3>1 · The tide is real, and it reverses at half past eight</h3>
        <p>Of the 2,905 fences with at least 20 movements in the morning window, <strong>1,075 are net sources</strong> and <strong>1,049 are net sinks</strong>; 781 are close to balanced. The two extremes are a residential fence that loses 707 bicycles across five mornings (<code>HUBINZHONGLU0_L_1</code>, tidal index +0.905) and a commercial one that gains 508 (<code>WANGHAILU0_R_1</code>, −0.898).</p>
        <p>The pattern is spatially clustered but not dramatically so: Moran's I on a 500&nbsp;m distance band is <strong>0.123</strong> (999 permutations, p&nbsp;=&nbsp;0.001). Sources and sinks sit next to each other rather than forming two clean halves of the city — which matters for routing, because a van rarely has to cross town empty.</p>
      </div>

      <div class="wrap">
        <figure>
          <img src="assets/img/fig_tidal_map.png" alt="Scatter map of Xiamen fences, sized by total flow and coloured red for net sources and blue for net sinks.">
          <figcaption>Morning tidal index by fence, 06:00–10:00 over five weekdays. Marker radius scales with total flow; red fences lose bicycles, blue fences gain them. The tide is a fine-grained mosaic, not a downtown-versus-suburb split.</figcaption>
        </figure>

        <figure>
          <img src="assets/img/fig_tidal_evolution.png" alt="Small-multiple maps showing how the source-sink pattern shifts half-hour by half-hour from 06:00 to 10:00.">
          <figcaption>The tidal index slot by slot. Fences reporting movement rise from 207 at 06:00 to 3,034 at 08:00–08:30 and thin out again after 09:00; the peak slots are dominated by net sources (red).</figcaption>
        </figure>
      </div>
    </section>

    <section class="section">
      <div class="wrap prose">
        <h3>2 · A rebalancing van drives 1.5 times the straight-line distance</h3>
        <p>For 29,668 rides with usable geometry we measured a detour factor ω — the ratio of path length along the GPS trace to the straight-line distance between pickup and drop-off. The mean is <strong>1.493</strong> (95% bootstrap CI 1.487–1.500) and the median 1.299: half of all rides are at least 30% longer than the crow flies, and a routing engine that assumes straight-line distance will understate driving time by roughly a third.</p>
        <p>The paper this project reproduces borrowed ω = 1.529 from Ballou (2002) rather than measuring it. Measured on the actual traces, <strong>73.5% of rides fall below that borrowed value</strong>: the constant overstates the detour for most journeys, and the mean of 1.493 is dragged up by a thin tail.</p>
        <p>More useful than either headline number is that ω is not a constant. Grouping rides by zone and by hour-of-day rejects equality of means at p&nbsp;=&nbsp;1.47×10<sup>−12</sup> and p&nbsp;=&nbsp;4.09×10<sup>−4</sup>. A fixed detour penalty would be wrong in a way that is invisible unless you test for it.</p>
      </div>

      <div class="wrap">
        <figure>
          <img src="assets/img/fig_omega_dist.png" alt="Distribution of the detour factor omega with mean 1.49 and median 1.30 marked.">
          <figcaption>Measured ω over 29,668 reconstructed rides. Green is our mean (1.493), orange our median (1.299), red the borrowed 1.529 the study assumed; the empirical CDF shows 73.5% of rides below it. The tail runs to 3.6.</figcaption>
        </figure>
      </div>
    </section>

    <section class="section">
      <div class="wrap prose">
        <h3>3 · Seven communities, and a partition that beats the baseline</h3>
        <p>Treating fences as nodes and morning flows as weighted edges, a Louvain partition with a resolution scan settles on <strong>seven communities</strong> at modularity <strong>0.716</strong>, against 0.642 for the study's published partition. The communities are geographically contiguous — each colour occupies one part of the city — whereas the baseline partition overlaps heavily and even contains a community of four fences. Mean absolute net-flow imbalance inside a community falls from 0.087 to 0.023, which is the number an operator cares about: fewer vans crossing between groups.</p>
      </div>

      <div class="wrap">
        <figure>
          <img src="assets/img/fig_community_map.png" alt="Map of Xiamen fences coloured by the seven Louvain communities.">
          <figcaption>Louvain communities at modularity 0.716 (left) against the study's baseline (right), both on the same 2,761 fences. Our partition gives seven contiguous regions; the baseline fragments the city and produces one four-fence community.</figcaption>
        </figure>
      </div>
    </section>

    <section class="section">
      <div class="wrap prose">
        <h3>4 · A forecast that is useful, and honest about the gap</h3>
        <p>The target is pickups per fence per 30-minute cell, restricted to the 405 fences with enough history to be modelled in every fold. Features are deliberately boring: community, hour, day of week, half-hour slot, the same cell's counts earlier the same day, the previous day, and a historical mean, plus weather as a control. The model is a histogram gradient-boosted regressor (300 iterations, learning rate 0.06, 31 leaves, L2 = 1.0).</p>
        <p>Validation is <strong>leave-one-day-out</strong>: five folds, each holding out an entire date. That is the honest test, because a random split would let the model see 09:30 on the same morning it is predicting 10:00. Pooled out-of-fold MAE is <strong>3.730</strong> bicycles per cell (R² 0.430, r 0.670). On the last day, 25 December, held out entirely as a future date, MAE is <strong>2.734</strong> and R² 0.704.</p>
        <p class="note" style="font-size:.85rem;color:#5d6773;">One bookkeeping detail, because the two numbers look inconsistent if you compare this page with the figure: the 3.730 pools all five folds, while the left-hand panel below shows only the four training days (MAE 3.970), keeping 25 December aside as the future test day. Both are in <code>results/model_metrics.json</code>.</p>
        <p>Feature importance is unambiguous: the historical mean for that cell carries almost all the signal (MAE increase 3.12), the same-day lag adds 0.97, and weather contributes almost nothing. Rain matters for total demand, but it does not change <em>where</em> the bicycles go.</p>
      </div>

      <div class="wrap">
        <div class="fig-row">
          <figure>
            <img src="assets/img/fig_pred_scatter.png" alt="Scatter of predicted versus actual pickup counts for the held-out day.">
            <figcaption>Predicted against actual pickups, per fence per 30 minutes. Left: the four training days, out of fold. Right: the future day, 25 December. The model follows the bulk of the distribution and under-predicts the busiest cells — a regression to the mean a dispatcher should know about.</figcaption>
          </figure>
          <figure>
            <img src="assets/img/fig_feature_importance.png" alt="Bar chart of permutation feature importance in MAE increase.">
            <figcaption>Permutation importance. History dominates; weather variables are controls, not causes.</figcaption>
          </figure>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="wrap prose">
        <h2>What I would do differently</h2>
        <ul>
          <li><strong>Five mornings is not a season.</strong> Any claim about weekday behaviour rests on five days in December 2020, one of which was rainy. The weather coefficients are confounded with the day of week and are reported as controls only.</li>
          <li><strong>The 67% endpoint match is the weakest link.</strong> A proper solution snaps to the fence network along the street graph, not to the nearest polygon within 50&nbsp;m.</li>
          <li><strong>Validate on more than one future day.</strong> The 25 December result is a single draw; the fold-to-fold spread (MAE 2.73 to 6.23) is the more informative number.</li>
          <li><strong>Ship the rebalancing solver, not just its inputs.</strong> ω and the communities are ingredients for a vehicle-routing problem that this project stops short of solving.</li>
        </ul>

        <h2>Reproduce it</h2>
        <p>The repository ships the pipeline module, the derived tables and every figure. The raw archive is not redistributed; download it from Zenodo, unzip it next to <code>xm_core.py</code>, and the loader will find it. Every derived number on this page is traceable to a JSON file in <code>results/</code>.</p>

        <div class="actions">
          <a class="btn" href="https://github.com/miowengkei/data-science-project">Repository</a>
          <a class="btn btn--ghost" href="https://github.com/miowengkei/data-science-project/blob/main/results/model_metrics.json">model_metrics.json</a>
          <a class="btn btn--ghost" href="index.html#work">Back to work</a>
        </div>
      </div>
    </section>

  </article>

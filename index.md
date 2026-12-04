---
layout: default
title: Tang I Choi | Data Science Portfolio
---
<header class="hero">
  <div class="wrap">
    <nav aria-label="Portfolio">
      <a class="brand" href="#top">Tang I Choi</a>
      <a href="#semester-project">Semester project</a>
      <a href="#assignments">Coursework</a>
      <a href="https://github.com/mc63151-code">GitHub</a>
    </nav>
    <div class="intro" id="top">
      <div>
        <p class="eyebrow">University of Macau · CISC7204</p>
        <h1>Data Science<br>Portfolio</h1>
        <p>I’m Tang I Choi, a graduate student in Artificial Intelligence. I use Python to examine real-world data, check what the results support and communicate findings through visualization.</p>
      </div>
      <section class="skills" aria-labelledby="skills-title">
        <h2 id="skills-title">Technical skills</h2>
        <ul>
          <li>Python, pandas and NumPy</li>
          <li>Data cleaning and exploratory analysis</li>
          <li>Matplotlib, Seaborn, Plotly and Folium</li>
          <li>Jupyter, Git and GitHub Pages</li>
        </ul>
      </section>
    </div>
  </div>
</header>

<main class="wrap">
  <section id="semester-project" aria-labelledby="guangzhou-title">
    <p class="eyebrow">Assignment 03 · Semester project</p>
    <div class="feature">
      <div class="feature-copy">
        <p class="status">Completed · Class A, Team 02</p>
        <h2 id="guangzhou-title">E-bike Governance in Guangzhou</h2>
        <p class="question">Which governance problems and reported events recur in Xiaohongshu discussions about e-bikes in Guangzhou?</p>
        <p>Our team analyzed 20,314 annotated records. I sampled and manually annotated records for quality review.</p>
        <p><strong>Findings.</strong> Competition with motor traffic led governance pain-point labels (16.8%). Impoundment or official penalties led event and outcome labels (55.1%).</p>
        <p><strong>Limitation.</strong> The results describe discussions from one platform. Multiple posts can refer to the same incident.</p>
        <a class="button" href="https://github.com/mc63151-code/data-science-project/tree/main/Guangzhou-Ebike-Governance">Project code and data</a>
      </div>
      <div class="feature-figure">
        <figure>
          <a href="images/governance-pain-points.png"><img src="images/governance-pain-points.png" alt="Competition with motor traffic ranks first among 12 governance pain points, followed by insufficient infrastructure for non-motorized traffic."></a>
          <figcaption>Share of 8,856 governance pain-point label assignments.</figcaption>
        </figure>
        <details>
          <summary>Speaker and stance Sankey diagram</summary>
          <figure>
            <a href="images/speaker-stance.png"><img loading="lazy" src="images/speaker-stance.png" width="3600" height="1592" alt="Sankey diagram showing how speaker types connect to stances on e-bike governance. Residents and e-bike owners form the largest speaker groups."></a>
            <figcaption>20,337 speaker–stance pairs across 20,314 records.</figcaption>
          </figure>
        </details>
      </div>
    </div>
  </section>

  <section id="assignments" aria-labelledby="assignments-title">
    <p class="eyebrow">Assignments 01 and 02</p>
    <h2 id="assignments-title">Coursework</h2>
    <div class="coursework">
      <article class="card">
        <p class="status">Assignment 01 · Completed</p>
        <h3>Chicago Traffic Crash Severity Analysis</h3>
        <p class="question">Which conditions were associated with severe crashes in Chicago in 2024–2025?</p>
        <p>Of the crashes with a recorded severity, 3,312 (1.50%) involved fatal or incapacitating injury. This descriptive analysis uses police reports and is limited to the two-year study period.</p>
        <figure>
          <a href="severe_rate_weather_lighting.png"><img loading="lazy" src="severe_rate_weather_lighting.png" alt="Severe crash rates grouped by weather and lighting conditions"></a>
          <figcaption>Severe-crash rate by weather and lighting.</figcaption>
        </figure>
        <div class="links">
          <a href="https://github.com/mc63151-code/CISC7204-MC631517-2026GitHub/tree/main/cisc7204-Assgn01-2026-MC631517">Coursework files</a>
          <a href="https://github.com/mc63151-code/data-science-project/blob/main/Chicago_Traffic_Crash_Severity_Analysis.ipynb">Analysis notebook</a>
        </div>
        <details>
          <summary>Weekday and hour chart</summary>
          <a href="severe_rate_weekday_hour.png"><img loading="lazy" src="severe_rate_weekday_hour.png" alt="Severe crash rate by weekday and hour"></a>
        </details>
      </article>
      <article class="card">
        <p class="status">Assignment 02 · Completed</p>
        <h3>Visualizing Severe Crash Patterns in Chicago</h3>
        <p class="question">How did severe crashes and injuries vary by time, environment and road-user type?</p>
        <p>In this pair project with Tan Min Fai, pedestrians had the highest severe-involvement rate among road users (13.61%). Missing severity labels were excluded from rate calculations.</p>
        <figure>
          <a href="monthly_crashes_and_severe_rate.png"><img loading="lazy" src="monthly_crashes_and_severe_rate.png" alt="Monthly crash counts and severe crash rates in Chicago during 2024 and 2025"></a>
          <figcaption>Monthly crash count and severe-crash rate.</figcaption>
        </figure>
        <div class="links">
          <a href="https://github.com/mc63151-code/CISC7204-MC631517-2026GitHub/tree/main/cisc7204-Assgn02-2026-MC631517">Coursework files</a>
          <a href="https://github.com/mc63151-code/data-science-project/tree/main/Chicago-Severe-Crash-Visualization">Pair project</a>
        </div>
        <details>
          <summary>Additional Chicago charts</summary>
          <a href="lighting_weather_severe_rate_heatmap.png"><img loading="lazy" src="lighting_weather_severe_rate_heatmap.png" alt="Heatmap of severe crash rates by lighting and weather"></a>
          <a href="speed_limit_units_boxplots.png"><img loading="lazy" src="speed_limit_units_boxplots.png" alt="Posted speed limits and units involved by crash severity"></a>
          <a href="person_severe_injury_rates.png"><img loading="lazy" src="person_severe_injury_rates.png" alt="Severe injury rates by age group and road-user type"></a>
        </details>
      </article>
    </div>
    <p class="links"><a href="https://github.com/mc63151-code/CISC7204-MC631517-2026GitHub/tree/main/cisc7204-BonusAssgn03-2026-MC631517">Bonus Assignment 03 · pandas notebooks</a></p>
  </section>
</main>

<footer class="wrap">
  <span>Tang I Choi · CISC7204</span>
  <a href="https://github.com/mc63151-code/data-science-project">Project repository</a>
</footer>

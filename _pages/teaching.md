---
layout: page
title: teaching
permalink: /teaching/
description: Turning "wait, how does this work?" into "oh, that actually makes sense!" — one class at a time.
nav: true
nav_order: 4
_styles: |
  .teaching-quotes {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 1rem;
    margin: 1.5rem 0 2.25rem;
  }
  .teaching-quote-card {
    padding: 1rem 1.2rem;
    border-left: 3px solid var(--global-theme-color);
    background: var(--global-card-bg-color);
    border-radius: 0 6px 6px 0;
  }
  .teaching-quote-card p {
    margin: 0 0 0.45rem;
    font-style: italic;
    font-size: 0.94rem;
    color: var(--global-text-color);
  }
  .teaching-quote-card span {
    display: block;
    font-size: 0.82rem;
    color: var(--global-text-color-light);
  }
  .teaching-timeline {
    margin: 1.25rem 0 2rem;
  }
  .tl-row {
    display: grid;
    grid-template-columns: 155px 1fr;
    gap: 0 1.5rem;
  }
  .tl-date {
    text-align: right;
    font-size: 0.85rem;
    color: var(--global-text-color-light);
    padding-top: 0.15rem;
    font-variant-numeric: tabular-nums;
  }
  .tl-body {
    position: relative;
    padding-left: 1.5rem;
    padding-bottom: 2rem;
    border-left: 1px solid var(--global-divider-color);
  }
  .tl-row:last-child .tl-body {
    border-left-color: transparent;
    padding-bottom: 0.5rem;
  }
  .tl-dot {
    position: absolute;
    left: -5.5px;
    top: 0.38rem;
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background: var(--global-bg-color);
    border: 2px solid var(--global-divider-color);
  }
  .tl-dot-active {
    background: var(--global-theme-color);
    border-color: var(--global-theme-color);
  }
  .tl-dot-recent {
    border-color: var(--global-theme-color);
  }
  .tl-role {
    font-size: 1.02rem;
    font-weight: 600;
    color: var(--global-text-color);
    margin-bottom: 0.15rem;
  }
  .tl-meta {
    font-size: 0.9rem;
    color: var(--global-theme-color);
    margin-bottom: 0.45rem;
  }
  .tl-text,
  .tl-list {
    font-size: 0.94rem;
    color: var(--global-text-color-light);
    line-height: 1.6;
    margin: 0;
  }
  .tl-list {
    padding-left: 1.15rem;
  }
  .tl-list li + li {
    margin-top: 0.3rem;
  }
  @media (max-width: 600px) {
    .tl-row {
      grid-template-columns: 1fr;
    }
    .tl-date {
      text-align: left;
      padding-left: 1.5rem;
      padding-bottom: 0.25rem;
      border-left: 1px solid var(--global-divider-color);
    }
  }
---

<div class="teaching-quotes">
<div class="teaching-quote-card">
<p>"Teaching is the greatest act of optimism."</p>
<span>— Colleen Wilcox</span>
</div>
<div class="teaching-quote-card">
<p>"Good teaching is more a giving of right questions than a giving of right answers."</p>
<span>— Josef Albers</span>
</div>
</div>

#### Teaching Timeline

<div class="teaching-timeline">
<div class="tl-row">
<div class="tl-date">May – Jun 2026</div>
<div class="tl-body">
<span class="tl-dot tl-dot-active"></span>
<div class="tl-role">University Teaching Fellow (Course Instructor)</div>
<div class="tl-meta">University of Regina · CS 110 – Programming and Problem Solving (Spring Term)</div>
<p class="tl-text">Taught the undergraduate programming section, delivered structured lectures and live coding walkthroughs, and supported first-year students in building problem-solving confidence.</p>
</div>
</div>

<div class="tl-row">
<div class="tl-date">Jan – Dec 2025</div>
<div class="tl-body">
<span class="tl-dot tl-dot-recent"></span>
<div class="tl-role">Lab Instructor, Teaching Assistant &amp; CTL Research Assistant</div>
<div class="tl-meta">University of Regina</div>
<ul class="tl-list">
<li><strong>CS 110 – Programming and Problem Solving:</strong> Lab Instructor (Jan – Jun 2025, Sep – Dec 2025)</li>
<li><strong>CS 372 – Software Engineering:</strong> Teaching Assistant, Supplementary (Sep – Dec 2025)</li>
<li><strong>Centre for Teaching and Learning:</strong> Research Assistant (2025) — institutional research, data analysis, and structured academic documentation</li>
</ul>
</div>
</div>

<div class="tl-row">
<div class="tl-date">Sep 2024 – Apr 2025</div>
<div class="tl-body">
<span class="tl-dot"></span>
<div class="tl-role">Teaching Assistant</div>
<div class="tl-meta">University of Regina</div>
<ul class="tl-list">
<li><strong>CS 320 – Introduction to Artificial Intelligence</strong></li>
<li><strong>CS 301 – Digital Systems Architecture</strong></li>
</ul>
</div>
</div>

<div class="tl-row">
<div class="tl-date">Jan 2019 – Dec 2021</div>
<div class="tl-body">
<span class="tl-dot"></span>
<div class="tl-role">Lecturer</div>
<div class="tl-meta">Daffodil International University</div>
<ul class="tl-list">
<li><strong>Core CS Courses Taught:</strong> Programming, Data Structures, Algorithms, and Computer Networks</li>
<li><strong>Teaching Innovation &amp; Training:</strong> Trained faculty on online teaching tools and methodologies, designed effective teaching training programs, and managed LMS course delivery</li>
</ul>
</div>
</div>
</div>

---

#### Teaching Philosophy

My approach focuses on making complex computer science concepts intuitive through clear mental models, practical examples, and hands-on lab practice. I aim to create a classroom where students feel comfortable asking questions, experimenting, and turning theory into working code.

- **Open Interactive Teaching Tool:** [cpp-thinker-lab](https://github.com/dmmehedi/cpp-thinker-lab) — interactive C++ exercises and concept practice.

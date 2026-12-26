---
layout: page
title: homepage
date: 2022-11-16 13:35:10
---
<br>
<div align="center">
  <!-- Avatar Image (use a circular image file) -->
  <img src="about-me/avatar_image.png" alt="Avatar" width="130" height="130" style="border-radius: 15px;">
</div>

<div style="display: flex; justify-content: center; align-items: center; gap: 20px; padding: 15px; border-radius: 8px;">
  <div style="display: flex; align-items: center;">
    <img src="about-me/icons-twitter.png" alt="Twitter" width="20" height="20" style="vertical-align: middle;">
    <!-- <a href="https://x.com/Hazel_1024201" style="margin-left: 5px; font-family: Arial, sans-serif; color: #333; text-decoration: none;">Twitter</a> -->
     <a href="https://x.com" style="margin-left: 5px; font-family: Arial, sans-serif; color: #333; text-decoration: none;">Twitter</a>
  </div>
  
  <div style="display: flex; align-items: center;">
    <img src="about-me/icons-linkedin.png" alt="LinkedIn" width="20" height="20" style="vertical-align: middle;">
    <a href="https://www.linkedin.com/in/hzliu/" style="margin-left: 5px; font-family: Arial, sans-serif; color: #333; text-decoration: none;">LinkedIn</a>
  </div>
  
  <div style="display: flex; align-items: center;">
    <img src="about-me/icons-github.png" alt="GitHub" width="20" height="20" style="vertical-align: middle;">
    <a href="https://github.com/muchengl" style="margin-left: 5px; font-family: Arial, sans-serif; color: #333; text-decoration: none;">Github</a>
  </div>
</div>

<div align="center">
  <p><strong>Hello! I'm Hanzhong Liu 👋</strong></p>
  <p>I'm a Software Engineer on LinkedIn’s Traffic Infrastructure team, working on large-scale traffic management, distributed gateways, and AI-driven infrastructure.</p>
  <p>My research interests lie in distributed systems, LLM agents, and Μεταφυσικά.</p>
  <p>Outside of work, I enjoy coding, spending time with cats 🐱, photography 📷, cycling 🚴, and hiking 🥾.</p>
</div>

---

<h1>Resume</h1>

<h2>Education</h2>

<div>
    <strong>Texas A&M University</strong>
    <span style="float: right;">2023.09 - 2025.05</span><br>
    Master's, Computer Science
    <span style="float: right;">Texas, USA</span><br><br>
</div>

<div>
    <strong>Tianjin University of Science & Technology</strong>
    <span style="float: right;">2019.09 - 2023.06</span><br>
    Bachelor's, Internet of Things Engineering<br><br>
</div>

<h2>Work Experiences</h2>

<div>
    <strong>LinkedIn</strong>
    <span style="float: right;">Bellevue, US</span><br>
    <div style="display: flow-root;">
        Software Engineer, Systems Infrastructure
        <span style="float: right;">From 2025.07</span>
    </div>
    <ul>
        <li>Build and maintain LinkedIn’s edge proxy fleet (Envoy, HAProxy, and Apache Traffic Server), which supports 10 million QPS.</li>
        <li>Led the development of an AI-driven platform for routing validation and automated remediation using production traffic replay and mirroring.</li>
        <li>Led development of a compiler that translates one set of routing rules into configurations for multiple gateways.</li>
    </ul>
    Software Engineer Intern – LiX Team
    <span style="float: right;">2024.05 - 2024.08</span><br><br>
</div>

<!-- <div>
    <strong>LinkedIn</strong> -->
   
<!-- </div> -->

<div>
    <strong>ByteDance</strong>
    <span style="float: right;">2023.04 - 2023.08</span><br>
    <div style="display: flow-root;">
        Software Engineer Intern – GPU Cluster Management &amp; Scheduling
        <span style="float: right;">Beijing, CN</span>
    </div>
    <ul>
        <li>Worked on a scheduler that allocates resources across hyperscale GPU clusters.</li>
        <li>Designed a workload replay tool and a simulator to compare scheduling decisions across policies using production traces.</li>
        <li>Built a safeguard that blocks anomalous resource updates to prevent cascading scheduling failures.</li>
    </ul>
</div>

<div>
    <strong>Amazon</strong>
    <span style="float: right;">2022.05 - 2022.09</span><br>
    Software Development Engineer Intern – Device OS
    <span style="float: right;">Beijing, CN</span><br><br>
</div>

<div>
    <strong>HiRain Technologies</strong>
    <span style="float: right;">2021.07 - 2021.09</span><br>
    Software Engineer Intern – AE New Energy Division
    <span style="float: right;">Tianjin, CN</span><br><br>
</div>

<h2>Research & Projects</h2>

<div>
    <strong>Research on LLM Agent Systems</strong>
    <span style="float: right;">2024.08 - 2025.02</span><br>
    - Built Workflow Retrieval & Execution Engine for LLM Agent<br>
    - Researched programming languages for Multi-Agent programming<br><br>
</div>

<div>
    <strong>SyntaxFlow</strong>
    <span style="float: right;">2024.05 - 2024.08</span><br>
    SyntaxFlow is a parallel code AST analysis framework which provides flow-style APIs such as <code>search()</code>, <code>map()</code>, <code>filter()</code>, <code>union()</code>, and <code>rewrite()</code> to generate a code process Directed Acyclic Graph (DAG).<br><br>
</div>

<div>
    <strong>Research on Fast Startup of Serverless Service</strong>
    <span style="float: right;">2023.01 - 2023.08</span><br>
    Introduced Postcopy into the Serverless FaaS platform based on WASM Runtime, achieving a high-speed cold startup mechanism for FaaS containers.<br><br>
</div>

<h2>Awards and Honors</h2>
<ul>
    <li>No Turing Award</li>
</ul>

<!-- <h2>Interests</h2>
<ul>
    <li>Coding 👩🏻‍💻</li>
    <li>Cat lover 🐱</li>
    <li>Photography 📷</li>
    <li>Cycling & Hiking 🥾</li>
</ul> -->

---

<h1>What I Believe In</h1>

<p>I'm fascinated by a fundamental question in computer science: <strong>How can we make complex systems simple to use, yet powerful enough to build almost anything?</strong></p>

<p>My first encounter with this idea came from my high school Olympiad in Informatics (OI) coach, Mr. Liu, who built an online judge for us. I was fascinated by the simplicity of its interface and the elegance of its workflow:</p>

<p align="center"><strong>Problem → Human Brain → Code → Score</strong></p>

<p>Behind those four steps was an entire system of compilation, execution, resource management, and evaluation. Yet as a student, all I had to think about was solving the problem.</p>

<p>Years later, I found the same beauty in search engines, Apache Spark, AWS Lambda, and, more recently, AI agents. Each offers a powerful abstraction that allows people to accomplish something sophisticated without having to understand every layer underneath.</p>

<p>Perhaps this fascination started even earlier, with LEGO bricks and Minecraft. Both taught me that a small set of simple, composable building blocks can give rise to extraordinary complexity.</p>

<p><strong>That's the kind of system I aspire to build.</strong></p>

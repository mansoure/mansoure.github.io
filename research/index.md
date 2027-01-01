---
title: Research
description: "Research on data systems for AI agents: knowledge infrastructure, agent harnesses for database engines, and verification, safety and security."
heading: "Research"
lede: "Data systems for AI agents: the guarantees that databases give applications, for what agents learn, share, and do."
---


Our SIGMOD 2027 study compared nine agent frameworks with the same LLM and the same tasks. Orchestration alone increased latency by over 60×. Schema-constrained planning cost up to 32 accuracy points. A mismatched communication topology dropped coordination success from above 90% to below 30%. No framework supported controlled knowledge revision. Architecture, not only model capability, decides whether an agent works. That is a data systems problem.

We address it through three pillars, in a program called **GEMS** (Governed Enterprise Metadata for Agentic Systems). One line guides the program: fix the model, engineer the harness, govern the knowledge. NSERC Discovery and NSERC CREATE fund it through 2030. The [systems and benchmarks](/systems/) are open source, and the [team](/team/) works across the pillars.

{% for t in site.data.thrusts %}
<section class="thrust" id="{{ t.id }}">
  <h2>{{ t.title }}</h2>
  <p>{{ t.text }}</p>
  <p class="people"><strong>Team:</strong>
  {%- for p in t.people %} {{ p.name }} ({{ p.role }}){% unless forloop.last %};{% endunless %}{% endfor %}</p>
  {%- if t.systems != "" %}<p class="people"><strong>Related systems:</strong> {{ t.systems }}</p>{% endif %}
</section>
{% endfor %}

## Industry and research collaborations

<ul>
<li><strong>National Research Council Canada (2025 to 2028).</strong> Secure knowledge sharing and agentic threat detection for the digitized construction industry.</li>
<li><strong>Google (2024 to 2025).</strong> RAG-based systems using knowledge graphs and Gemini to automate exploratory data analysis. Outcome: RAGvis (EMNLP 2025), released in Google's GitHub organization.</li>
<li><strong>IBM Research (2020 to 2024).</strong> Multi-agent AI systems for conversational question answering and enterprise data science assistance, with Ibrahim Abdelaziz and Kavitha Srinivas. Outcome: KGpip (VLDB 2022).</li>
<li><strong>National Bank of Canada (2023 to 2024)</strong> and <strong>RBC Borealis AI (2022 to 2023).</strong> LLM-based risk assessment over project data logs, and a linked data science platform for feature discovery and automated data preparation. MITACS partnerships with these two and with Qohash ran from 2022 to 2024.</li>
<li><strong>MIT CSAIL (2013 to 2018).</strong> Technical lead on three joint projects with QCRI: E-Store, Data Civilizer and Solid.</li>
</ul>

## Earlier research

The foundations of the current program, from federated linked data to knowledge graph platforms for data science, are collected under [foundational work](/systems/#foundational).

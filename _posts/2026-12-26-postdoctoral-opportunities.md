---
layout: post
title: Postdoctoral opportunities
date: 2026-12-26
categories: blog
author: Sunandan Adhikary
---

Open a domain block to view current opportunities from OpenPostdoc, sorted by its "Recently added" option. Listings load from the source when you visit, rather than on a fixed twice-weekly schedule.

Keyword matches can be broad or overlap. For a listing, choose Details, then View the original posting for the source and application instructions. Check the original advert for eligibility and deadlines.

{% assign topics = "Verification|verification,Control|control,Robotics|robotics,Scheduling|scheduling,GPU|GPU,Machine learning|machine%20learning,Reinforcement learning|reinforcement%20learning,Cyber-physical systems|cyber-physical,Causal reasoning|causal" | split: "," %}
{% for topic in topics %}
{% assign parts = topic | split: "|" %}
<details{% if forloop.first %} open{% endif %}>
<summary>{{ parts[0] }}</summary>
<a href="https://www.openpostdoc.org/board?q={{ parts[1] }}&amp;sort=checked">Source: OpenPostdoc</a>
<iframe src="https://www.openpostdoc.org/board?q={{ parts[1] }}&amp;sort=checked" title="{{ parts[0] }} postdoctoral opportunities" loading="lazy" style="width:100%;height:800px;border:1px solid #ccc"></iframe>
</details>
{% endfor %}

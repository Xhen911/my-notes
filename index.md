---
title: 首页
layout: default        # Minimal 主题已自带
---

# 📚 我的笔记索引

## 📔 学习笔记

阅读线：**方程的起源**（数学骨架）→ **图案途径**（计算方法论）→ **等离激元**（物理应用）。

{% assign notes = site.pages | where_exp: "p", "p.dir == '/'" | sort: "order" %}
{% for p in notes %}
{% unless p.path == 'index.md' or p.path == 'README.md' %}
* [{{ p.title | default: p.path }}]({{ p.url | relative_url }})
{% endunless %}
{% endfor %}

## 🗣️ 英语背诵

{% assign chapters = site.pages | where_exp: "p", "p.dir == '/English-recitation-split/'" | sort: "path" %}
{% for p in chapters %}
* [{{ p.title | default: p.path }}]({{ p.url | relative_url }})
{% endfor %}

## 📈 可视化

* [交互图：光的量级标尺（波数 · 频率 · 波长 · 能量）](plot/index.html)

## 🗄️ 归档（早期版本）

{% assign old = site.pages | where_exp: "p", "p.dir == '/archive/'" | sort: "path" %}
{% for p in old %}
* [{{ p.title | default: p.path }}]({{ p.url | relative_url }})
{% endfor %}

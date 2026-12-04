---
layout: default
title: "HF Hot"
---

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]

## Updated on 2026.12.04
> Usage instructions: [here]({{ site.baseurl }}/README.html#usage)

<style>.paper-nav{display:flex;flex-wrap:wrap;gap:.45rem;margin:1rem 0 1.25rem 0}.paper-nav a{border:1px solid #d0d7de;border-radius:999px;padding:.32rem .7rem;text-decoration:none;color:#24292f;background:#fff;font-size:.92rem}.paper-nav a.active{background:#0969da;color:#fff;border-color:#0969da}</style>

<nav class="paper-nav"><a href="{{ site.baseurl }}/" class="active">HF Hot</a>
<a href="{{ site.baseurl }}/vla.html">VLA</a>
<a href="{{ site.baseurl }}/world-model.html">World Model</a>
<a href="{{ site.baseurl }}/rl.html">RL</a>
<a href="{{ site.baseurl }}/ego-policy.html">EGO Policy</a>
<a href="{{ site.baseurl }}/dexterous.html">Dexterous</a>
<a href="{{ site.baseurl }}/manipulation.html">Manipulation</a></nav>

## 🔥 HuggingFace Hot Papers

| Publish Date | Title & Abstract | Authors | Links |
|:---------|:-----------------------|:---------|:------|
| **2026-11-19** | **LoongForge-Embodied: A Unified Framework for Training Heterogeneous Embodied Models** `World Model` 🔥 HF#28<br>Training Vision-Language-Action (VLA) models and World-Action Models (WAMs) is computationally expensive, while their heterogeneous architectures and fragmented training stacks make system optimizations difficult to reuse across models. To address these challenges, we present LoongForge-Embodied, a native-PyTorch framework that unifies and accelerates the training of heterogeneous embodied... | LoongForge Team | [ArXiv](http://arxiv.org/abs/2611.25460) |
| **2026-12-03** | **SpecWAM: Unlocking Real-Time World Action Models in One GPU-Hour with Draft-and-Correct Decoding** `World Model` 🔥 HF#30<br>In world action models (WAMs) with cached video features, an action expert still generates each action chunk with ten sequential denoising steps, which dominate the inference time. Speculative decoding reduces this cost by letting a cheap draft propose the chunk and the original model, i.e., the teacher, verify it. However, it treats the draft and the teacher as alternatives, ignoring that an... | Wenguan Wang Team | [ArXiv](http://arxiv.org/abs/2612.05210) |
| **2026-11-25** | **Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents** `VLA` `Dexterous` 🔥 HF#39<br>Recent vision-language models (VLMs) can act as robot-use agents that understand diverse scenes and control robots through policy code and tools. However, they predict 3D gripper poses poorly even with extended reasoning, struggling with precise manipulation. Vision-language-action (VLA) and world-action (WAM) models are the opposite: they execute fast, smooth control on trained tasks, yet fail... | Ruixi Fan Team | [ArXiv](http://arxiv.org/abs/2611.34778) |
| **2026-12-02** | **Grounded Policy Learning for Computer Use Agents** `Manipulation` 🔥 HF#43<br>Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. However, these agents frequently take actions that are plausible for the task at hand but not grounded in the given screen. We attribute this behavior to imitation learning on human demonstrations, in which nearly every action has its... | Jinwoo Shin Team | [ArXiv](http://arxiv.org/abs/2612.04357) |

[contributors-shield]: https://img.shields.io/github/contributors/ttylerzh/robotics_paper_daily.svg?style=for-the-badge
[contributors-url]: https://github.com/ttylerzh/robotics_paper_daily/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/ttylerzh/robotics_paper_daily.svg?style=for-the-badge
[forks-url]: https://github.com/ttylerzh/robotics_paper_daily/network/members
[stars-shield]: https://img.shields.io/github/stars/ttylerzh/robotics_paper_daily.svg?style=for-the-badge
[stars-url]: https://github.com/ttylerzh/robotics_paper_daily/stargazers
[issues-shield]: https://img.shields.io/github/issues/ttylerzh/robotics_paper_daily.svg?style=for-the-badge
[issues-url]: https://github.com/ttylerzh/robotics_paper_daily/issues
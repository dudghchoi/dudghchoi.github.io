---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **M.S. in Cyber Security**, Korea University, Sejong, Korea, Mar. 2025 – present
  * Cryptographic Engineering Laboratory (CEL), expected graduation Feb. 2027
  * Thesis: 스트립 바이너리의 잠재적 메모리 취약점 자동 탐지를 위한 LLM 기반 정적 분석 프레임워크
  * GPA: 4.43 / 4.5
* **B.S. in AI Cyber Security**, Korea University, Sejong, Korea, Mar. 2019 – Feb. 2025
  * GPA: 3.82 / 4.5

Research Experience
======
* **Graduate Researcher**, Cryptographic Engineering Laboratory (CEL), Department of Cyber Security, Korea University, Mar. 2025 – present
  * LLM-based binary vulnerability detection, AI model security, IoT security
* **Researcher (Part-time)**, Kryptos Logic, United States, Jan. 2025 – Oct. 2025
* **Undergraduate Researcher**, AICS LABS, Department of AI Cyber Security, Korea University, Mar. 2023 – Feb. 2025

Publications
======
{% for category in site.publication_category %}
<p><strong>{{ category[1].title }}</strong></p>
  <ul>{% for post in site.publications reversed %}{% if post.category == category[0] %}
    {% include archive-single-cv.html %}
  {% endif %}{% endfor %}</ul>
{% endfor %}

Manuscripts Under Review
======
* "Does a high attack success rate imply backdoor transfer? Counterfactual baselines for knowledge distillation," submitted to *Mathematics* (MDPI). [Code](https://github.com/dudghchoi/counterfactual_kd) · [Data](https://doi.org/10.5281/zenodo.21772216)

Research Projects
======
* **Self-Evolving IoT Security Orchestration**, KEIT, Jan. 2026 – present
* **Secure Knowledge Distillation against Backdoor Transfer**, CEL, Korea University, Sep. 2025 – Jan. 2026
* **Security Verification Techniques for Smart Device Software**, NSRI, Apr. 2025 – Oct. 2025
* **Open-Source Software Verification Tool for Binary Files**, ETRI, Sep. 2024 – Nov. 2024
* **AI-based Binary Similarity Analysis Tool**, ETRI, Dec. 2023 – Dec. 2024
* **Virtualization-based Cyber Training Environment and Content for Autonomous Vehicles**, NSRI, Apr. 2023 – Oct. 2023

Details are on the [Projects](/portfolio/) page.

Security Research & Awards
======
* **Joint Vulnerability Research, CVE-2024-11691 (High)**: Out-of-bounds write in Apple GPU drivers via WebGL, Firefox / Thunderbird. Co-discoverer (1 of 3), Mozilla Corporation, Nov. 2024
* **Joint Vulnerability Research, Apple Security Acknowledgment**: FaceTime, additional recognition in [the security content of macOS Sequoia 15.4](https://support.apple.com/en-ph/122373), co-reporter, Apple, Mar. 2025
* **Award, AutoHack 2024** (Automotive Security Hacking Competition), 2024 CO-SHOW, COSS (Convergence and Open Sharing System) Council / National Research Foundation of Korea, Nov. 2024
* **Samsung Mobile Security Bug Bounty**: DLL hijacking (uncontrolled search path element) in ActionDirector Installer, Low severity ($200), Samsung Electronics, Mar. 2022

Activities
======
* **Kuality** (Information Security Club, Korea University), Organizing member, Sep. 2022 – Jun. 2023
  * Organized and ran the campus CTF (KCTF); mentored new members in weekly sessions
* **The 26th Hacking Camp**, Participant, Feb. 2023
* **KISA Convergence Security Training** (Smart Vehicle Fundamentals), Completed, Mar. 2024

Skills
======
* **Programming**: Python, C/C++
* **Binary analysis & reverse engineering**: IDA Pro, Ghidra, firmware extraction via SWD / J-Link
* **AI / LLM**: Hugging Face, fine-tuning, prompt engineering, local LLM deployment
* **Security**: vulnerability research, system security, in-vehicle network (CAN) security
* **Certification**: Engineer Information Processing (2025)
* **Language**: English (TOEIC Speaking IM1)

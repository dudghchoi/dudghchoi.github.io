---
permalink: /
title: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I'm an M.S. student in the Department of Cyber Security at Korea University, working in the Cryptographic Engineering Laboratory (CEL) under the supervision of Prof. Dooho Choi. I work on AI/LLM security: auditing backdoor transfer in knowledge distillation, and using LLMs to automate vulnerability analysis of stripped binaries.

---

Featured Research

**Auditing Backdoor Transfer in Knowledge Distillation** · 2025.9~
* **Problem:** A high attack success rate (ASR) in a distilled student does not show that the backdoor came from the teacher; it mixes ordinary errors, reactions to the trigger itself, and teacher-induced transfer.
* **My Role & Approach:** Designed and implemented an audit framework with counterfactual baselines: students distilled under a 2×2 design (clean / backdoored teacher × clean / poisoned data), giving the teacher effect, the data effect and their interaction. Trained BERT, GPT-2 and Qwen3 teacher–student pairs locally.
* **Verification & Limitations:** Every table and number of the manuscript can be rebuilt from archived per-input predictions with a reproduction script.
* **Result:** Manuscript *"Does a high attack success rate imply backdoor transfer? Counterfactual baselines for knowledge distillation"*, submitted to *Mathematics* (MDPI); earlier framework (BLADE) presented at CISC-S'26 (oral). [Code](https://github.com/dudghchoi/counterfactual_kd) · [Data (Zenodo)](https://doi.org/10.5281/zenodo.21772216)

**LLM-Assisted Vulnerability Detection in Stripped Binaries**
* **Problem:** Memory vulnerabilities such as Double Free and Use-After-Free are hard to find in binaries without source code or symbols.
* **My Role & Approach:** Built a framework that decompiles stripped binaries with Ghidra and slices backward from deallocation to allocation points, so the LLM sees only the memory allocation and release flow. Uses CWE-specific prompts, without fine-tuning.
* **Verification & Limitations:** 83.6% accuracy on 1,996 samples from the NIST Juliet Test Suite. Juliet is a synthetic benchmark, so this does not show performance on real-world binaries.
* **Result:** M.S. thesis topic; first-author paper in the Journal of the KIISC (KCI), 36(1), 2026; earlier versions presented at CISC-S'25 (oral) and MobiSec 2025 (poster). [Publications](/publications/)

**LLM Analysis Pipeline on Local Infrastructure** · 2025.4~2025.10
* **Problem:** Code and data in security research often cannot be sent to external cloud APIs.
* **My Role & Approach:** In an NSRI project on N-day variant detection in iOS system apps, deployed a 70B open-source LLM on a local server with Ollama and connected it to the analysis scripts through an HTTP API; designed a two-stage structure in which a light model filters candidates and a larger model re-checks them.
* **Verification & Limitations:** Dynamic analysis on iOS is limited, so I designed a path to cross-check results on macOS apps from the same code base.
* **Result:** Dataset of 5,757 decompiled functions; among the targets, one vulnerable flow was identified as potentially reproducible.

---

Publications & Academic Activities

* <b>Youngho Choi</b>, Youngsoo Kim, Dooho Choi, "Thinking Style and Termination in Reasoning LLMs: Implications for Availability," *MobiSec 2026*, 2026.12. (Poster)
* <b>Youngho Choi</b>, Hoyeong Kim, Soonwook Choi, Youngsoo Kim, Dooho Choi, "Guarded LLM Decisions for Crash-Consistent Root-Key Rotation," *WISA 2026*, 2026.8. (Poster)
* <b>최영호</b>, 김호영, 김영수, 최두호, "지식 증류 기반 백도어 전이 평가를 위한 BLADE 프레임워크," *CISC-S'26*, 2026.5. (Oral)
* <b>최영호</b>, 조금환, 최두호, "스트립 바이너리에서 보안 취약점 탐지를 위한 LLM 기반 프레임워크," *정보보호학회논문지 (KCI)*, 36(1), pp. 127–138, 2026.
* Co-author of two papers on vehicle cyber training in *정보보호학회지* 33(4), 2023. [All publications](/publications/)

---

Research Experience

* Graduate Researcher, Cryptographic Engineering Laboratory (CEL), Korea University, 2025.3~
* Researcher (Part-time), Kryptos Logic, United States, AI/LLM-based security research, 2025.1~2025.10
* Undergraduate Researcher, AICS LABS, Korea University, 2023.3~2025.2
* Participating Researcher in national projects with KEIT, NSRI and ETRI, 2023~ [Projects](/portfolio/)

---

Security Research & Bug Bounty

* Joint Vulnerability Research, CVE-2024-11691 (High), Mozilla Firefox, 2024.11 · Co-discoverer (1 of 3) [Link](https://nvd.nist.gov/vuln/detail/CVE-2024-11691)
* Joint Vulnerability Research, Apple Security Acknowledgment (FaceTime), 2025.3 · Co-reporter [Link](https://support.apple.com/en-ph/122373)
* AutoHack 2024 (Automotive Security Hacking Competition) 입상, 2024.11
* Samsung Mobile Security Bug Bounty, DLL hijacking (Low), 2022.3

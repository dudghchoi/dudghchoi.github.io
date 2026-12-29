---
title: "Auditing Backdoor Transfer in Knowledge Distillation"
excerpt: "Cryptographic Engineering Laboratory, Korea University · Sep. 2025 –<br/>Audit framework with counterfactual baselines that separates teacher-induced backdoor transfer from data effects and ordinary errors. Manuscript submitted to Mathematics (MDPI)."
collection: portfolio
permalink: /portfolio/secure-kd-backdoor/
---

**Cryptographic Engineering Laboratory, Korea University** · Sep. 2025 –

**Problem.** A high attack success rate (ASR) in a distilled student does not show that the backdoor came from the teacher. ASR mixes ordinary errors, reactions to the trigger itself, and teacher-induced transfer.

**My role and approach.** Designed and implemented an audit framework with counterfactual baselines. Students are distilled under four conditions that cross the two untrusted sources of distillation (clean or backdoored teacher × clean or poisoned distillation data). The differences between conditions give the teacher effect, the data effect and the teacher–data interaction. BERT, GPT-2 and Qwen3 teacher–student pairs were trained locally.

**Verification and limitations.** Per-input predictions and result tables are archived, and a reproduction script rebuilds every table and number of the manuscript.

**Result.** Manuscript *"Does a high attack success rate imply backdoor transfer? Counterfactual baselines for knowledge distillation"*, submitted to *Mathematics* (MDPI).
[Code](https://github.com/dudghchoi/counterfactual_kd) · [Data (Zenodo)](https://doi.org/10.5281/zenodo.21772216)

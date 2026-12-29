---
title: "LLM-Assisted Vulnerability Detection in Stripped Binaries"
excerpt: "Cryptographic Engineering Laboratory, Korea University · M.S. thesis topic<br/>Detects Double Free and Use-After-Free in stripped binaries with Ghidra, backward slicing and an LLM."
collection: portfolio
permalink: /portfolio/stripped-binary-llm/
---

**Cryptographic Engineering Laboratory, Korea University** · M.S. thesis topic

**Problem.** Memory vulnerabilities such as Double Free and Use-After-Free are hard to find in binaries without source code or symbols.

**My role and approach.** Built a framework that decompiles stripped binaries with Ghidra and slices backward from deallocation to allocation points, so the LLM sees only the memory allocation and release flow. Uses CWE-specific prompts, without fine-tuning.

**Verification and limitations.** 83.6% accuracy on 1,996 samples from the NIST Juliet Test Suite. Juliet is a synthetic benchmark, so this does not show performance on real-world binaries.

**Result.** First-author paper in the Journal of the KIISC (KCI), 36(1), 2026; earlier versions presented at CISC-S'25 (oral) and MobiSec 2025 (poster).

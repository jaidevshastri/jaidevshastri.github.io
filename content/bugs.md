---
title: "Bugs"
layout: "bugs"
description: "Bugs found by my tools, grouped by the tool that found them."
hideMeta: true
ShowToc: false
---

Most of these are memory-ordering and concurrency bugs: missing barriers, too-weak atomics, and races that only show up on weakly ordered hardware like Arm, RISC-V and GPUs. Counts include everything reported; the status column says where each batch stands upstream.

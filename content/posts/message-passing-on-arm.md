---
title: "Example Post: Message Passing on Arm"
date: 2026-12-01
draft: true            # drafts only show with `hugo server -D`; delete or replace this post
description: "A template post showing headings, code blocks and tags."
tags: ["memory models", "arm64", "litmus tests"]
ShowToc: true
---

This post is a formatting template. Copy it, or run `hugo new posts/my-post.md`, then delete this file.

## The pattern

One thread writes data and then sets a flag; another reads the flag and then the data.

```c
// Thread 0                 // Thread 1
WRITE_ONCE(*data, 1);       r0 = READ_ONCE(*flag);
WRITE_ONCE(*flag, 1);       r1 = READ_ONCE(*data);
```

## As a litmus test

```text
C MP
{}
P0(int *data, int *flag) { WRITE_ONCE(*data, 1); WRITE_ONCE(*flag, 1); }
P1(int *data, int *flag) { int r0 = READ_ONCE(*flag); int r1 = READ_ONCE(*data); }
exists (1:r0=1 /\ 1:r1=0)
```

Inline code like `smp_store_release()` and links like [herd7](https://github.com/herd/herdtools7) render as usual.

---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 6 items, 3 important content pieces were selected

---

**Technology News**
1. [Unifying FP64 Scientific Computing on Low-Precision AI Hardware via Modular Arithmetic](#item-tech-news-1) ⭐️ 8.0/10
2. [Google Antigravity ACP Custom-Agent Configuration Triggers 4x Quota Consumption](#item-tech-news-2) ⭐️ 7.0/10
3. [Over 50% of WordPress Sites Run PHP Versions Reaching End-of-Life by January](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Unifying FP64 Scientific Computing on Low-Precision AI Hardware via Modular Arithmetic](https://arxiv.org/abs/2609.37693) ⭐️ 8.0/10

Researchers have proposed a novel method to execute high-precision FP64 matrix multiplication efficiently on low-precision AI hardware designed for FP4, FP6, FP8, and INT8 operations. The approach breaks down high-precision computations into multiple low-precision operations using modular arithmetic and combinatorial optimization before reassembling the exact results. This technique aims to bridge the performance gap for scientific workloads on modern AI accelerators.

hackernews · peter\_d\_sherman · Nov 29, 06:58 · [Discussion](https://news.ycombinator.com/item?id=50685643)

**「Background」** Modern hardware accelerators increasingly prioritize low-precision arithmetic formats like FP8 and INT8 to maximize throughput for deep learning, often leaving high-precision FP64 performance severely constrained on consumer and datacenter GPUs.

**「Community Discussion」** Commenters noted that modern GPUs exhibit heavily skewed throughput ratios favoring low-precision math over hardware FP64, making software-based decomposition strategies theoretically appealing. However, some readers questioned the practical efficiency of optimizing purely for fewer General Matrix Multiplications \(GEMMs\) rather than adapting to hardware execution speeds.

**Tags**: `#artificial intelligence`, `#hardware`, `#scientific computing`, `#numerical precision`, `#optimization`

---

<a id="item-tech-news-2"></a>
### [Google Antigravity ACP Custom-Agent Configuration Triggers 4x Quota Consumption](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐️ 7.0/10

Users discussing GitHub issue \#1890 report that Google&\#x27;s Antigravity CLI and ACP consume four times the normal quota per token when configured to use custom agents. Commenters also note that the system returns HTTP 429 errors for system prompts containing disallowed trigger words, alongside strict rate-limiting and account safety concerns.

hackernews · bloopernova · Nov 29, 10:46 · [Discussion](https://news.ycombinator.com/item?id=50686688)

**「Background」** Google Antigravity is a developer tool and CLI used to interface with AI models and agent communication protocols \(ACP\). Automated developer tools frequently enforce strict rate limits and token quotas to manage infrastructure load and enforce platform terms of service.

**「Impact」** Developers utilizing custom agents within Antigravity face accelerated quota depletion and unexpected HTTP 429 rate-limiting errors, prompting some users to migrate their workloads to alternative model providers.

**「Community Discussion」** Commenters reported that strict rate-limiting can be triggered unpredictably by specific words in system prompts. Participants also raised concerns regarding opaque account bans and the difficulty of recovering locked Google accounts, leading some developers to switch to alternative services like Anthropic and OpenRouter.

**Tags**: `#artificial intelligence`, `#developer tools`, `#api limits`, `#software engineering`

---

<a id="item-tech-news-3"></a>
### [Over 50% of WordPress Sites Run PHP Versions Reaching End-of-Life by January](https://adamgreenough.net/blog/wordpress-php-versions/) ⭐️ 7.0/10

An analysis indicates that more than 50% of WordPress websites currently operate on PHP versions scheduled to reach end-of-life by January. This widespread reliance on unsupported software creates significant security and maintenance vulnerabilities across a major portion of the web ecosystem.

hackernews · xadz · Nov 29, 01:14 · [Discussion](https://news.ycombinator.com/item?id=50683972)

**「Background」** PHP releases follow a defined lifecycle where the core project provides active support for two years followed by security fixes for another year, after which versions are designated as end-of-life \(EOL\). Because WordPress powers a substantial share of all websites, keeping underlying server environments updated requires ongoing coordination between hosting providers, site owners, and plugin developers.

**「Impact」** Site administrators and hosting providers managing legacy WordPress installations face urgent upgrade requirements to protect against unpatched security vulnerabilities. However, upgrading PHP versions often breaks older, unmaintained plugins and themes due to language deprecations and syntax changes introduced in newer PHP releases.

**「Community Discussion」** Commenters noted that the security risks of running EOL PHP versions can be mitigated by enterprise operating systems and hosting platforms that provide long-term security backports. Others pointed out that upgrade friction is heavily driven by third-party plugin and theme incompatibilities rather than core WordPress limitations.

**Tags**: `#WordPress`, `#PHP`, `#Web Security`, `#Server Management`

---
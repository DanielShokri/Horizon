---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 158 items, 2 important content pieces were selected

---

**Technology News**
1. [Google Antigravity ACP Custom-Agent Consumes Quadruple Quota Per Token](#item-tech-news-1) ⭐️ 7.0/10
2. [Over 50% of WordPress Sites Run on End-of-Life PHP Versions](#item-tech-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google Antigravity ACP Custom-Agent Consumes Quadruple Quota Per Token](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐️ 7.0/10

A GitHub issue report reveals that using a custom-agent configuration in Google Antigravity ACP consumes quadruple the normal quota per token. Community discussion highlights related frustrations, including opaque HTTP 429 rate limits triggered by specific system prompt words and fears of account-wide suspensions.

hackernews · bloopernova · Nov 29, 10:46 · [Discussion](https://news.ycombinator.com/item?id=50686688)

**「Background」** API quotas and system prompt filtering are mechanisms used by platforms to manage resource consumption and enforce Terms of Service compliance, though overly strict automated enforcement can impact developer workflows.

**「Impact」** Developers utilizing custom agents face accelerated quota depletion and unexpected rate limiting, prompting some users to migrate critical workloads to alternative providers to avoid the risk of account-wide disruptions.

**「Community Discussion」** Commenters reported that Google Antigravity returns HTTP 429 errors for disapproved system prompts and discussed the severe risks of losing integrated services like Gmail due to opaque automated account moderation.

**Tags**: `#artificial intelligence`, `#developer tools`, `#api limits`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [Over 50% of WordPress Sites Run on End-of-Life PHP Versions](https://adamgreenough.net/blog/wordpress-php-versions/) ⭐️ 7.0/10

An analysis reveals that more than 50% of WordPress websites currently operate on PHP versions that will reach end-of-life status by January. This widespread reliance on unsupported PHP versions exposes millions of sites to unpatched security vulnerabilities and potential compatibility failures as web technologies advance. The findings highlight persistent upgrade inertia across the WordPress hosting ecosystem, driven by outdated plugins, legacy themes, and cautious server administrators.

hackernews · xadz · Nov 29, 01:14 · [Discussion](https://news.ycombinator.com/item?id=50683972)

**「Background」** The PHP project maintains a defined security support lifecycle for each of its major and minor releases, typically offering active support for two years followed by an additional year of security fixes. When these windows close, hosting environments and site owners must manually migrate to newer PHP branches to continue receiving official patches.

**「Community Discussion」** Commenters debated the actual security risk, with some noting that enterprise Linux distributions and long-term support operating systems often backport security patches for older PHP versions for years. Others argued that the primary barrier to upgrades is not server-level support, but rather the risk of breaking older third-party plugins and custom themes when transitioning across major PHP deprecations.

**Tags**: `#PHP`, `#WordPress`, `#Security`, `#Web Development`, `#Server Management`

---
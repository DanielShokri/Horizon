---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 110 items, 6 important content pieces were selected

---

**Technology News**
1. [Exact FP64 Matrix Multiplication via Low-Precision AI Hardware](#item-tech-news-1) ⭐️ 8.0/10
2. [Why Offering a €1 Email Inbox Is Economically and Legally Unviable](#item-tech-news-2) ⭐️ 7.0/10
3. [Nvidia Seeded Pirated Books and Shared Datasets with Adobe, Authors Allege](#item-tech-news-3) ⭐️ 7.0/10
4. [Regular Failover Testing Ensures System Reliability](#item-tech-news-4) ⭐️ 7.0/10
5. [Over 50% of WordPress Sites Run End-of-Life PHP Versions](#item-tech-news-5) ⭐️ 7.0/10
6. [China Telecom Trains AI Model on Huawei Chips Amid US Export Curbs](#item-tech-news-6) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Exact FP64 Matrix Multiplication via Low-Precision AI Hardware](https://arxiv.org/abs/2609.37693) ⭐️ 8.0/10

A new research paper introduces a method to perform exact high-precision FP64 matrix multiplication efficiently on modern low-precision AI hardware. The technique uses modular arithmetic and combinatorial optimization to break down high-precision matrix operations into multiple low-precision calculations and reassemble the exact result.

hackernews · peter\_d\_sherman · Nov 29, 06:58 · [Discussion](https://news.ycombinator.com/item?id=50685643)

**「Background」** Modern AI hardware accelerators are heavily optimized for low-precision mathematics such as FP4, FP6, FP8, and INT8 to accelerate machine learning workloads. In contrast, traditional scientific computing workloads heavily rely on double-precision FP64 arithmetic, creating a performance mismatch on modern accelerator architectures.

**「Community Discussion」** Commenters noted that modern NVIDIA GPUs feature significantly lower hardware throughput for FP64 compared to lower precisions, making software-based decomposition techniques potentially faster. However, some readers questioned whether minimizing the number of general matrix multiplications \(GEMMs\) is the most effective metric for hardware performance optimization.

**Tags**: `#artificial intelligence`, `#hardware`, `#scientific computing`, `#numerical methods`, `#optimization`

---

<a id="item-tech-news-2"></a>
### [Why Offering a €1 Email Inbox Is Economically and Legally Unviable](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐️ 7.0/10

Offering an inexpensive email hosting service is financially and legally unsustainable for small providers due to heavy regulatory burdens. Compliance mandates, such as the EU&\#x27;s NIS2 directive and telecommunication interception laws like Germany&\#x27;s TKÜV, impose prohibitive administrative and technical costs that low-priced subscriptions cannot cover.

hackernews · amaccuish · Nov 29, 18:35 · [Discussion](https://news.ycombinator.com/item?id=50690685)

**「Background」** European telecommunications and cybersecurity regulations often classify electronic communication service providers under strict compliance frameworks. These rules mandate rigorous security measures, incident reporting, and lawful intercept capabilities regardless of provider size.

**「Impact」** Independent developers and small businesses face significant legal barriers when attempting to offer alternative email services in Europe, effectively limiting the market to large technology conglomerates capable of absorbing compliance overhead.

**「Community Discussion」** Commenters debated whether small-scale or ancillary email providers strictly fall under regulations like NIS2 and discussed specific national requirements such as Germany&\#x27;s mandatory interception hardware thresholds for providers exceeding 10,000 accounts.

**Tags**: `#email`, `#regulation`, `#compliance`, `#infrastructure`, `#security`

---

<a id="item-tech-news-3"></a>
### [Nvidia Seeded Pirated Books and Shared Datasets with Adobe, Authors Allege](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) ⭐️ 7.0/10

An amended legal complaint alleges that Nvidia downloaded and seeded pirated books from shadow libraries including Anna&\#x27;s Archive and LibGen to train artificial intelligence models. According to the court filings, Nvidia used tools like aria2c and put.io for the downloads and subsequently shared the resulting datasets with Adobe.

hackernews · DeepLogin · Nov 29, 16:24 · [Discussion](https://news.ycombinator.com/item?id=50689389)

**「Background」** Generative artificial intelligence developers frequently assemble massive training corpora by scraping or downloading large volumes of text and media from the internet. This practice has increasingly drawn legal challenges from copyright holders over the unauthorized use of protected works.

**「Impact」** Second-order users and downstream developers who license or acquire datasets from primary aggregators face potential legal vulnerabilities and compliance risks if the underlying training data is found to be unlawfully obtained.

**「Community Discussion」** Commenters noted that following recent legal settlements involving other artificial intelligence firms, companies that utilized repositories like LibGen for training data are increasingly facing lawsuits. Participants also discussed the technical mechanics of BitTorrent seeding and questioned how downstream consumers of AI datasets will be affected if primary aggregators face legal penalties.

**Tags**: `#artificial intelligence`, `#copyright`, `#machine learning`, `#legal`, `#data governance`

---

<a id="item-tech-news-4"></a>
### [Regular Failover Testing Ensures System Reliability](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 7.0/10

High-availability failover and recovery systems must be exercised and tested regularly rather than assumed to work during actual outages. Continuous testing ensures that recovery pathways remain functional, reduces operational anxiety around maintenance, and prevents undiscovered configuration drift.

hackernews · madflojo · Nov 29, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50689816)

**「Background」** Complex distributed systems and high-availability architectures often fail silently over time due to untested components, unverified backup plans, and outdated recovery procedures. Chaos engineering and regular fault injection emerged as practices to proactively validate system resilience before real-world failures occur.

**「Impact」** Organizations should integrate regular failover exercises, rolling reboots, or controlled failure injections into their standard release and maintenance processes to validate infrastructure resilience.

**「Community Discussion」** Commenters strongly agreed, sharing practices like rolling cluster reboots, scheduled &quot;Failure Fridays,&quot; and FoundationDB&\#x27;s philosophy of treating recovery as the standard operational path. Several noted that if an operations team is afraid to perform a routine maintenance action or pull a drive, it is a sign that the action is not performed often enough.

**Tags**: `#systems engineering`, `#reliability`, `#high availability`, `#chaos engineering`, `#devops`

---

<a id="item-tech-news-5"></a>
### [Over 50% of WordPress Sites Run End-of-Life PHP Versions](https://adamgreenough.net/blog/wordpress-php-versions/) ⭐️ 7.0/10

An analysis reveals that over 50% of active WordPress sites currently run on PHP versions that are scheduled to reach end-of-life status by January. This widespread reliance on unsupported versions introduces significant security risks across a major portion of web infrastructure. While operating system vendors and certain hosting platforms provide long-term support for older PHP releases, upgrade adoption continues to lag due to potential compatibility hurdles.

hackernews · xadz · Nov 29, 01:14 · [Discussion](https://news.ycombinator.com/item?id=50683972)

**「Background」** PHP is a widely used server-side scripting language that powers a large majority of content management systems, including WordPress. The PHP development team maintains strict lifecycle support timelines for active versions, after which releases receive no official security patches or bug fixes.

**「Community Discussion」** Commenters noted that while enterprise Linux distributions and certain hosting providers backport security patches for older PHP versions for years, upgrading remains risky because outdated plugins, deprecated language features, and custom code often break under newer PHP releases.

**Tags**: `#PHP`, `#WordPress`, `#Security`, `#Web Development`, `#Infrastructure`

---

<a id="item-tech-news-6"></a>
### [China Telecom Trains AI Model on Huawei Chips Amid US Export Curbs](https://news.google.com/rss/articles/CBMiygFBVV95cUxQaXlVTTdBTXF4UUZSU3ZvYjNFcHhvY19NTWtIVnFyaGE2aDloTlQzT2lkeUdaYTQ0RzdXcnFJbjZYSmhWOEw3dlhkbFJlbEpBY2ZiR1FxRVZKbzVtNjJNeGxkeHVJbU80Ukl2VnZCelRNUUV1aGFOd0RhTF95M2ZydFpvTVQzQUVuclYwYWVSc2NLM1hJV2ZEUWhocTYyMkFVSEh1M2xCYU9Rd29JX1NMMnN5TmM2M25KQ253SkVKY3h2RG1iWU03N01n?oc=5) ⭐️ 7.0/10

China Telecom has successfully trained an artificial intelligence model using Huawei chips. The development comes as the United States implements stricter export curbs on advanced semiconductor technology.

google\_news · South China Morning Post · Nov 29, 12:58

**「Background」** United States export controls have increasingly restricted Chinese firms from accessing advanced American-designed artificial intelligence hardware and semiconductor manufacturing equipment. In response, domestic technology and telecommunications companies in China have sought to transition their infrastructure to locally produced silicon.

**「Impact」** This development indicates that domestic telecommunications infrastructure providers are actively advancing alternative hardware pipelines for artificial intelligence model training under tighter international trade restrictions.

**Tags**: `#artificial intelligence`, `#hardware`, `#china technology`, `#semiconductors`

---
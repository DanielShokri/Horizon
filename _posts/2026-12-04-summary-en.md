---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 139 items, 13 important content pieces were selected

---

**Technology News**
1. [Hugging Face Transformers v5.26.0 Released with Qwen4 and Molmo3 Support](#item-tech-news-1) ⭐️ 8.0/10
2. [Tailscale v1.106 Introduces Post-Quantum Key Exchange](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare Announces Timeline to Full Post-Quantum Cryptography by 2027](#item-tech-news-3) ⭐️ 8.0/10
4. [Qwen4-35B-A3B Open-Weights Model Released](#item-tech-news-4) ⭐️ 8.0/10
5. [MiniMax Releases MiniMax-M4 Open-Weight Multimodal MoE Model](#item-tech-news-5) ⭐️ 8.0/10
6. [Prelude 9B Open European Large Language Model Released](#item-tech-news-6) ⭐️ 8.0/10
7. [NixOS 26.11 Released with Thousands of Package Updates](#item-tech-news-7) ⭐️ 8.0/10
8. [Assessing the Performance Gap Between Open-Weight and Proprietary AI Models](#item-tech-news-8) ⭐️ 8.0/10
9. [Major Tech Companies Issue Urgent Joint Statement on Post-Quantum Cryptography](#item-tech-news-9) ⭐️ 8.0/10
10. [Molmo 3 Brings 3D Understanding and Grounding to Open Vision-Language Models](#item-tech-news-10) ⭐️ 8.0/10

**Technology Blog**
1. [Day-0 vLLM Support for Qwen4-35B-A3B](#item-tech-blog-1) ⭐️ 9.0/10

**GitHub Trending**
1. [Cursor Releases Official Plugin Repository and Specifications](#item-github-trending-1) ⭐️ 8.0/10
2. [Firecrawl Offers Knowledge Infrastructure to Connect AI Agents with the Web](#item-github-trending-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Hugging Face Transformers v5.26.0 Released with Qwen4 and Molmo3 Support](https://github.com/huggingface/transformers/releases/tag/v5.26.0) ⭐️ 8.0/10

Hugging Face released Transformers v5.26.0, adding architectural support for new models including Qwen4, Qwen4 MoE, Molmo3, WeatherNext 2, and the Liquid Codec speech codec. The update updates kernel integrations to mamba-ssm v6 and flash-attn4 v2 while dropping the requirement for pip-installed einops. Additionally, the release introduces breaking cleanup changes to RotaryEmbedding and indexer refactorings alongside various attention and bug fixes.

github · LysandreJik · Dec 4, 02:09

**「Context」** Hugging Face Transformers is an open-source Python library providing standardized APIs and architectures for pre-trained machine learning models in natural language processing, computer vision, and audio tasks.

**Tags**: `#artificial intelligence`, `#machine learning`, `#open source`, `#software engineering`, `#nlp`

---

<a id="item-tech-news-2"></a>
### [Tailscale v1.106 Introduces Post-Quantum Key Exchange](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale version 1.106 adds post-quantum key exchange to protect network traffic against future quantum decryption threats. The implementation secures ephemeral key exchanges to guard against harvest-now-decrypt-later attacks.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** Tailscale is a cross-platform virtual private network solution built on top of the WireGuard protocol to establish secure peer-to-peer connections and private networks.

**「Impact」** Users updating to Tailscale v1.106 gain built-in protection for their key exchanges against future quantum computing decryption methods.

**「Community Discussion」** Commenters noted that while this implementation secures the ephemeral key exchange against harvest-now-decrypt-later threats, it does not achieve full quantum resistance across all Noise protocol properties, though mitigate-in-the-middle attacks remain outside the scope of such threats.

<details><summary>References</summary>
<ul>
<li><a href="https://apkpure.net/ru/tailscale/com.tailscale.ipn">Скачать Tailscale APK для Android - Последняя Версия</a></li>

</ul>
</details>

**Tags**: `#security`, `#networking`, `#cryptography`, `#tailscale`, `#quantum computing`

---

<a id="item-tech-news-3"></a>
### [Cloudflare Announces Timeline to Full Post-Quantum Cryptography by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare has announced a definitive timeline to transition its entire infrastructure to be fully post-quantum cryptographic by 2027. The company&\#x27;s CEO confirmed that organizations should assume anything using RSA or Elliptic Curve cryptography is compromised.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Cloudflare previously maintained a longer timeline for cryptographic modernization, but accelerated its deadline to 2027 in response to accelerating security pressures and research developments.

**「Impact」** Organizations relying on Cloudflare&\#x27;s infrastructure will eventually be migrated to post-quantum standards, though non-Cloudflare users must independently adopt compatible decentralization and security measures.

**「Community Discussion」** Commenters expressed skepticism regarding the marketing framing of post-quantum readiness given current hardware capabilities, questioned whether post-quantum algorithms protect against advanced AI-driven cryptanalysis, and debated the potential risks of standardized cryptographic weaknesses.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>

</ul>
</details>

**Tags**: `#Cryptography`, `#Security`, `#Post-Quantum`, `#Cloudflare`, `#Infrastructure`

---

<a id="item-tech-news-4"></a>
### [Qwen4-35B-A3B Open-Weights Model Released](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Alibaba has released Qwen4-35B-A3B, an open-weights artificial intelligence model, alongside community-provided GGUF quantization weights from Unsloth. Initial benchmark results place it on the Artificial Analysis Intelligence Index v5.0.2 with a score of 25. The model supports local deployment and hardware acceleration via tools like llama-server.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**「Background」** Open-weights large language models released by Qwen provide accessible architectures for local deployment, community quantization, and specialized fine-tuning.

**「Community Discussion」** Users reported high local execution speeds, with one noting approximately 84 tokens per second running the Unsloth Q4\_K\_S model on an M5 MacBook Pro using llama-server. Commenters also expressed enthusiasm for its potential to support fine-tuning and local agent workflows, drawing favorable comparisons to prior Qwen releases.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen/ Qwen 4 - 35 B - A 3 B · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#machine learning`, `#open source`, `#llm`

---

<a id="item-tech-news-5"></a>
### [MiniMax Releases MiniMax-M4 Open-Weight Multimodal MoE Model](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax has released MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model accompanied by a detailed technical report. The model is engineered for high training and inference efficiency, with documentation highlighting deployment capabilities on domestic hardware such as Huawei&\#x27;s 950DT and T-Head&\#x27;s Zhenwu M890 SuperNode.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** Mixture-of-Experts \(MoE\) architectures route computational tasks to subsets of parameters rather than activating an entire network, enabling higher efficiency during training and inference compared to dense models of equivalent size.

**「Impact」** Developers and organizations exploring open-weight alternatives now have access to a natively multimodal MoE model with extensive technical documentation and specialized optimizations for alternative hardware platforms.

**「Community Discussion」** Commenters noted the exceptional level of detail in the accompanying technical report, particularly regarding reinforcement learning. Some users also highlighted vendor claims of high inference throughput on Huawei chips, while others urged caution regarding real-world performance based on experiences with prior MiniMax releases.

**Tags**: `#artificial intelligence`, `#machine learning`, `#open source`, `#multimodal`, `#mixture of experts`

---

<a id="item-tech-news-6"></a>
### [Prelude 9B Open European Large Language Model Released](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude 9B has been released as an open European large language model under the Apache 2.0 license. The release provides full public transparency by including the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, configurations, code, Weights &amp; Biases logs, and evaluation results.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Background」** Most commercial and open-weight large language models withhold training datasets, intermediate checkpoints, and internal training logs, limiting independent auditability and replication by researchers.

**「Impact」** Researchers and developers gain an auditable, fully transparent open-source model and training pipeline under the Apache 2.0 license, facilitating closer study of model convergence and training dynamics.

**「Community Discussion」** Commenters praised the rare level of training observability and open-source completeness, though some expressed skepticism regarding European funding motivations and the broader global competitiveness of such initiatives.

**Tags**: `#artificial intelligence`, `#machine learning`, `#open source`, `#large language models`, `#european technology`

---

<a id="item-tech-news-7"></a>
### [NixOS 26.11 Released with Thousands of Package Updates](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 8.0/10

NixOS has released version 26.11, introducing thousands of package changes to the declarative Linux distribution. Specifically, the release includes 8,000 added packages, 25,000 updated packages, and 3,000 removed packages.

hackernews · lostmsu · Dec 3, 19:24 · [Discussion](https://news.ycombinator.com/item?id=50751083)

**「Background」** NixOS is a Linux distribution built upon the Nix package manager, which uses purely functional configuration to manage system packages and services reproducibly.

**「Impact」** Users upgrading to version 26.11 gain access to thousands of updated and newly added software packages while retaining the distribution&\#x27;s built-in rollback capabilities for system stability.

**「Community Discussion」** Commenters expressed excitement over the scale of the package updates and new contributions, while one user questioned the overall stability and quality of such a high volume of changes.

**Tags**: `#NixOS`, `#Linux`, `#Software Engineering`, `#Systems`

---

<a id="item-tech-news-8"></a>
### [Assessing the Performance Gap Between Open-Weight and Proprietary AI Models](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka&\#x27;s analysis examines the current performance gap between open-weight models and leading proprietary artificial intelligence systems. The evaluation addresses how close open-weight alternatives come to state-of-the-art closed models across various benchmarks. The findings provide quantitative context for the ongoing discussion surrounding model accessibility and capability parity.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Background」** The AI industry has experienced a widening ecosystem divide, where proprietary frontier models developed by major commercial labs often introduce advanced capabilities and scale architectures ahead of publicly released open-weight counterparts.

**「Community Discussion」** Commenters debated the precise lag between open and closed models, with estimates ranging from six to seven months depending on specific benchmarks and regional lab releases. Participants also noted that closed labs frequently adopt techniques pioneered by open-source research, such as memory-reduction algorithms, while open models continue to progress despite asymmetrical resource and hardware advantages.

**Tags**: `#artificial intelligence`, `#machine learning`, `#open source`, `#large language models`

---

<a id="item-tech-news-9"></a>
### [Major Tech Companies Issue Urgent Joint Statement on Post-Quantum Cryptography](https://simonwillison.net/2026/Dec/3/matthew-prince/) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle have issued a joint statement urging an immediate transition of encrypted systems to post-quantum standards. Cloudflare CEO Matthew Prince emphasized the urgency of the advisory, noting that the participating companies were briefed on a major development while withholding full details.

rss · Simon Willison · Dec 3, 05:06

**「Background」** Standard encryption algorithms currently in widespread use are vulnerable to potential decryption by future quantum computers capable of running large-scale Shor&\#x27;s algorithm attacks. Post-quantum cryptography refers to cryptographic algorithms designed to remain secure against both quantum and classical computers.

**「Impact」** Organizations and developers maintaining encrypted infrastructure must prepare to audit and eventually replace legacy cryptographic protocols to align with upcoming post-quantum security standards.

**Tags**: `#post-quantum cryptography`, `#encryption`, `#security`, `#cloud infrastructure`

---

<a id="item-tech-news-10"></a>
### [Molmo 3 Brings 3D Understanding and Grounding to Open Vision-Language Models](https://huggingface.co/blog/allenai/molmo3) ⭐️ 8.0/10

The Allen Institute for AI and Hugging Face have introduced Molmo 3, an open vision-language model that incorporates 3D understanding and grounding capabilities. The release expands open-source multimodal artificial intelligence by enabling models to interpret and ground objects within three-dimensional environments.

rss · Hugging Face Blog · Dec 3, 15:55

**「Background」** Molmo is a family of open multimodal AI models developed by the Allen Institute for AI to provide open alternatives that compete with proprietary vision-language systems.

<details><summary>References</summary>
<ul>
<li><a href="https://allenai.org/blog/molmo">Molmo | Ai2</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#vision-language models`, `#open source`, `#machine learning`, `#3d understanding`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Day-0 vLLM Support for Qwen4-35B-A3B](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 9.0/10

rss · vLLM Blog · Dec 4, 00:00

**「Background」** Serving complex novel models like the Qwen4-35B-A3B multimodal Mixture-of-Experts—which features a native 1M-token context, a 20B N-gram embedding table, and a 2B Multi-Token Prediction \(MTP\) module—presents severe hardware-level memory and compute overhead challenges across diverse accelerators.

**「Solution」** To fit the 1M-token context on a single GPU, the author explains that vLLM offloads the 20B N-gram table to pinned host memory and utilizes NVFP4 sparse attention for specific layers, reducing cache footprints to just 8 GiB. To combat the severe execution overhead inherent to small active-parameter models, the system employs fused CUDA graphs for MTP draft steps, distributes top-k and top-p sampling masks across SMs, and leverages Programmatic Dependent Launch \(PDL\) to overlap dependent kernel chains like gated residuals and Gated DeltaNet. Furthermore, enabling batch invariance \(\`VLLM\_BATCH\_INVARIANT=1\`\) achieves bitwise-identical logprobs between vLLM rollouts and Megatron-LM training across 10 DAPO RL steps without disabling essential optimizations, achieving 92.7% of standard rollout throughput.

**「Takeaway」** The author demonstrates that combining aggressive hardware-aware memory offloading, kernel overlapping, and batch-invariant execution enables efficient, day-0 zero-mismatch serving and RL rollouts for complex sparse architectures.

**Tags**: `#vLLM`, `#LLM Serving`, `#Hardware Acceleration`, `#Model Optimization`, `#Reinforcement Learning`

---

## GitHub Trending

<a id="item-github-trending-1"></a>
### [Cursor Releases Official Plugin Repository and Specifications](https://github.com/cursor/plugins) ⭐️ 8.0/10

Cursor has released its official plugin repository on GitHub, introducing formal plugin specifications and marketplace integrations for developer tools. Each plugin operates as a standalone directory containing a manifest file at .cursor-plugin/plugin.json. The initial collection features utility and developer tools built by Cursor and contributors, including teaching aids, agent compatibility scanners, parallel cloud agent orchestrators, and TypeScript SDK integrations.

rss · GitHub Trending - Daily · Dec 4, 05:03

**「Cursor&\#x27;s Ecosystem Foundation」** Cursor is an AI-powered code editor built as a fork of VS Code, designed to integrate large language models directly into software engineering workflows. As coding agents take on more autonomous repository tasks, maintaining structured instructions and modular tooling has become essential for consistent output.

**Tags**: `#artificial intelligence`, `#developer tools`, `#open source`, `#software engineering`

---

<a id="item-github-trending-2"></a>
### [Firecrawl Offers Knowledge Infrastructure to Connect AI Agents with the Web](https://github.com/firecrawl/firecrawl) ⭐️ 8.0/10

Firecrawl provides knowledge infrastructure designed to connect AI agents with web content and data providers. Users can choose among three deployment options: Firecrawl Local, which runs as a single binary on a local machine with an MCP server; Firecrawl Cloud, which scales operations and adds search and Alexandria data providers; and a self-hosted server option. Additionally, Firecrawl Keyless provides 1,000 free credits monthly without requiring an API key or signup.

rss · GitHub Trending - Daily · Dec 4, 05:03

**「Background」** AI agents frequently struggle to efficiently access, parse, and process raw web pages due to heavy JavaScript use and unstructured layouts. Tools like Firecrawl aim to bridge this gap by converting web pages into clean Markdown or structured data suitable for LLMs.

**Tags**: `#artificial intelligence`, `#web scraping`, `#open source`, `#software engineering`, `#agents`

---
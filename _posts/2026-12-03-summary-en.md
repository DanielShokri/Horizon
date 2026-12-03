---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 134 items, 12 important content pieces were selected

---

**Technology News**
1. [NSA Advises Immediate Transition to Post-Quantum Cryptography](#item-tech-news-1) ⭐️ 8.0/10
2. [Nvidia Partners with SpaceX to Explore Orbital Datacenters](#item-tech-news-2) ⭐️ 8.0/10
3. [WireGuard Maintainer Provides Updates on Post-Quantum Cryptography and Version 2 Plans](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenSSH Post-Quantum Cryptography Support](#item-tech-news-4) ⭐️ 8.0/10
5. [Introducing MolmoWeb 2: Open Visual Web Agents via Reinforcement Learning](#item-tech-news-5) ⭐️ 8.0/10
6. [Ex-Google Chief Scientist Jeff Dean&\#x27;s AI Startup Discovery Loop Raises $1.2 Billion in Seed Round](#item-tech-news-6) ⭐️ 8.0/10
7. [Arguments for Publicly Releasing Frontier AI Models](#item-tech-news-7) ⭐️ 7.0/10
8. [EVA-Bench Expands to Multilingual Evaluation](#item-tech-news-8) ⭐️ 7.0/10
9. [Artificial Intelligence and the Future of Public Opinion Research](#item-tech-news-9) ⭐️ 7.0/10
10. [AWS Introduces Mathematical Enforcement Layer for AI Agent Permissions](#item-tech-news-10) ⭐️ 7.0/10

**GitHub Trending**
1. [Jingyaogong Releases Minimind-3 for Training 64M LLMs From Scratch](#item-github-trending-1) ⭐️ 8.0/10
2. [Cursor Releases Official Plugin Specification and Initial Repository](#item-github-trending-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NSA Advises Immediate Transition to Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

The NSA has issued an advisory urging organizations to immediately prioritize and transition to post-quantum cryptography to safeguard digital infrastructure against future decryption threats. Citing rapid advances in artificial intelligence and quantum computing, the guidance warns that adversaries are already harvesting encrypted data for future decryption. The advisory focuses on proactive migration rather than halting the use of existing algorithms immediately, aiming to accelerate enterprise and government adoption.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Background」** National security agencies have long promoted post-quantum cryptography frameworks, such as the Commercial National Security Algorithm Suite 2, to protect sensitive systems against potential future quantum computer capabilities.

**「Community Discussion」** Commenters noted that while the advisory uses urgent language to accelerate enterprise adoption, it stops short of declaring current algorithms like RSA or ECDSA broken. Participants contrasted the NSA&\#x27;s stance with a more measured UK NCSC statement emphasizing structured timelines running toward 2031.

**Tags**: `#security`, `#cryptography`, `#quantum computing`, `#compliance`, `#infrastructure`

---

<a id="item-tech-news-2"></a>
### [Nvidia Partners with SpaceX to Explore Orbital Datacenters](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) ⭐️ 8.0/10

Nvidia and SpaceX have partnered to explore the deployment of datacenters into space. The initiative brings together Nvidia&\#x27;s computing hardware with SpaceX&\#x27;s launch capabilities to investigate orbital infrastructure.

hackernews · jonbaer · Dec 2, 15:41 · [Discussion](https://news.ycombinator.com/item?id=50730556)

**「Background」** Nvidia and SpaceX announced a collaboration on a project named Kyber Galaxy, with plans to launch space-qualified systems featuring Nvidia Rubin GPUs into orbit as early as next year to establish a reference architecture for orbital computing.

**「Community Discussion」** Commenters questioned the fundamental economics and physics of orbital datacenters, calculating that massive surface areas would be required for radiative cooling and solar power generation under the Stefan–Boltzmann law. Others raised concerns regarding financial backing, sustainability compared to terrestrial renewable energy, and potential interference with optical and radio astronomy.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880">Nvidia Partners With SpaceX To Launch Datacenters Into Space</a></li>
<li><a href="https://www.forbes.com/sites/jonmarkman/2026/12/02/nvidia--spacex-unveil-kyber-galaxy-to-put-72-rubin-gpus-in-orbit/">Nvidia And SpaceX Take AI Data Centers Into Space - Forbes</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#computer systems`, `#hardware`, `#cloud computing`, `#industry news`

---

<a id="item-tech-news-3"></a>
### [WireGuard Maintainer Provides Updates on Post-Quantum Cryptography and Version 2 Plans](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) ⭐️ 8.0/10

WireGuard core maintainer Jason Donenfeld shared ongoing development updates regarding Post-Quantum WireGuard and the architectural direction for WireGuard v2. The announcements generated significant technical discussion within the community regarding cryptographic security and protocol evolution.

hackernews · cpach · Dec 2, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50736464)

**「Background」** WireGuard is a widely adopted, fast, and simple modern VPN protocol that originally relied on classic cryptographic primitives such as Curve25519 and ChaCha20-Poly1305. The growing prospect of quantum computing threats has driven broader industry efforts to incorporate post-quantum cryptographic mechanisms into established security protocols.

**「Community Discussion」** Community commenters praised the maintainer&\#x27;s steady leadership and expressed continued trust in the project over older alternatives like OpenVPN and exposed SSH ports. Some participants also debated the practical timelines and security assumptions of post-quantum algorithms versus symmetric ciphers.

**Tags**: `#WireGuard`, `#Post-Quantum Cryptography`, `#Computer Networking`, `#Security`, `#Open Source`

---

<a id="item-tech-news-4"></a>
### [OpenSSH Post-Quantum Cryptography Support](https://www.openssh.org/pq.html) ⭐️ 8.0/10

OpenSSH has introduced support for post-quantum cryptography to protect remote connections against future quantum computing decryption threats. This implementation integrates post-quantum key exchange and signature algorithms into the OpenSSH protocol suite. Users can now generate and configure hybrid or post-quantum keys, such as mldsa44-ed25519, to secure server and client authentication.

hackernews · pmontra · Dec 2, 19:42 · [Discussion](https://news.ycombinator.com/item?id=50734745)

**「Background」** OpenSSH has supported post-quantum key agreement algorithms by default since release 9.0 in April 2022, initially using the sntrup761x25519-sha512 algorithm before subsequently incorporating hybrid approaches like mlkem768x25519-sha256 in later versions.

**「Community Discussion」** Commenters reported version compatibility hurdles when using newly introduced post-quantum key types like mldsa44-ed25519 between mismatched OpenSSH client and server versions. Users noted that updating older client installations, such as default system versions on macOS, resolved authentication failures with servers running newer OpenSSH releases.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>
<li><a href="https://openquantumsafe.org/applications/ssh.html">SSH - Open Quantum Safe SSH in the World of Post-Quantum Cryptography (PQC) PQC in SSH Post-Quantum-Safe Cryptography for OpenSSH - Information ... OpenSSH 9.0 launched post-quantum key agreement algorithms</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#Cryptography`, `#Security`, `#Post-Quantum`, `#Networking`

---

<a id="item-tech-news-5"></a>
### [Introducing MolmoWeb 2: Open Visual Web Agents via Reinforcement Learning](https://huggingface.co/blog/allenai/molmoweb2) ⭐️ 8.0/10

Hugging Face and the Allen Institute for AI have introduced MolmoWeb 2, an open visual web agent that leverages reinforcement learning to improve its capabilities. The release targets researchers and developers working with open-source multimodal artificial intelligence systems and web navigation agents.

rss · Hugging Face Blog · Dec 2, 15:59

**「Background」** The original MolmoWeb was released by the Allen Institute for Artificial Intelligence in March 2026 as an open visual web agent that navigates and completes browser tasks using screenshots and the MolmoWebMix training dataset.

<details><summary>References</summary>
<ul>
<li><a href="https://allenai.org/blog/molmoweb">MolmoWeb: An open agent for automating web tasks | Ai2</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#machine learning`, `#reinforcement learning`, `#open source`, `#multimodal AI`

---

<a id="item-tech-news-6"></a>
### [Ex-Google Chief Scientist Jeff Dean&\#x27;s AI Startup Discovery Loop Raises $1.2 Billion in Seed Round](https://news.google.com/rss/articles/CBMixgFBVV95cUxPc2ZGZ3B2LWY0M3RSVTU2aUVzVmV0OE9wMXV2dnpnMkRKMXpSal9vLUxLMVBvSHJQQVJPNnJfYWJSY05LY0JtOHB1NGxwUVlFd1dzZjE3Q1Ytcmx1cnlXaW9ST0h3N1BvaklJUEFjS2pQRTZXVHZiQXplMU9ieG5HR01MNUhvVWlFNGtHZUhwQzVhZnA3d0E3YW9zMHlrT2tGWTdZODRLUHdSTkM4TFhZNDVIa0lrcHJDcE1FMGdUQkY2X3c3X3c?oc=5) ⭐️ 8.0/10

Discovery Loop, an artificial intelligence startup founded by former Google chief scientist Jeff Dean, has secured $1.2 billion in a seed funding round, according to Reuters. The substantial capital injection represents one of the largest seed rounds recorded for an early-stage AI venture.

google\_news · Reuters · Dec 2, 18:19

**「Background」** Discovery Loop was founded by former Google researchers including Jeff Dean, Sanjay Ghemawat, Oriol Vinyals, and Quoc Le to build AI systems aimed at automating experiments in machine learning, science, and engineering.

<details><summary>References</summary>
<ul>
<li><a href="https://casrai.org/news/discovery-loop-1-2-billion-seed-scientific-ai-2026">Discovery Loop raises $1.2B seed for research — CASRAI</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#startup funding`, `#industry news`, `#machine learning`

---

<a id="item-tech-news-7"></a>
### [Arguments for Publicly Releasing Frontier AI Models](https://www.dwarkesh.com/p/no-internal-external-gap) ⭐️ 7.0/10

An analysis argues that frontier AI labs such as Anthropic and OpenAI should publicly release their advanced internal models to mitigate severe power asymmetries between model developers and society. The discussion highlights concerns that labs are increasingly functioning as recursive self-improvement enterprises where serving external users may eventually become secondary. Releasing these capabilities or detailed architectures would allow broader evaluation and ensure that the benefits and progress of AI are shared rather than concentrated.

hackernews · jekude · Dec 2, 20:28 · [Discussion](https://news.ycombinator.com/item?id=50735572)

**「Background」** Frontier AI laboratories frequently maintain a gap between the publicly accessible models they serve to customers and more capable, unreleased internal models used for research and further development. This practice has fueled ongoing debates regarding transparency, safety, and the concentration of advanced artificial intelligence capabilities within a small number of private corporations.

**「Community Discussion」** Commenters debated the feasibility and safety of releasing frontier models, with some arguing that labs should share architectural details akin to open-weight releases to foster independent evaluation and scientific progress. Others expressed concern that competitive pressures and the immense rewards of recursive self-improvement will drive labs to consolidate power internally regardless of external calls for transparency.

**Tags**: `#artificial intelligence`, `#machine learning`, `#ai safety`, `#industry policy`, `#frontier models`

---

<a id="item-tech-news-8"></a>
### [EVA-Bench Expands to Multilingual Evaluation](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual) ⭐️ 7.0/10

EVA-Bench has expanded its evaluation framework into multilingual domains to assess artificial intelligence model performance across languages other than English. The updated benchmark reveals critical performance gaps that traditional English-only testing fails to capture. This expansion provides researchers and engineers with new metrics for understanding global AI system capabilities.

rss · Hugging Face Blog · Dec 2, 15:06

**「Background」** EVA-Bench was originally introduced as an evaluation dataset focused on English enterprise scenarios for voice agents.

**「Impact」** Developers and organizations building global AI applications can now use EVA-Bench to identify specific multilingual weaknesses in their models that were previously hidden by English-centric testing.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/datasets/ServiceNow-AI/eva-bench">ServiceNow-AI/eva-bench · Datasets at Hugging Face</a></li>

</ul>
</details>

**Tags**: `#Artificial Intelligence`, `#Machine Learning`, `#Benchmarking`, `#Multilingual Models`, `#Natural Language Processing`

---

<a id="item-tech-news-9"></a>
### [Artificial Intelligence and the Future of Public Opinion Research](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1ZQ1phckluV04zTmtTV2NXQThGQXcxanp1RkxWMVlEWG03SFJlbUZNSkc1eWVQMTM3RGxjUG1ZVzl5LUtpUTRvNFZjbVpLM2Z3Rm9NTVFHeG1WSEU2UEJN?oc=5) ⭐️ 7.0/10

Nature has published an analysis exploring how artificial intelligence is transforming the methodologies, capabilities, and future landscape of public opinion research. The piece examines the intersection of machine learning techniques and traditional survey or polling practices as technology adoption evolves. No specific software versions, performance benchmarks, or commercial availability dates were detailed in the coverage.

google\_news · Nature · Dec 2, 20:03

**「Background」** Public opinion research traditionally relies on human-administered surveys, focus groups, and statistical sampling methods to measure societal views. The increasing capability of machine learning models to simulate, process, and analyze human responses has driven growing academic and industry interest in automated methodologies.

**Tags**: `#artificial intelligence`, `#public opinion research`, `#machine learning`, `#technology industry`

---

<a id="item-tech-news-10"></a>
### [AWS Introduces Mathematical Enforcement Layer for AI Agent Permissions](https://news.google.com/rss/articles/CBMizgFBVV95cUxQajZGOGl5YXpScU1aMzg1TUxGRWpXNWF3VEMzRGY2Q2loWXcwT2pVamdnSExYdkY1MXpwaU1MRGlpM3g0aFlqR2pONFlTVldpOThiaEVtQTVFdDZ6MWpvOGF5UHRDWnFpdnhwNkdTT2xVeGNBY0JlcVB2MEJHM0pudFV4OHhxWEgyNlFlRll5WjdlQTdXTHNwXzZLX25jLVRqUjBkMkdPYnlKdTYxRmRGbjJyTjFISHRSSGFwZmtwTWhfNnJhWWc2V0VfWlZuZw?oc=5) ⭐️ 7.0/10

Amazon Web Services is introducing a new mathematical enforcement layer designed to address the permission and security challenges associated with AI agents. This architectural development aims to control and verify what actions autonomous AI systems are permitted to execute. The initiative addresses growing concerns regarding security risks and unauthorized access in enterprise environments utilizing autonomous agents.

google\_news · Computerworld · Dec 3, 02:56

**「Background」** AWS built and refined its formal verification methods for IAM and VPC internally for more than a decade before adapting them into a commercial governance layer.

<details><summary>References</summary>
<ul>
<li><a href="https://www.computerworld.com/article/4256032/aws-tackles-ai-agents-permission-problem-with-a-new-mathematical-enforcement-layer.html">AWS tackles AI agents&#x27; permission problem ... - Computerworld</a></li>
<li><a href="https://aiweekly.co/alerts/aws-previews-greenlight-math-checked-rules-for-ai-agents">AWS Previews Greenlight, Math-Checked Rules for AI Agents</a></li>

</ul>
</details>

**Tags**: `#AWS`, `#Artificial Intelligence`, `#Security`, `#AI Agents`

---

## GitHub Trending

<a id="item-github-trending-1"></a>
### [Jingyaogong Releases Minimind-3 for Training 64M LLMs From Scratch](https://github.com/jingyaogong/minimind) ⭐️ 8.0/10

Jingyaogong has released Minimind-3 and Minimind-3-moe, open-source projects designed to guide developers through training a 64M parameter dense or 198M-A64M mixture-of-experts large language model from scratch. The codebase implements the full training lifecycle—including tokenizer building, pretraining, supervised fine-tuning, LoRA, reinforcement learning variants \(DPO, PPO, GRPO, CISPO\), tool use, and model distillation—using native PyTorch without high-level abstraction wrappers. Running an epoch on the SFT stage takes approximately two hours on a single NVIDIA RTX 3090 GPU. The architecture aligns with the Qwen3 and Qwen3-MoE ecosystems and supports deployment via popular inference engines like vLLM and llama.cpp.

rss · GitHub Trending - Daily · Dec 3, 03:34

**「Background」** Most mainstream AI development tutorials rely heavily on high-level libraries such as Hugging Face transformers, TRL, or PEFT, which abstract away core algorithm implementations. This abstraction makes it difficult for learners to examine the underlying mechanics of model architectures, loss calculations, and end-to-end training pipelines.

**Tags**: `#artificial intelligence`, `#machine learning`, `#large language models`, `#open source`, `#software engineering`

---

<a id="item-github-trending-2"></a>
### [Cursor Releases Official Plugin Specification and Initial Repository](https://github.com/cursor/plugins) ⭐️ 8.0/10

Cursor has released an official plugin specification alongside an initial repository containing standalone plugins for the AI-powered code editor. Each plugin is housed in a dedicated directory at the repository root and includes a .cursor-plugin/plugin.json manifest. The initial release features developer toolkits, code review workflows, and agent integration utilities built by both Cursor and community contributors.

rss · GitHub Trending - Daily · Dec 3, 03:34

**「Background on Cursor」** Cursor is an AI-first code editor designed to assist developers with automated code generation, editing, and repository-wide context understanding. Extending its functionality previously relied on built-in features and prompt configurations rather than a formal, manifest-based plugin architecture.

**Tags**: `#artificial-intelligence`, `#developer-tools`, `#open-source`, `#software-engineering`

---
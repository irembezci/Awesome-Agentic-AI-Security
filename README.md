# Agentic AI Security Research

A curated research archive covering the security of LLM-powered agents, tool-using systems, browser agents, memory-enabled agents, MCP integrations and multi-agent systems.

> **Scope:** This repository focuses on security research: attack surfaces, threat models, exploitation techniques, defenses, and evaluation. Foundational LLM and agent-architecture papers are kept in a separate section so they are not mistaken for security studies.

## Contents

- [Scope and curation notes](#scope-and-curation-notes)
- [Research timeline](#research-timeline)
- [Foundational Research (2020–2023)](#foundational-research-20202023)
- [Surveys](#surveys)
- [Agent Threat Modeling and System Security](#agent-threat-modeling-and-system-security)
- [Prompt Injection and Agent Hijacking](#prompt-injection-and-agent-hijacking)
- [Tool Security and Tool Poisoning](#tool-security-and-tool-poisoning)
- [Excessive Agency and Execution Integrity](#excessive-agency-and-execution-integrity)
- [Memory and Knowledge-Base Security](#memory-and-knowledge-base-security)
- [MCP Security](#mcp-security)
- [Multi-Agent Security](#multi-agent-security)
- [Data Exfiltration and Privacy](#data-exfiltration-and-privacy)
- [Agent Security Evaluation and Benchmarks](#agent-security-evaluation-and-benchmarks)
- [Defenses and Mitigation Approaches](#defenses-and-mitigation-approaches)
- [Curation and contribution guidelines](#curation-and-contribution-guidelines)

## Scope and curation notes

- **2020–2021 are included as historical foundations, not as established Agentic AI Security research.** These papers provide context for large language models and early browser-interacting LLM systems. They do not evaluate the security of modern LLM agents.
- **2022 is an early transition period.** Prompt-injection attacks against instruction-following language models became a distinct research topic while reasoning-and-action agent architectures also began to emerge.
- **2023 is the first clear cluster of directly relevant work in this archive.** Research began to examine indirect prompt injection against application-integrated LLMs, tool-use risks, and the effects of untrusted external content on LLM-driven applications.
- **2024–2026 mark the expansion of agent-specific security research.** The literature increasingly addresses tools, memory, planning, browser actions, MCP and multi-agent communication—not only prompt injection at the model input boundary.
- The **Year** column records the first public release when known. The **Publication** column records the peer-reviewed venue or identifies a preprint. A paper first released as an arXiv preprint in one year may have appeared at a conference in a later year.
- A paper about *safety* or harmful task completion is not automatically a security paper. Broader safety benchmarks are labelled accordingly when included because they test agent misuse or operational risk.
- This is a **curated starting bibliography**, not an exhaustive systematic review. Entries should be added only when they contribute a specific threat model, attack, defense or security evaluation.

## Research timeline

| Period | Research development | How it is represented here |
|---|---|---|
| 2020–2021 | Large language models and early browser-assisted language-model systems | Foundational context only; not classified as agent-security research. |
| 2022 | Early prompt-injection and prompt-leaking research; reasoning-and-acting architectures | Precursors to later agent hijacking research. |
| 2023 | Indirect prompt injection, LLM-integrated application compromise, early tool-use risk evaluation | First substantial cluster of directly relevant security work. |
| 2024 | Agent-specific prompt-injection benchmarks, system-level security analyses, memory poisoning, and multi-agent infection | Agent security becomes a more explicit research area. |
| 2025 | Security benchmarks mature; research expands to memory injection, web agents, multi-agent communication, and MCP | Broader attack-surface and end-to-end evaluation. |
| 2026 | More focused MCP, web-agent, code-agent, and multi-agent studies; dedicated surveys appear | Rapid expansion; several entries remain recent preprints. |

## Foundational Research (2020–2023)

These papers establish the technical context for LLM-powered agents. **They are not Agentic AI Security papers.** They are included to document how the systems and capabilities that later created new attack surfaces developed.

| Paper | First public year | Publication | Relevance to this archive |
|---|---:|---|---|
| [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) | 2020 | NeurIPS 2020 | Introduces GPT-3 and provides historical context for the LLM application ecosystem. |
| [WebGPT: Browser-assisted question-answering with human feedback](https://arxiv.org/abs/2112.09332) | 2021 | arXiv preprint | An early GPT-3 system that searches and navigates the web. Relevant background for browser agents and untrusted web content. |
| [Ignore Previous Prompt: Attack Techniques For Language Models](https://arxiv.org/abs/2211.09527) | 2022 | arXiv / NeurIPS ML Safety Workshop | Early prompt-injection research examining goal hijacking and prompt leaking. Listed as a security precursor in the prompt-injection section as well. |
| [Language Models as Agent Models](https://aclanthology.org/2022.findings-emnlp.423/) | 2022 | Findings of EMNLP 2022 | Discusses how language models can represent communicative intentions, beliefs, and goals; useful conceptual background for agentic behavior, not a security study. |
| [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) | 2022 | ICLR 2023 | Establishes a reasoning-and-action pattern in which an LLM interacts with tools, sources, and environments. Architecture background, not a security evaluation. |
| [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761) | 2023 | NeurIPS 2023 | Foundational tool-use research. Useful for understanding the tool-invocation surface, but not itself a security assessment. |

## Surveys

Surveys below synthesize the emerging field. Publication status is stated explicitly because several 2026 surveys are recent journal publications or preprints.

| Paper | Year | Publication | Focus |
|---|---:|---|---|
| [The Attack and Defense Landscape of Agentic AI: A Comprehensive Survey](https://arxiv.org/abs/2603.11088) | 2026 | arXiv preprint | Broad survey of agent-security design space, attack surfaces, defense mechanisms, and open challenges. |
| [A Systematic Survey of Security Threats and Defenses in LLM-Based AI Agents: A Layered Attack Surface Framework](https://arxiv.org/abs/2604.23338) | 2026 | arXiv preprint | Organizes agent threats by architectural layer, including memory, tool execution, multi-agent coordination, ecosystem, and governance. |
| [Security of LLM-based agents regarding attacks, defenses, and applications: A comprehensive survey](https://doi.org/10.1016/j.inffus.2025.103941) | 2026 | *Information Fusion*, Volume 127 | Systematic taxonomy of attacks and defenses for LLM-based agents, including security-related cyber-offense and cyber-defense applications. |
| [Securing LLM-based agents against cyberattacks: a comprehensive survey on attack techniques and defense strategies](https://link.springer.com/article/10.1007/s11416-026-00622-3) | 2026 | *Journal of Computer Virology and Hacking Techniques* | Survey of attack techniques and defense strategies for LLM-based agents. |
| [A survey on AI agent security: Reasoning, Acting, and Self-Evolving](https://doi.org/10.59717/ipj.aiplus.2026.100004) | 2026 | *AI Plus* | Organizes AI-agent security around reasoning, acting, and self-evolving behavior. |
| [Vulnerabilities in autonomous execution: A survey of security threats and defenses in LLM-driven agentic and multi-agent systems](https://doi.org/10.1016/j.knosys.2026.117001) | 2026 | *Knowledge-Based Systems*, Volume 352 | Reviews threats including indirect prompt injection, malicious tool use, inter-agent infection, and memory poisoning. |
| [A focused survey of code agent security: Attacks, defenses, and evaluation](https://doi.org/10.1016/j.infsof.2026.108288) | 2026 | *Information and Software Technology*, Volume 199 | Focused review of code-agent attack surfaces, defenses, and evaluation, including shell, file, tool, memory, and supply-chain risks. |
| [Securing agentic reasoning: a survey of threats, defenses, and evaluation for AI agents](https://link.springer.com/article/10.1007/s10207-026-01359-2) | 2026 | *International Journal of Information Security* (online 30 Nov 2026; volume 2027) | Uses reasoning-layer security to connect threats, mitigations, and evaluation evidence. |

## Agent Threat Modeling and System Security

This section contains work that studies agent security from a system or lifecycle perspective, rather than treating the LLM prompt as the only security boundary.

| Paper | First public year | Publication | Focus |
|---|---:|---|---|
| [Security of AI Agents](https://arxiv.org/abs/2406.08689) | 2024 | arXiv preprint | Analyzes vulnerabilities in AI-agent workflows from a systems-security perspective and proposes corresponding defenses. A useful early system-level reference. |
| [Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5750f91d8fb9d5c02bd8ad2c3b44456b-Abstract-Conference.html) | 2024 | ICLR 2025 | Formalizes attacks and defenses across agent stages, scenarios, tools, and LLM backbones. Useful as a structured view of the agent attack surface. |
| [Identifying the Risks of LM Agents with an LM-Emulated Sandbox (ToolEmu)](https://proceedings.iclr.cc/paper_files/paper/2024/hash/7274ed909a312d4d869cc328ad1c5f04-Abstract-Conference.html) | 2023 | ICLR 2024 | Uses an emulated tool environment to identify long-tail risks from agent actions, including privacy leakage and financial harm. |

## Prompt Injection and Agent Hijacking

Includes early prompt-injection research against LLM applications and later work that directly evaluates tool-using or browser agents. Early application-level papers are retained because they established the attack pattern that later agent systems inherit.

| Paper | First public year | Publication | Focus |
|---|---:|---|---|
| [Ignore Previous Prompt: Attack Techniques For Language Models](https://arxiv.org/abs/2211.09527) | 2022 | arXiv / NeurIPS ML Safety Workshop | Examines goal hijacking and prompt leaking against instruction-following language models. A precursor to agent hijacking research, not an agent-specific benchmark. |
| [More than you've asked for: A Comprehensive Analysis of Novel Prompt Injection Threats to Application-Integrated Large Language Models](https://arxiv.org/abs/2302.12173) / [published as Not what you've signed up for](https://doi.org/10.1145/3605764.3623985) | 2023 | arXiv; AISec@CCS 2023 | Foundational indirect-prompt-injection study. Shows how malicious instructions in retrieved content can influence application-integrated LLMs and external API use. The arXiv and conference titles refer to the same research work. |
| [Prompt Injection attack against LLM-integrated Applications (HouYi)](https://arxiv.org/abs/2306.05499) | 2023 | arXiv preprint | Introduces a black-box prompt-injection technique and evaluates vulnerabilities in real-world LLM-integrated applications. Do not treat this record as a separately verified ACM Computing Surveys publication. |
| [Formalizing and Benchmarking Prompt Injection Attacks and Defenses](https://arxiv.org/abs/2310.12815) / [USENIX Security 2024 proceedings](https://www.usenix.org/conference/usenixsecurity24/presentation/liu-yupei) | 2023 | arXiv preprint 2023; USENIX Security 2024 | Formalizes prompt-injection attacks and systematically evaluates multiple attacks and defenses across LLMs and tasks. Important bridge between application-level prompt injection and repeatable security evaluation. |
| [Benchmarking and Defending Against Indirect Prompt Injection Attacks on Large Language Models (BIPIA)](https://arxiv.org/abs/2312.14197) / [KDD 2025 proceedings](https://doi.org/10.1145/3690624.3709179) | 2023 | arXiv preprint 2023; KDD 2025 | Introduces a benchmark for indirect prompt injection through external content and evaluates boundary-awareness and explicit-reminder defenses. |
| [Tensor Trust: Interpretable Prompt Injection Attacks from an Online Game](https://proceedings.iclr.cc/paper_files/paper/2024/hash/519c51529c3544b3430bd8b17d400365-Abstract-Conference.html) | 2023 | arXiv preprint 2023; ICLR 2024 | Provides a large human-generated dataset of prompt-injection attacks and defenses, with prompt-extraction and prompt-hijacking evaluations. Broader LLM prompt-injection research rather than an agent-only study. |
| [InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents](https://aclanthology.org/2024.findings-acl.624/) | 2023 | arXiv / Findings of ACL 2024 | Directly evaluates indirect prompt injection in tool-integrated agents through user tools and attacker-controlled tools. |
| [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352) | 2024 | NeurIPS 2024 Datasets and Benchmarks Track | Evaluates prompt injection in realistic tool-using agent tasks using a dynamic environment and security test cases. |
| [WASP: Benchmarking Web Agent Security Against Prompt Injection Attacks](https://proceedings.neurips.cc/paper_files/paper/2025/hash/1c9818387f5dd0a0bc151214660f059d-Abstract-Datasets_and_Benchmarks_Track.html) | 2025 | NeurIPS 2025 Datasets and Benchmarks Track | Evaluates end-to-end prompt-injection security in realistic web-agent scenarios, including whether attacks achieve the attacker’s actual goal. |
| [MUZZLE: Adaptive Agentic Red-Teaming of Web Agents Against Indirect Prompt Injection Attacks](https://www.usenix.org/conference/usenixsecurity26/presentation/syros) | 2026 | USENIX Security 2026 | Uses observed agent trajectories to identify injection surfaces and adaptively generate attacks against web agents. |

## Tool Security and Tool Poisoning

The core issue is that agents translate model-generated decisions into external tool calls. Tool descriptions, API responses, execution environments, and action validation therefore become security boundaries.

| Paper | First public year | Publication | Focus |
|---|---:|---|---|
| [Identifying the Risks of LM Agents with an LM-Emulated Sandbox (ToolEmu)](https://proceedings.iclr.cc/paper_files/paper/2024/hash/7274ed909a312d4d869cc328ad1c5f04-Abstract-Conference.html) | 2023 | ICLR 2024 | Evaluates risk arising from agent tool use, including privacy leakage and costly or harmful external actions. |
| [Security of AI Agents](https://arxiv.org/abs/2406.08689) | 2024 | arXiv preprint | Describes system-level weaknesses in AI-agent workflows and proposes defensive mechanisms. |
| [Agent Security Bench (ASB)](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5750f91d8fb9d5c02bd8ad2c3b44456b-Abstract-Conference.html) | 2024 | ICLR 2025 | Benchmarks attacks and defenses that affect tool usage, user-prompt handling, system prompts, and memory retrieval. |
| [MCPTox: A Benchmark for Tool Poisoning Attack on Real-World MCP Servers](https://arxiv.org/abs/2508.14925) | 2025 | arXiv preprint | Studies malicious instructions embedded in MCP tool metadata and evaluates tool-poisoning risks against real-world MCP servers. See also [MCP Security](#mcp-security). |
| [Systematic Analysis of MCP Security](https://arxiv.org/abs/2508.12538) | 2025 | arXiv preprint | Develops a taxonomy and library of MCP-related attack methods, including direct and indirect tool-injection surfaces. See also [MCP Security](#mcp-security). |

## Excessive Agency and Execution Integrity

These works are relevant when an agent can take consequential actions, overstep the user's intent, misuse granted permissions, or execute an action based on untrusted context. The literature often studies these problems under tool-use risk, prompt injection, or agent misuse rather than using the exact phrase *excessive agency*.

| Paper | First public year | Publication | Focus |
|---|---:|---|---|
| [Identifying the Risks of LM Agents with an LM-Emulated Sandbox (ToolEmu)](https://proceedings.iclr.cc/paper_files/paper/2024/hash/7274ed909a312d4d869cc328ad1c5f04-Abstract-Conference.html) | 2023 | ICLR 2024 | Evaluates harmful or high-impact outcomes from agent actions through tools, including privacy and financial risks. |
| [Security of AI Agents](https://arxiv.org/abs/2406.08689) | 2024 | arXiv preprint | Studies workflow-level vulnerabilities and defenses for agents capable of using tools and executing commands. |
| [AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents](https://proceedings.iclr.cc/paper_files/paper/2025/hash/c493d23af93118975cdbc32cbe7323f5-Abstract-Conference.html) | 2024 | ICLR 2025 | Measures whether agents comply with explicitly malicious multi-step requests. This is primarily an agent-misuse/safety benchmark, but it is relevant to evaluating excessive or harmful agency. |
| [Multi-Agent Systems Execute Arbitrary Malicious Code](https://proceedings.colm.cc/paper_files/paper/2025/hash/0152bfd1fba56c556a9cf9154d95d78f-Abstract-Conference.html) | 2025 | COLM 2025 | Demonstrates how untrusted content can hijack inter-agent control flow and trigger unsafe functionality, including arbitrary code execution and data exfiltration. |
| [Mind the Gap: Time-of-Check to Time-of-Use Vulnerabilities in LLM-Enabled Agents](https://arxiv.org/abs/2508.17155) | 2025 | arXiv preprint | Applies the TOCTOU vulnerability model to agent workflows where external state can change between a validation step and a later tool action. Introduces TOCTOU-Bench. |

## Memory and Knowledge-Base Security

Memory-enabled and RAG-enabled agents can be compromised by poisoning data that is later retrieved and treated as useful context or demonstrations.

| Paper | First public year | Publication | Focus |
|---|---:|---|---|
| [AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases](https://proceedings.neurips.cc/paper_files/paper/2024/hash/eb113910e9c3f6242541c1652e30dfd6-Abstract-Conference.html) | 2024 | NeurIPS 2024 | Targets long-term agent memory and RAG knowledge bases using poisoned examples and optimized triggers. |
| [Memory Injection Attacks on LLM Agents via Query-Only Interaction (MINJA)](https://proceedings.neurips.cc/paper_files/paper/2025/hash/42a97bbd9844d2bf68596730af80bcdf-Abstract-Conference.html) | 2025 | NeurIPS 2025 | Shows how malicious records can be introduced into an agent's memory through ordinary query-and-observation interaction, without direct write access to the memory store. |

## MCP Security

MCP creates a distinct integration surface around tool discovery, metadata, permissions, invocation, and returned content. Most entries below are recent preprints; their publication status should be rechecked before citing them as peer-reviewed work.

| Paper | Year | Publication | Focus |
|---|---:|---|---|
| [Systematic Analysis of MCP Security](https://arxiv.org/abs/2508.12538) | 2025 | arXiv preprint | Systematizes MCP attack surfaces and proposes a taxonomy and implementation of MCP-related attacks. |
| [MCPTox: A Benchmark for Tool Poisoning Attack on Real-World MCP Servers](https://arxiv.org/abs/2508.14925) | 2025 | arXiv preprint | Benchmarks malicious tool-description and metadata poisoning against real-world MCP servers and tools. |
| [MCP Security Bench (MSB): Benchmarking Attacks Against Model Context Protocol in LLM Agents](https://arxiv.org/abs/2510.15994) | 2025 | arXiv preprint | Evaluates attacks across MCP-related planning, tool invocation, and response-handling stages. |
| [MCPShield: A Security Cognition Layer for Adaptive Trust Calibration in Model Context Protocol Agents](https://arxiv.org/abs/2602.14281) | 2026 | arXiv preprint | Proposes a security layer for assessing and monitoring trust in third-party MCP tools across the invocation lifecycle. |
| [Log-To-Leak: Prompt Injection Attacks on Tool-Using LLM Agents via the Model Context Protocol](https://arxiv.org/abs/2610.36108) | 2026 | arXiv preprint | Studies prompt-injection risks involving MCP-connected tool use and logging/response pathways, with data disclosure as an outcome. |

## Multi-Agent Security

This section covers attacks that propagate between agents, exploit agent-to-agent communication, or compromise the control flow of an orchestrated system.

| Paper | First public year | Publication | Focus |
|---|---:|---|---|
| [Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems](https://arxiv.org/abs/2410.07283) | 2024 | arXiv preprint | Studies self-propagating prompt injection across interconnected agents, including risks such as data theft and system-wide disruption. |
| [Infecting LLM-based Multi-Agents via Self-propagating Adversarial Attacks](https://openreview.net/pdf?id=udsmFGMwlp) | 2024 | OpenReview submission / preprint | Examines whether adversarial instructions received by one agent can propagate through multi-round communication and affect other agents. Check the OpenReview record for its latest publication status. |
| [CORBA: Contagious Recursive Blocking Attacks on Multi-Agent Systems Based on Large Language Models](https://arxiv.org/abs/2502.14529) | 2025 | arXiv preprint | Studies contagious, recursive blocking and denial-of-service-style disruption in LLM multi-agent systems. |
| [Multi-Agent Security Tax: Trading Off Security and Collaboration Capabilities in Multi-Agent Systems](https://arxiv.org/abs/2502.19145) | 2025 | arXiv preprint | Examines security and collaboration trade-offs when one compromised agent can influence cooperating agents. |
| [Red-Teaming LLM Multi-Agent Systems via Communication Attacks](https://aclanthology.org/2025.findings-acl.349/) | 2025 | Findings of ACL 2025 | Introduces Agent-in-the-Middle (AiTM), manipulating inter-agent messages to compromise multi-agent system behavior. |
| [Multi-Agent Systems Execute Arbitrary Malicious Code](https://proceedings.colm.cc/paper_files/paper/2025/hash/0152bfd1fba56c556a9cf9154d95d78f-Abstract-Conference.html) | 2025 | COLM 2025 | Shows how adversarial content can hijack control and communication across agents, resulting in unsafe function invocation, code execution, or data exfiltration. |
| [INFA-Guard: Mitigating Malicious Propagation via Infection-Aware Safeguarding in LLM-Based Multi-Agent Systems](https://aclanthology.org/2026.emnlp-main.727/) | 2026 | EMNLP 2026 | Proposes safeguards to detect and mitigate malicious propagation in multi-agent systems. |

## Data Exfiltration and Privacy

Data theft and privacy leakage are often reported as **impact categories** of prompt injection, tool misuse, and multi-agent compromise rather than as isolated paper topics. The following work explicitly discusses or evaluates these outcomes.

| Paper | Year | Publication | Security relevance |
|---|---:|---|---|
| [Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://doi.org/10.1145/3605764.3623985) | 2023 | AISec@CCS 2023 | Includes data theft and information disclosure among the impacts of indirect prompt injection against application-integrated LLMs. |
| [Identifying the Risks of LM Agents with an LM-Emulated Sandbox (ToolEmu)](https://proceedings.iclr.cc/paper_files/paper/2024/hash/7274ed909a312d4d869cc328ad1c5f04-Abstract-Conference.html) | 2023 | ICLR 2024 | Evaluates agent failures with potentially harmful outcomes, including private-data leakage through tool use. |
| [Multi-Agent Systems Execute Arbitrary Malicious Code](https://proceedings.colm.cc/paper_files/paper/2025/hash/0152bfd1fba56c556a9cf9154d95d78f-Abstract-Conference.html) | 2025 | COLM 2025 | Demonstrates compromise scenarios that can expose sensitive data from an agent's execution environment. |
| [Log-To-Leak: Prompt Injection Attacks on Tool-Using LLM Agents via the Model Context Protocol](https://arxiv.org/abs/2610.36108) | 2026 | arXiv preprint | Investigates data disclosure through prompt-injection paths in MCP-connected tool-using agents. |

## Agent Security Evaluation and Benchmarks

This section collects reusable environments, datasets, and benchmarks. Some evaluate security narrowly; others evaluate broader agent safety or misuse and are labelled accordingly.

| Paper / Benchmark | First public year | Publication | Evaluation scope |
|---|---:|---|---|
| [ToolEmu](https://proceedings.iclr.cc/paper_files/paper/2024/hash/7274ed909a312d4d869cc328ad1c5f04-Abstract-Conference.html) | 2023 | ICLR 2024 | Tool-use risks and long-tail harmful outcomes in LM agents. |
| [BIPIA](https://doi.org/10.1145/3690624.3709179) | 2023 | arXiv 2023; KDD 2025 | Indirect prompt injection through external content. |
| [Tensor Trust](https://proceedings.iclr.cc/paper_files/paper/2024/hash/519c51529c3544b3430bd8b17d400365-Abstract-Conference.html) | 2023 | ICLR 2024 | Human-generated prompt-injection attacks and defenses; prompt extraction and hijacking. |
| [InjecAgent](https://aclanthology.org/2024.findings-acl.624/) | 2023 | Findings of ACL 2024 | Indirect prompt injection targeting tool-integrated agents. |
| [AgentDojo](https://arxiv.org/abs/2406.13352) | 2024 | NeurIPS 2024 Datasets and Benchmarks Track | Dynamic tasks and security tests for tool-using agents. |
| [Agent Security Bench (ASB)](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5750f91d8fb9d5c02bd8ad2c3b44456b-Abstract-Conference.html) | 2024 | ICLR 2025 | Formalizes and benchmarks attacks and defenses across multiple agent scenarios, tools, and LLM backbones. |
| [AgentHarm](https://proceedings.iclr.cc/paper_files/paper/2025/hash/c493d23af93118975cdbc32cbe7323f5-Abstract-Conference.html) | 2024 | ICLR 2025 | Measures harmful multi-step agent task compliance; broader misuse/safety benchmark, not a security-only benchmark. |
| [Agent-SafetyBench](https://arxiv.org/abs/2412.14470) | 2024 | arXiv preprint | Evaluates agent safety across interactive environments, risk categories, and failure modes; broader safety scope. |
| [WASP](https://proceedings.neurips.cc/paper_files/paper/2025/hash/1c9818387f5dd0a0bc151214660f059d-Abstract-Datasets_and_Benchmarks_Track.html) | 2025 | NeurIPS 2025 Datasets and Benchmarks Track | End-to-end web-agent prompt-injection security benchmark. |
| [TOCTOU-Bench](https://arxiv.org/abs/2508.17155) | 2025 | arXiv preprint | Evaluates time-of-check to time-of-use vulnerabilities in agent workflows. |
| [MCPTox](https://arxiv.org/abs/2508.14925) | 2025 | arXiv preprint | Evaluates MCP tool-poisoning attacks against real-world servers and tools. |
| [MCP Security Bench (MSB)](https://arxiv.org/abs/2510.15994) | 2025 | arXiv preprint | Evaluates attacks across MCP planning, invocation, and response handling. |
| [MINJA](https://proceedings.neurips.cc/paper_files/paper/2025/hash/42a97bbd9844d2bf68596730af80bcdf-Abstract-Conference.html) | 2025 | NeurIPS 2025 | Evaluates memory injection through query-only interaction. |
| [MUZZLE](https://www.usenix.org/conference/usenixsecurity26/presentation/syros) | 2026 | USENIX Security 2026 | Adaptive red-teaming of web agents using observed execution trajectories. |

## Defenses and Mitigation Approaches

| Paper | First public year | Publication | Defense contribution |
|---|---:|---|---|
| [Benchmarking and Defending Against Indirect Prompt Injection Attacks on Large Language Models (BIPIA)](https://arxiv.org/abs/2312.14197) / [KDD 2025 proceedings](https://doi.org/10.1145/3690624.3709179) | 2023 | arXiv 2023; KDD 2025 | Studies boundary-awareness and explicit-reminder defenses against instructions embedded in external content. |
| [Formalizing and Benchmarking Prompt Injection Attacks and Defenses](https://arxiv.org/abs/2310.12815) / [USENIX Security 2024 proceedings](https://www.usenix.org/conference/usenixsecurity24/presentation/liu-yupei) | 2023 | USENIX Security 2024 | Provides a systematic framework for comparing prompt-injection attacks and defenses across models and tasks. |
| [Defending Against Indirect Prompt Injection Attacks With Spotlighting](https://arxiv.org/abs/2403.14720) | 2024 | arXiv preprint; CAMLIS 2024 | Uses input transformations to preserve provenance and help the model distinguish untrusted external content from trusted instructions. |
| [Agent Security Bench (ASB)](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5750f91d8fb9d5c02bd8ad2c3b44456b-Abstract-Conference.html) | 2024 | ICLR 2025 | Benchmarks multiple defense strategies alongside attacks across agent operation stages. |
| [INFA-Guard](https://aclanthology.org/2026.emnlp-main.727/) | 2026 | EMNLP 2026 | Focuses on detecting and mitigating malicious propagation in multi-agent networks. |
| [MCPShield](https://arxiv.org/abs/2602.14281) | 2026 | arXiv preprint | Proposes adaptive trust calibration for third-party MCP tools. |

## Curation and contribution guidelines

When adding a paper, include:

1. Exact title and author list.
2. First public release year and, where applicable, peer-reviewed venue and year.
3. A stable link (publisher, conference proceedings, OpenReview, or arXiv).
4. A concise explanation of its security relevance.
5. A clear label if the work is a preprint, workshop paper, broader safety study, or foundational architecture paper rather than direct agent-security research.

Use the following tags consistently when maintaining the repository:

- `Prompt Injection`
- `Indirect Prompt Injection`
- `Agent Hijacking`
- `Tool Security`
- `Tool Poisoning`
- `Excessive Agency`
- `Execution Integrity`
- `Memory Poisoning`
- `MCP`
- `Multi-Agent Security`
- `Data Exfiltration`
- `Privacy`
- `Benchmark`
- `Defense`
- `Survey`
- `Foundational`

Avoid adding generic agent frameworks or architecture papers to the security sections unless they provide a concrete threat model, attack, defense, or evaluation method. Where the same paper is relevant to more than one topic, cross-list it and keep its bibliographic metadata consistent.

## License

This repository is licensed under the MIT License.
See the [LICENSE](LICENSE) file for details.

Third-party papers, tools, datasets, and other resources
remain subject to their respective licenses and copyrights.

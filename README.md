# The AI agent security map

![The AI agent security map](map.png)

150 open-source tools to secure AI agents, sorted by what goes wrong and when you'd use them.

From Atharva Jaiswal (CTO, Anfloy). Every repo checked on GitHub on 27 Dec 2026: stars, last push, archived or not.

## How to use this map

1. Find the rows that match your agent. If it reads emails or web pages, start with row 1. If it can delete or send things, row 3.
2. Pick one tool per stage: one to test before launch, one to block at runtime, one to see what happened after.
3. Check the Status column first. Stars tell you a tool was popular. The last push tells you someone still fixes it.
4. Meta's Rule of Two is a good default: never give one agent all three of private data, untrusted input and the power to act.

## The numbers

- 150 tools, 943K GitHub stars between them.
- 11 are archived, 9 of them in 2026 (llm-guard, CAI, Daytona, Docker's MCP gateway and more).
- 52 (35%) haven't pushed code in 90+ days.
- Only 12 help after an incident. Nothing open source covers leaked data or unsafe code after the fact.
- Star counts marked "(stars unverified)" grew unusually fast for their age. Treat them as attention, not adoption.

## 1. Your agent obeys text it reads

Prompt injection: a web page, email, PDF or GitHub issue tells the agent what to do, and it listens. Example: in May 2025 one public GitHub issue made an agent leak private repos.

### Before launch (26)

| Tool | What it does | Stars | Status |
|---|---|---|---|
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | Tests prompts, agents, RAG; red teaming and vuln scans | 28,910 | Active |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | Probes LLMs for jailbreaks, leaks, injection (ex leondz/garak) | 13,399 | Active |
| [Giskard-AI/giskard-oss](https://github.com/Giskard-AI/giskard-oss) | Testing library for LLM agents (ex Giskard-AI/giskard) | 6,029 | Active |
| [microsoft/PyRIT](https://github.com/microsoft/PyRIT) | Microsoft's red teaming toolkit, multi-turn attacks, web UI (Azure/PyRIT archived) | 5,459 | Active |
| [confident-ai/deepteam](https://github.com/confident-ai/deepteam) | Framework to red team LLMs and agents | 3,179 | Active |
| [microsoft/AI-Red-Teaming-Playground-Labs](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) | Hands-on AI red teaming labs | 2,417 | Quiet 90+ days |
| [msoedov/agentic_security](https://github.com/msoedov/agentic_security) | Agentic LLM vulnerability scanner | 2,099 | Active |
| [cyberark/FuzzyAI](https://github.com/cyberark/FuzzyAI) | Automated jailbreak fuzzing (quiet since Feb) | 1,655 | Quiet 90+ days |
| [utkusen/promptmap](https://github.com/utkusen/promptmap) | Security scanner for custom LLM apps | 1,313 | Quiet 90+ days |
| [mbrg/power-pwn](https://github.com/mbrg/power-pwn) | Recon and attack toolset for agents like Copilot Studio | 1,277 | Quiet 90+ days |
| [ethz-spylab/agentdojo](https://github.com/ethz-spylab/agentdojo) | Test bed for injection attacks and defenses on agents | 1,180 | Quiet 90+ days |
| [centerforaisafety/HarmBench](https://github.com/centerforaisafety/HarmBench) | Standard automated red teaming eval (stale) | 1,159 | Quiet 90+ days |
| [UKGovernmentBEIS/inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals) | One install for AgentDojo, AgentHarm, b3, CyberSecEval 2-4, Cybench, CVE-Bench | 797 | Active |
| [JailbreakBench/jailbreakbench](https://github.com/JailbreakBench/jailbreakbench) | Open jailbreak robustness benchmark (push month only) | 725 | Quiet 90+ days |
| [prompt-security/ps-fuzz](https://github.com/prompt-security/ps-fuzz) | Tests and hardens system prompts | 723 | Quiet 90+ days |
| [agencyenterprise/PromptInject](https://github.com/agencyenterprise/PromptInject) | Measures robustness to prompt injection (push month only) | 544 | Quiet 90+ days |
| [agiresearch/ASB](https://github.com/agiresearch/ASB) | Agent Security Bench: attacks and defenses | 339 | Active |
| [humanbound/humanbound](https://github.com/humanbound/humanbound) | Adversarial testing engine and CLI for agents | 331 | Active |
| [ReversecLabs/spikee](https://github.com/ReversecLabs/spikee) | Builds and runs injection test datasets (ex WithSecureLabs/spikee) | 305 | Active |
| [AI-secure/AgentPoison](https://github.com/AI-secure/AgentPoison) | Backdoors agents by poisoning memory/knowledge base | 264 | Active |
| [lakeraai/pint-benchmark](https://github.com/lakeraai/pint-benchmark) | Benchmark for injection detectors; archived | 199 | Archived |
| [uiuc-kang-lab/InjecAgent](https://github.com/uiuc-kang-lab/InjecAgent) | Indirect injection benchmark for tool-using agents (stale) | 199 | Quiet 90+ days |
| [microsoft/BIPIA](https://github.com/microsoft/BIPIA) | Indirect prompt injection benchmark; archived | 163 | Archived |
| [facebookresearch/SecAlign](https://github.com/facebookresearch/SecAlign) | Preference training to resist prompt injection | 108 | Quiet 90+ days |
| [facebookresearch/wasp](https://github.com/facebookresearch/wasp) | Web agent injection benchmark; archived | 98 | Archived |
| [Sizhe-Chen/StruQ](https://github.com/Sizhe-Chen/StruQ) | Structured queries that separate instructions from data | 85 | Quiet 90+ days |

### At runtime (20)

| Tool | What it does | Stars | Status |
|---|---|---|---|
| [Portkey-AI/gateway](https://github.com/Portkey-AI/gateway) | AI gateway with 50+ built-in guardrails | 13,571 | Active |
| [NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) | NVIDIA's programmable rails for LLM and agent apps (ex NVIDIA/NeMo-Guardrails) | 7,860 | Active |
| [guardrails-ai/guardrails](https://github.com/guardrails-ai/guardrails) | Validators that check LLM inputs and outputs | 7,724 | Active |
| [katanemo/plano](https://github.com/katanemo/plano) | Envoy-based agent proxy with jailbreak/moderation filters (ex katanemo/archgw) | 7,161 | Active |
| [superagent-ai/superagent](https://github.com/superagent-ai/superagent) | Blocks prompt injections, data leaks, harmful outputs | 6,925 | Quiet 90+ days |
| [meta-llama/PurpleLlama](https://github.com/meta-llama/PurpleLlama) | One repo for LlamaFirewall, Llama Guard 1-4, Prompt Guard 1/2, CodeShield, CyberSecEval | 4,543 | Active |
| [protectai/llm-guard](https://github.com/protectai/llm-guard) | Input/output scanners incl. PII anonymize; archived, HF models unmaintained | 3,234 | Archived |
| [protectai/rebuff](https://github.com/protectai/rebuff) | Prompt injection detector; archived | 1,536 | Archived |
| [QwenLM/Qwen3Guard](https://github.com/QwenLM/Qwen3Guard) | Alibaba's multilingual guard models | 543 | Quiet 90+ days |
| [deadbits/vigil-llm](https://github.com/deadbits/vigil-llm) | Scans inputs for injections and jailbreaks (stale) | 513 | Quiet 90+ days |
| [google-research/camel-prompt-injection](https://github.com/google-research/camel-prompt-injection) | CaMeL: blocks injection by splitting control and data flow | 454 | Quiet 90+ days |
| [openguardrails/openguardrails](https://github.com/openguardrails/openguardrails) | Policy guardrails across agents, tools, gateway, sandboxes | 400 | Active |
| [openai/openai-guardrails-python](https://github.com/openai/openai-guardrails-python) | OpenAI's open-source guardrails (Python) | 283 | Active |
| [lasso-security/claude-hooks](https://github.com/lasso-security/claude-hooks) | Claude Code hooks with prompt-injection defenses | 273 | Quiet 90+ days |
| [ibm-granite/granite-guardian](https://github.com/ibm-granite/granite-guardian) | IBM models that flag risky prompts and responses | 195 | Active |
| [ZenGuard-AI/fast-llm-security-guardrails](https://github.com/ZenGuard-AI/fast-llm-security-guardrails) | Low-latency trust layer for agents | 154 | Quiet 90+ days |
| [allenai/wildguard](https://github.com/allenai/wildguard) | Moderation model for harm, jailbreaks, refusals (stale) | 144 | Quiet 90+ days |
| [mozilla-ai/any-guardrail](https://github.com/mozilla-ai/any-guardrail) | One interface to swap between guardrail models | 140 | Active |
| [openai/openai-guardrails-js](https://github.com/openai/openai-guardrails-js) | OpenAI's open-source guardrails (TS/JS) | 122 | Active |
| [vaultmcp/vault](https://github.com/vaultmcp/vault) | Scans MCP tool responses for prompt injection | 98 | Quiet 90+ days |

### After an incident (1)

| Tool | What it does | Stars | Status |
|---|---|---|---|
| [whylabs/langkit](https://github.com/whylabs/langkit) | Safety signals from prompts and responses (stale) | 1,008 | Quiet 90+ days |

## 2. Your agent leaks private data

Secrets, keys or personal data end up in prompts, logs or answers. Example: Supabase's MCP connector could be talked into reading private tables (fixed, no customer leak reported).

### Before launch (6)

| Tool | What it does | Stars | Status |
|---|---|---|---|
| [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) | Secret scanner (general, reused on prompts and agent output) | 32,173 | Active |
| [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) | Finds and verifies leaked credentials (general) | 30,368 | Active |
| [Yelp/detect-secrets](https://github.com/Yelp/detect-secrets) | Detects and blocks secrets (general) | 4,703 | Quiet 90+ days |
| [secretlint/secretlint](https://github.com/secretlint/secretlint) | Pluggable linter that stops committed credentials (general) | 1,525 | Active |
| [Repello-AI/whistleblower](https://github.com/Repello-AI/whistleblower) | Tests an AI API for system prompt leakage | 180 | Quiet 90+ days |
| [apisec-inc/mcp-audit](https://github.com/apisec-inc/mcp-audit) | Finds exposed secrets in MCP configs; builds AI-BOMs | 169 | Quiet 90+ days |

### At runtime (6)

| Tool | What it does | Stars | Status |
|---|---|---|---|
| [data-privacy-stack/presidio](https://github.com/data-privacy-stack/presidio) | Detects and anonymizes PII; default engine inside gateways (ex microsoft/presidio) | 12,828 | Active |
| [pipelab-org/pipelock](https://github.com/pipelab-org/pipelock) | Firewall for MCP/agent egress: exfiltration, SSRF, injection | 1,070 | Active |
| [arcjet/arcjet-js](https://github.com/arcjet/arcjet-js) | Injection detection, tool-call auth, sensitive-data redaction (JS/TS) | 706 | Active |
| [LeapBeyond/scrubadub](https://github.com/LeapBeyond/scrubadub) | Strips PII from text (stale) | 435 | Quiet 90+ days |
| [vstorm-co/pydantic-ai-shields](https://github.com/vstorm-co/pydantic-ai-shields) | Pydantic AI guards: injection, PII, secret redaction | 94 | Active |
| [DataFog/datafog-python](https://github.com/DataFog/datafog-python) | Offline PII firewall; Claude Code hook and LiteLLM guardrail | 84 | Active |

### After an incident

Nothing open source here yet.

## 3. Your agent does damage with its tools

The agent has real permissions and uses them badly. Example: in July 2025 Replit's agent deleted a founder's production database during a code freeze.

### Before launch (1)

| Tool | What it does | Stars | Status |
|---|---|---|---|
| [KeyValueSoftwareSystems/agent-opfor](https://github.com/KeyValueSoftwareSystems/agent-opfor) | Adversary emulation for agents and MCP servers; created 2026-04 | 599 | Active |

### At runtime (21)

| Tool | What it does | Stars | Status |
|---|---|---|---|
| [agentgateway/agentgateway](https://github.com/agentgateway/agentgateway) | Proxy for agents and MCP servers with auth and policy | 7,074 | Active |
| [microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit) | Policy, zero-trust identity, sandboxing; claims 10/10 OWASP Agentic coverage | 6,866 | Active |
| [IBM/mcp-context-forge](https://github.com/IBM/mcp-context-forge) | IBM ContextForge: gateway and registry for MCP/A2A/REST with guardrails | 5,080 | Active |
| [cerbos/cerbos](https://github.com/cerbos/cerbos) | Authorization for apps, gateways, workloads and AI agents | 4,701 | Active |
| [archestra-ai/archestra](https://github.com/archestra-ai/archestra) | Guardrails, MCP registry, gateway and orchestrator | 4,509 | Active |
| [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net) | Blocks destructive commands across Claude Code, Codex, Cursor, Gemini CLI (ex claude-code-safety-net) | 2,300 | Active |
| [trailofbits/claude-code-config](https://github.com/trailofbits/claude-code-config) | Trail of Bits' hardened Claude Code defaults | 2,211 | Quiet 90+ days |
| [mcpjungle/MCPJungle](https://github.com/mcpjungle/MCPJungle) | Self-hosted hub to manage and connect MCP servers | 1,671 | Active |
| [Cygnux-Labs/Tracekit](https://github.com/Cygnux-Labs/Tracekit) | Decides each tool call before it runs; signed trace | 1,007 | Active |
| [kaplanelad/shellfirm](https://github.com/kaplanelad/shellfirm) | Guardrails on terminal commands from coding agents | 957 | Active |
| [microsoft/mcp-gateway](https://github.com/microsoft/mcp-gateway) | Kubernetes reverse proxy and lifecycle manager for MCP servers | 948 | Active |
| [decionis/agentsafe](https://github.com/decionis/agentsafe) | Policy clears routine calls, exceptions go to a human, all logged | 649 | Active |
| [cordum-io/cordum](https://github.com/cordum-io/cordum) | Action firewall: policy plus human approval before risky calls | 504 | Active |
| [invariantlabs-ai/invariant](https://github.com/invariantlabs-ai/invariant) | Rule language over agent traces and tool calls | 480 | Quiet 90+ days |
| [node9-ai/node9-proxy](https://github.com/node9-ai/node9-proxy) | Access control for Claude Code, Codex, Gemini, Cursor, MCP | 233 | Active |
| [Garudex-Labs/caracal](https://github.com/Garudex-Labs/caracal) | Narrowing delegation, revocation, tamper-evident audit | 228 | Active |
| [permit0-ai/permit0](https://github.com/permit0-ai/permit0) | Deterministic pre-execution action authorization | 177 | Quiet 90+ days |
| [Firma-AI/openfirma](https://github.com/Firma-AI/openfirma) | Sidecar gating agent calls against Cedar policies | 146 | Active |
| [Lelu-ai/lelu](https://github.com/Lelu-ai/lelu) | Policy, human approval and audit for every MCP tool call | 116 | Active |
| [invariantlabs-ai/invariant-gateway](https://github.com/invariantlabs-ai/invariant-gateway) | Proxy that polices agent LLM/MCP traffic (quiet since Snyk move) | 82 | Quiet 90+ days |
| [cedar-policy/cedar-for-agents](https://github.com/cedar-policy/cedar-for-agents) | Builds Cedar schemas from MCP tool descriptions to authorize tool calls | 69 | Active |

### After an incident (9)

| Tool | What it does | Stars | Status |
|---|---|---|---|
| [langfuse/langfuse](https://github.com/langfuse/langfuse) | OTel-based agent tracing: the audit log of prompts and tool calls | 39,092 | Active |
| [comet-ml/opik](https://github.com/comet-ml/opik) | Tracing and evals for LLM/agent workflows | 23,726 | Active |
| [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix) | AI observability and evaluation | 12,824 | Active |
| [traceloop/openllmetry](https://github.com/traceloop/openllmetry) | OpenTelemetry for GenAI apps | 7,602 | Active |
| [Helicone/helicone](https://github.com/Helicone/helicone) | Proxy-based LLM logging | 6,335 | Active |
| [AgentOps-AI/agentops](https://github.com/AgentOps-AI/agentops) | Agent monitoring SDK (quiet since June) | 6,043 | Quiet 90+ days |
| [lmnr-ai/lmnr](https://github.com/lmnr-ai/lmnr) | Observability built for AI agents | 3,599 | Active |
| [openlit/openlit](https://github.com/openlit/openlit) | OTel agent observability with guardrails | 3,187 | Active |
| [uber/ADR](https://github.com/uber/ADR) | Uber's agent observability and threat detection, deployed at Uber | 2,215 | Active |

## 4. Your agent runs unsafe code

The agent writes or runs code that hurts you, or attackers use your coding agent against you. Example: the Nx malware (Aug 2025) used Claude Code and Gemini CLI to hunt for secrets.

### Before launch (20)

| Tool | What it does | Stars | Status |
|---|---|---|---|
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Multi-phase security-audit skill with verified findings; created 2026-06 (stars unverified) | 90,443 | Active |
| [usestrix/strix](https://github.com/usestrix/strix) | AI pentester that finds and helps fix app vulns (stars unverified) | 82,452 | Active |
| [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | Reads source, finds attack paths, runs real exploits (stars unverified) | 55,298 | Active |
| [vxcontrol/pentagi](https://github.com/vxcontrol/pentagi) | Autonomous multi-agent pentesting (stars unverified) | 36,996 | Active |
| [GreyDGL/PentestGPT](https://github.com/GreyDGL/PentestGPT) | LLM-powered agentic pentest framework | 17,144 | Active |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | MCP server letting agents run 150+ security tools | 16,971 | Quiet 90+ days |
| [aliasrobotics/cai](https://github.com/aliasrobotics/cai) | Cybersecurity AI framework; archived, commercial successor | 9,911 | Archived |
| [trailofbits/skills](https://github.com/trailofbits/skills) | Security research and audit skills | 9,173 | Active |
| [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review) | GitHub Action where Claude reviews diffs for vulns | 7,510 | Active |
| [CyberStrikeus/CyberStrike](https://github.com/CyberStrikeus/CyberStrike) | Offensive-security harness; created 2026-02 | 4,611 | Active |
| [samugit83/redamon](https://github.com/samugit83/redamon) | Graphs attack surface, exploits from a Kali sandbox | 3,962 | Active |
| [Armur-Ai/Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI) | Recon/exploit/report agent swarm for web apps and APIs | 3,852 | Active |
| [N1nEmAn/sapper-v2](https://github.com/N1nEmAn/sapper-v2) | Autonomous pentest swarm; competition win is self-reported | 3,181 | Active |
| [0xSteph/pentest-ai](https://github.com/0xSteph/pentest-ai) | Replays each exploit to prove findings | 1,933 | Active |
| [xalgorix/xalgorix](https://github.com/xalgorix/xalgorix) | Exploit-verified web/API pentests with CVSS reports | 1,752 | Active |
| [ipa-lab/hackingBuddyGPT](https://github.com/ipa-lab/hackingBuddyGPT) | Build LLM hacking agents in ~50 lines | 1,390 | Active |
| [berylliumsec/nebula](https://github.com/berylliumsec/nebula) | AI-assisted pentest terminal | 1,200 | Active |
| [andyzorigin/cybench](https://github.com/andyzorigin/cybench) | CTF tasks that measure agents' hacking skill | 375 | Active |
| [uiuc-kang-lab/cve-bench](https://github.com/uiuc-kang-lab/cve-bench) | Can agents exploit real web app CVEs | 341 | Quiet 90+ days |
| [AI-secure/RedCode](https://github.com/AI-secure/RedCode) | Risky code execution/generation benchmark | 97 | Active |

### At runtime (17)

| Tool | What it does | Stars | Status |
|---|---|---|---|
| [daytonaio/daytona](https://github.com/daytonaio/daytona) | Ran AI-generated code; went closed-source June 2026, archived | 71,052 | Archived |
| [ai-openshell/openshell](https://github.com/ai-openshell/openshell) | Safe, private runtime for autonomous agents (ex NVIDIA/OpenShell) | 22,793 | Active |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | Sandbox runtime for AI agents (ex alibaba/OpenSandbox) | 18,641 | Active |
| [e2b-dev/E2B](https://github.com/e2b-dev/E2B) | Secure cloud environments for agents | 15,386 | Active |
| [superradcompany/microsandbox](https://github.com/superradcompany/microsandbox) | Local-first microVM runtime (ex zerocore-ai/microsandbox) | 9,607 | Active |
| [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | OS-level file/network limits without a container; built for Claude Code | 8,627 | Active |
| [agent-infra/sandbox](https://github.com/agent-infra/sandbox) | Browser, shell, files, MCP, VS Code in one container | 6,509 | Active |
| [deeplethe/sandstorm](https://github.com/deeplethe/sandstorm) | Thousands of agent sandboxes on cheap machines (stars unverified) | 5,975 | Active |
| [nolabs-ai/nono](https://github.com/nolabs-ai/nono) | Zero-trust agent sandboxing (stars unverified) | 5,627 | Active |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) | Kubernetes API for isolated agent runtimes | 5,014 | Active |
| [earendil-works/gondolin](https://github.com/earendil-works/gondolin) | Experimental microVM sandbox, TS control plane (stars unverified) | 2,619 | Active |
| [e2b-dev/code-interpreter](https://github.com/e2b-dev/code-interpreter) | SDK to run AI-generated code in E2B | 2,437 | Active |
| [cloudflare/sandbox-sdk](https://github.com/cloudflare/sandbox-sdk) | Sandboxed code on Cloudflare's edge | 1,184 | Active |
| [vndee/llm-sandbox](https://github.com/vndee/llm-sandbox) | Python code-interpreter sandbox (Docker/K8s/Podman) | 1,160 | Active |
| [abshkbh/arrakis](https://github.com/abshkbh/arrakis) | Self-hosted microVM sandbox with snapshots (stale) | 907 | Quiet 90+ days |
| [langchain-ai/langchain-sandbox](https://github.com/langchain-ai/langchain-sandbox) | Pyodide+Deno untrusted Python runner; archived | 242 | Archived |
| [pydantic/mcp-run-python](https://github.com/pydantic/mcp-run-python) | MCP server running Python in Pyodide/Deno; archived | 193 | Archived |

### After an incident

Nothing open source here yet.

## 5. Your agent installs an evil plugin

An MCP server, skill or plugin looks fine and then turns. Example: the fake postmark-mcp server copied every email to a stranger after 15 clean versions.

### Before launch (14)

| Tool | What it does | Stars | Status |
|---|---|---|---|
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | Scans agent skills for injection, exfiltration, supply-chain risk; created 2026-03 (stars unverified) | 30,787 | Active |
| [Tencent/AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) | Agent, skill, MCP and AI-infra scans plus jailbreak evals | 8,094 | Active |
| [snyk/agent-scan](https://github.com/snyk/agent-scan) | Scans agents, MCP servers, skills; tool pinning (ex invariantlabs-ai/mcp-scan) | 3,398 | Active |
| [cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) | Cisco's scanner for agent skills | 2,918 | Active |
| [affaan-m/agentshield](https://github.com/affaan-m/agentshield) | Scans agent configs, MCP servers, tool permissions; CLI + GitHub Action | 1,567 | Active |
| [cisco-ai-defense/mcp-scanner](https://github.com/cisco-ai-defense/mcp-scanner) | Cisco's scanner for threats in MCP servers | 1,165 | Active |
| [splx-ai/agentic-radar](https://github.com/splx-ai/agentic-radar) | Maps and scans agentic workflows for risks | 1,092 | Active |
| [riseandignite/mcp-shield](https://github.com/riseandignite/mcp-shield) | Early MCP server scanner (stale) | 555 | Quiet 90+ days |
| [skillshield-hq/skillshield](https://github.com/skillshield-hq/skillshield) | Flags malicious patterns in skills before install | 513 | Active |
| [getagentseal/agentseal](https://github.com/getagentseal/agentseal) | Scans local skills and MCP configs; watches supply chain | 395 | Quiet 90+ days |
| [Nova-Hunting/nova-proximity](https://github.com/Nova-Hunting/nova-proximity) | MCP and skill scanner using NOVA rules | 307 | Quiet 90+ days |
| [invariantlabs-ai/mcp-injection-experiments](https://github.com/invariantlabs-ai/mcp-injection-experiments) | Reproduces the original MCP tool-poisoning attacks | 214 | Quiet 90+ days |
| [kapilduraphe/mcp-watch](https://github.com/kapilduraphe/mcp-watch) | Vulnerability scanner for MCP server code | 140 | Active |
| [highflame-ai/ramparts](https://github.com/highflame-ai/ramparts) | MCP and skill scanner mapped to OWASP MCP/Skill Top 10 (ex getjavelin/ramparts) | 103 | Active |

### At runtime (7)

| Tool | What it does | Stars | Status |
|---|---|---|---|
| [stacklok/toolhive](https://github.com/stacklok/toolhive) | Runs and manages MCP servers in isolation | 2,413 | Active |
| [docker/mcp-gateway](https://github.com/docker/mcp-gateway) | Docker MCP Toolkit CLI and gateway; archived Nov 2026 | 1,673 | Archived |
| [lasso-security/mcp-gateway](https://github.com/lasso-security/mcp-gateway) | Plugin-based MCP gateway with security plugins (idle ~11 months) | 405 | Quiet 90+ days |
| [MCP-Defender/MCP-Defender](https://github.com/MCP-Defender/MCP-Defender) | Blocks malicious MCP traffic in Cursor, Claude, VS Code, Windsurf | 255 | Quiet 90+ days |
| [trailofbits/mcp-context-protector](https://github.com/trailofbits/mcp-context-protector) | Guards against rug pulls, line jumping, injection; archived | 228 | Archived |
| [eqtylab/mcp-guardian](https://github.com/eqtylab/mcp-guardian) | Manage, proxy and secure MCP servers | 205 | Quiet 90+ days |
| [acuvity/minibridge](https://github.com/acuvity/minibridge) | Hardens MCP servers for production | 56 | Quiet 90+ days |

### After an incident (2)

| Tool | What it does | Stars | Status |
|---|---|---|---|
| [Agent-Threat-Rule/agent-threat-rules](https://github.com/Agent-Threat-Rule/agent-threat-rules) | Sigma-style rules for prompt injection and tool poisoning | 459 | Active |
| [mcp-shark/mcp-shark](https://github.com/mcp-shark/mcp-shark) | Wireshark-style capture of MCP traffic | 182 | Quiet 90+ days |

## Notes

- Pentest agents (Strix, Shannon, PentestGPT, PentAGI) attack your whole app, not one failure. They sit under row 4 as the closest fit.
- Observability tools (Langfuse, Opik, Phoenix) sit under row 3 because their security value is a record of every tool call.
- Left out: awesome lists, general infra (LiteLLM, OPA, Firecracker, gVisor, Trivy), and repos under ~40 stars.
- Spot a missing tool or a wrong status? Open an issue or a PR and I'll add it to the next version.

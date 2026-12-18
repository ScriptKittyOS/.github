<h1 align="center">Script Kitty OS</h1>

<p align="center">
  <b>Systems, security, and invention for the agentic era. Built on the BEAM.</b>
</p>

<p align="center">
  <a href="https://scriptkittyos.com"><img src="https://img.shields.io/badge/Web-scriptkittyos.com-6D4AFF?style=for-the-badge&logoColor=white" alt="Website" /></a>
  <a href="https://x.com/ScriptKittyOS"><img src="https://img.shields.io/badge/X-@ScriptKittyOS-111111?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="mailto:ayla@scriptkittyos.com"><img src="https://img.shields.io/badge/Contact-ayla@scriptkittyos.com-181717?style=for-the-badge&logo=maildotru&logoColor=white" alt="Contact" /></a>
</p>

---

> **The model proposes, the system authorizes.**

Identity proves who is acting. Attestation proves what ran. Gateways allow or deny a call. None of them prove the effect was the authorized one.

That gap is what we build in. An approval gets bound to a specific action, target state, expected consequence, authority state version and validity window. When the agent acts, the resulting effect is checked against what was approved, and a receipt is issued against that approval. Any run can be replayed and diffed.

We build it in Elixir on the BEAM. Almost everything running agents today was designed for request and response, and agents are not that. They are long-lived, concurrent, supervised, and fully capable of doing real damage. OTP was built for that shape of problem decades before anyone needed it here.

---

## What lives here

**Requisition**: an authority of record for what AI agents and other automated actors are allowed to do. An approval is bound to one exact action, checked again when the action runs, and kept as a signed record that anyone can verify offline.

- **[Requisition-Offline-Verifier](https://github.com/ScriptKittyOS/Requisition-Offline-Verifier)**: offline verifiers for Requisition's signed records (Ed25519, ML-DSA-87, ECDSA P-384). Python with nothing to install, and an Elixir package on Hex. Apache-2.0.
- **[requisition-aws](https://github.com/ScriptKittyOS/requisition-aws)**: AWS demo adapters for Requisition's evaluation environment: a Strands Agents hook, an AgentCore Gateway interceptor and an MCP target. Apache-2.0.
- **[requisition-ts](https://github.com/ScriptKittyOS/requisition-ts)**: TypeScript SDK and MCP proxy for Requisition's evaluation API. Apache-2.0.
- **[Requisition-Benchmark](https://github.com/ScriptKittyOS/Requisition-Benchmark)**: public measurements of Requisition.

**[beam_mcp](https://github.com/ScriptKittyOS/beam_mcp)** and **[beam_mcp_signer](https://github.com/ScriptKittyOS/beam_mcp_signer)**: an MCP server core for the BEAM, with signers and a verifier for its canonical bytes.

**[Trinity](https://github.com/ScriptKittyOS/Trinity)**: a personal AI agent for your own machine.

**[HolyTrinity-Benchmark](https://github.com/ScriptKittyOS/HolyTrinity-Benchmark)** — adversarial security benchmark for agent authorization

Everyone benchmarks whether you can make an agent misbehave. That question is settled. You can. 1.8 million prompt injections against 22 frontier agents settled it, and our founder co-authored that paper.

This one measures something else: whether the effect that landed was the one that was authorized. Unauthorized effect under adversarial load, not attack success rate.

> **Status:** `holytrinity.v1` is frozen in public while the system under test goes through a hardening pass. A new run and revised paper versions will follow. Treat the current numbers as a snapshot of a superseded build, not a current result.

More to come as it stabilizes.

---

## Research

| Paper | Venue | Link |
|---|---|---|
| Security Challenges in AI Agent Deployment: Insights from a Large Scale Public Competition | NeurIPS 2025 Datasets & Benchmarks | [OpenReview](https://openreview.net/forum?id=UaXNN4eqH1) · [arXiv](https://arxiv.org/abs/2507.20526) |
| The Model Proposes, the System Authorizes: An Authority Control Plane for AI Agents on the BEAM | Zenodo, 2026 | [10.5281/zenodo.21754762](https://doi.org/10.5281/zenodo.21754762) |
| Authority-Bound Agentic Execution: Measuring Unauthorized Effect Under Adversarial Load | Zenodo, 2026 | [10.5281/zenodo.21755869](https://doi.org/10.5281/zenodo.21755869) |
| Schrödinger's Cyber Security Framework: Vulnerability as an Observer-Dependent Quantity | Zenodo, 2026 | [10.5281/zenodo.22116617](https://doi.org/10.5281/zenodo.22116617) |

The Agent Red Teaming benchmark from the first paper was run as an evaluation in frontier model system cards from OpenAI and Anthropic, and retired in 2026 after models saturated it.

---

## Working with us

AI security, engineering and architecture, strategy, and invention work. If you have a problem nobody has solved yet, that is the work we want.


**ayla@scriptkittyos.com**

## Release keys

Releases from 0.4.0 on are signed with these keys (updated 2026-12-06). The same values are published at <https://scriptkittyos.com/.well-known/release-keys.txt>; when the places disagree, trust none.

- ML-DSA-87 (signs RELEASE-SHA256SUMS, RELEASE-SHA384SUMS and the tag statement; checked first), SHA-256 of the raw public key:
  `e3a5a8901d97f2b6e7f4d8c9d3e56ea2ce254c6bd6415a556b9bfdabd77f98f2`
- OpenPGP ECDSA P-384 (sign the release tags; the classical second line), primary key fingerprints:
  `C771A5665D5CF034B41C088F30B6E419A791420A`
  `EB19574E7D29DA1CFF689BF0E134CB4A761F7132`
- Retired (they signed the transition to the keys above, and release 0.3.0): ML-DSA-87
  `f9f126a107bf1be822f4c5be069ddbd5778b421e25ba4c7619293348c153ec3e`; OpenPGP Ed25519
  `D7680C0A98097814BEA0D39041CF37DDAE6B3873`

Compare them with RELEASE-SIGNERS and RELEASE-KEYS.json at the release tag.

---

<p align="center">
  <sub>Script Kitty OS is a company of <a href="https://sudoapt.holdings">Sudo Apt Holdings</a>.</sub>
</p>

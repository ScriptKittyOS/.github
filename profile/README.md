<h1 align="center">Script Kitty OS</h1>

<p align="center">
  <b>Systems, security, and invention for the agentic era. Built on the BEAM.</b>
</p>

<p align="center">
  <a href="https://scriptkittyos.com"><img src="https://img.shields.io/badge/Web-scriptkittyos.com-6D4AFF?style=for-the-badge&logoColor=white" alt="Website" /></a>
  <a href="https://x.com/ScriptKittyOS"><img src="https://img.shields.io/badge/X-@ScriptKittyOS-111111?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="mailto:ayla@scriptkittyos.com"><img src="https://img.shields.io/badge/Contact-dev@scriptkittyos.com-181717?style=for-the-badge&logo=maildotru&logoColor=white" alt="Contact" /></a>
</p>

---

> **The model proposes, the system authorizes.**

Identity proves who is acting. Attestation proves what ran. Gateways allow or deny a call. None of them prove the effect was the authorized one.

That gap is what we build in. An approval gets bound to a specific action, target state, expected consequence, authority state version and validity window. When the agent acts, the resulting effect is checked against what was approved, and a receipt is issued against that approval. Any run can be replayed and diffed.

We build it in Elixir on the BEAM. Almost everything running agents today was designed for request and response, and agents are not that. They are long-lived, concurrent, supervised, and fully capable of doing real damage. OTP was built for that shape of problem decades before anyone needed it here.

---

## What lives here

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

Releases from 0.3.0 on are signed with these keys (published 2026-11-30):

- OpenPGP Ed25519 (signs the release tags), primary key fingerprint:
  `D768 0C0A 9809 7814 BEA0  D390 41CF 37DD AE6B 3873`
- ML-DSA-87 (signs RELEASE-SHA256SUMS), SHA-256 of the raw public key:
  `f9f126a107bf1be822f4c5be069ddbd5778b421e25ba4c7619293348c153ec3e`

Compare them with RELEASE-SIGNERS and RELEASE-KEYS.json at the release tag.

---

<p align="center">
  <sub>Script Kitty OS is a company of <a href="https://sudoapt.holdings">Sudo Apt Holdings</a>.</sub>
</p>

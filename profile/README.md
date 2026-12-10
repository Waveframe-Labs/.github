<p align="center">
  <img src="https://raw.githubusercontent.com/Waveframe-Labs/.github/main/assets/branding/canon_wf_logo_extended.png" width="700" alt="Waveframe Labs">
</p>

# Waveframe Labs

Deterministic execution governance for AI and automated systems — deciding whether a proposed action is *allowed* to execute before the wrapped operation runs.

> Evaluation is not authorization.

Most governance systems monitor behavior, generate warnings, or audit after execution. Waveframe focuses on something else:

> deterministic admissibility at the execution boundary

The testable claim is narrower: the authority a system enforces should provably match what a human actually approved — clause by clause, with unsupported meaning blocking issuance instead of being silently dropped. That is the property currently under test.

## What you can try

Waveframe Labs is an independent research and open-source engineering project. The easiest way to try the workflow is the [public Ledger evaluation package](https://github.com/Waveframe-Labs/waveframe-ledger-evaluation), an early local preview for repository file-edit policies.

- [**Governance Ledger 0.9.2**](https://pypi.org/project/governance-ledger/0.9.2/) records reviewed policy meaning and issues versioned authority for supported policies.
- [**Waveframe Guard 0.19.1**](https://pypi.org/project/waveframe-guard/0.19.1/) checks a proposed action against approved authority before calling the operation it wraps.
- **Ledger Workspace 0.2.0a2** is the local evaluation interface: inspect a policy, confirm its supported permissions, and export a package for consistency verification. This preview does not authenticate the recorded approver or approval time.

The hosted Cloud pilot is retired. The local evaluation does not require a hosted Waveframe service.

## How it fits together

A human reviews the source policy and confirms its supported meaning in Workspace. Ledger records that decision and uses the Contract Compiler to produce deterministic authority. At runtime, Guard checks a proposed action against that authority before allowing the wrapped operation to run. The Proposal Normalizer and CRI-CORE provide proposal and evaluation components in the wider architecture.

Guard protects the path it wraps. It does not govern other ways of performing the same action unless those paths are independently restricted.

## Start here

[Try the local Ledger evaluation package](https://github.com/Waveframe-Labs/waveframe-ledger-evaluation) or start with the [Guard SDK documentation](https://pypi.org/project/waveframe-guard/0.19.1/).

## Public components

- **Waveframe Ledger** — reviewed policy meaning and versioned authority
- **Waveframe Guard** — runtime execution enforcement SDK
- **CRI-CORE** — deterministic enforcement kernel
- **CRI-CORE Contract Compiler** — compiles governance policy into contracts
- **Proposal Normalizer** — canonical proposal assembly
- **Waveframe Stamp** — artifact and metadata validation
- **Waveframe publications** — the published papers and write-ups

Coordination lives in **Waveframe-Operations** — "the Stream": the inventory, decisions, and operations log for the project.

## Licensing

| Category | License |
| -------------------- | --------------- |
| Tooling & Code | Apache 2.0 |
| Documentation | CC BY-NC-SA 4.0 |
| Governance & Methods | CC BY 4.0 |

## Links

Website — [https://waveframelabs.org](https://waveframelabs.org)
Publications — Waveframe work on Zenodo, as Shawn C. Wright / Waveframe Labs
ORCID — [https://orcid.org/0009-0006-6043-9295](https://orcid.org/0009-0006-6043-9295)
Contact — [swright@waveframelabs.org](mailto:swright@waveframelabs.org)

---

<div align="center">
  <sub>© 2026 Waveframe Labs</sub>
</div>

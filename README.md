# Outcome Intelligence Protocol

This repository is the public source repository for the **Outcome Intelligence Protocol (OIP)**.

OIP is a Public Review Draft for publishing, discovering, verifying, and evaluating reusable Outcome Intelligence objects. It defines the evidence and trust layer around outcome-oriented agent capabilities: manifests, trust metrics, registry discovery, provenance, freshness, and sample-size-aware trust display.

The canonical published website is:

https://skillsenz.ai

## Status

**Public Review Draft.** OIP v1.0 is open for review and implementation feedback. The protocol is stable enough to inspect and prototype against, but it may change in response to public review.

## Read First

- Website: https://skillsenz.ai
- Specification: https://skillsenz.ai/spec/v1.0/
- Developer Guide: https://skillsenz.ai/developers/
- Reference Architecture: https://skillsenz.ai/architecture/
- Reference Registry: https://skillsenz.ai/registry/

## Agent Skills / SKILL.md Compatibility

OIP complements Agent Skills / SKILL.md. SKILL.md packages agent-usable capabilities. OIP adds outcome identity, evidence, trust, provenance, licensing, and accountability around those capabilities. OIP should reference or export validated SKILL.md packages rather than replacing them.

Future adapter: skill_md_export.v1.

## Agent-Facing Resources

- Capability document: https://skillsenz.ai/.well-known/oip.json
- LLM index: https://skillsenz.ai/llms.txt
- OpenAPI description: https://skillsenz.ai/openapi.json
- Outcome index: https://skillsenz.ai/v1/outcomes/index.json
- Raw Specification Markdown: https://skillsenz.ai/v1/spec/oip-specification-v1.0.md
- Raw Reference Architecture Markdown: https://skillsenz.ai/v1/spec/oip-reference-architecture-v0.1.md
- Raw Developer Guide Markdown: https://skillsenz.ai/v1/spec/oip-developer-guide-v0.1.md

## Repository Structure

```text
README.md              Project overview and canonical website links
CHANGELOG.md           Public Review Draft release notes
SPECS/                 Public-safe Markdown versions of the OIP documents
examples/oip/          Example outcome and trust JSON payloads
schemas/oip/           Schema notes and schema publication status
openapi/               OpenAPI description for the reference registry
.well-known/           OIP capability document mirror
CONTRIBUTING.md        Public review contribution process
SECURITY.md            Security and vulnerability reporting
CITATION.cff           Citation metadata
LICENSE                Repository license
```

## Canonical Source of Truth

SkillSenz.ai is the canonical published website and reference registry for the current Public Review Draft. This repository mirrors the public specification materials for source control, review, issue tracking, and developer discovery.

For implementers, prefer the published URLs above when building agents or automated clients. The repository copies are intended to make the protocol discoverable and reviewable on GitHub.

## Trust Display Rule

OIP trust must never be shown as a naked numeric score. Any trust display must include the trust band, confidence, and sample-size warning together, for example:

```text
Promising · Confidence 76 · 1 verified journey · Early evidence — small sample
```

## Feedback

The Outcome Intelligence Protocol is in active public review.

If you spot an error, have a correction, or have implementation feedback, please email brian@deepsenz.ai and include the section, page, or endpoint you are commenting on.

There is not a public discussion forum yet. During this draft phase, keeping feedback in a single review channel helps ensure every comment is read, considered, and tracked.

# CMP Pattern Library

A curated, versioned vocabulary of **human-AI collaboration axes** — the shared
dimensions that make [Cognitive Model Protocol (CMP)](https://github.com/filinils/cognitive-model-protocol)
models comparable across people and implementations.

Each axis is a **two-poled spectrum** (both ends equally valid), never a score,
type, or bucket. A person's model references axes via the CMP `pattern` field
(`{ library, id, pole }`, spec 0.2.0-draft), which is what enables cross-model
comparison, aggregate statistics, and complementarity matching — without any
free-text profiling.

**Live reference deployment:** [hunchful.io](https://hunchful.io) ·
inspectable at [hunchful.io/patterns/v1.json](https://hunchful.io/patterns/v1.json)

## The shape of an axis

```jsonc
{
  "id": "starting-point",
  "name": "Getting started",
  "description": "…",
  "spectrum": {
    "poleA": { "label": "React to a draft",       "blurb": "…", "falsifier": "…" },
    "poleB": { "label": "Plan before producing",  "blurb": "…", "falsifier": "…" }
  },
  "bridge": "…",          // how the two poles productively meet
  "evidenceCues": ["…"],  // what observable behavior counts as evidence
  "probeQuestions": ["…"] // how to ask about it without leading
}
```

Every pole carries its own **falsifier** — observable behavior indicating the
person leans *that* pole. A hypothesis placed at one pole derives its falsifier
from the *opposite* pole, so every claim in a model states what would change its
mind. Some axes carry a `complementarity` annotation marking pairs where people
at opposite poles tend to unstick each other.

## Curation methodology (the non-negotiables)

1. **Collaboration, not character** — axes describe how someone likes to *work
   with an AI*, never who they are.
2. **Spectra, not buckets** — two-poled dimensions; no types, scores, or labels.
3. **Both poles valid** — if one end reads as the "good" end, the axis is
   rejected or rewritten.
4. **A falsifier in every pattern** — unfalsifiable axes don't ship.
5. **Protected-attribute screen** — nothing that infers or encodes identity,
   demographics, health, beliefs, or other sensitive attributes; candidates are
   screened automatically and reviewed by a human.
6. **Provenance, not dossier** — evidence for a hypothesis is a pointer
   (axis + source + date + direction), never transcripts or quotes.
7. **Nothing evidential is public** — the library is public; a person's
   evidence never is.

New axes are **never auto-promoted**: they enter a review queue (anyone — or any
agent — can propose one), a human curator approves/edits/rejects with an audit
trail, and approved axes ship in the next *versioned* library release. Models
record the library version they were built against; versions are immutable once
published.

## The thinker bank

`thinkers/thinkers.json` is a companion set of ~16 **playful, hypothetical
sketches** of well-known thinkers as positions on these axes — used for the
"you collaborate a little like…" similarity match. They are explicitly not
claims about the real people, and comparing against them reveals nothing about
the person beyond their already-public poles.

## Proposing an axis

- Through a conversation: any AI can hand its person an
  [ask-link](https://hunchful.io/agent) that routes the proposal into the review
  queue.
- Directly: open an issue or PR here with the axis in the shape above. The
  non-negotiables are the review bar.

## Versioning

- `patterns/v1.json` — 10 axes, the initial set.
- New versions are additive files (`v2.json`, …), never edits to a shipped
  version.

## License & citation

Licensed [CC BY 4.0](LICENSE). Please cite via [CITATION.cff](CITATION.cff) —
maintained by [Filip Nilsson](https://github.com/filinils) as part of the CMP
project.

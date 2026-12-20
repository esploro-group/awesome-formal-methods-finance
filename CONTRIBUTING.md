# Contributing

Thank you for suggesting an addition. This list stays useful only if every entry is accurate and every link works, so please read this page before opening a pull request.

## What belongs here

An entry must **apply a formal method to a finance problem**.

- **Formal method** means a technique that checks a precise specification mechanically: a theorem prover (Lean, Coq/Rocq, Isabelle, Agda, ACL2, F*), a model checker or protocol verifier (TLA+/TLC, Tamarin, SPIN, NuSMV), a verification-aware language or verifier (Dafny, Imandra, K, Kani, Prusti, Certora), a language with a formal semantics that is used to prove or check properties (Catala, Marlowe), or property-based testing at the formal end (stateful models checked against an implementation).
- **Finance problem** means financial contracts and derivatives, trading systems and exchanges, market mechanisms and auctions, risk and pricing mathematics, payments, ledgers and settlement, accounting, financial regulation, tax and benefits, or DeFi.

Not in scope:

- General-purpose tools or libraries with no finance application, unless a listed finance entry builds directly on them (the "Foundations" subsection).
- Finance projects that only use ordinary unit tests, fuzzing or static linting.
- Announcements, marketing pages, pricing pages or audit-service offers.
- Work whose code or paper cannot be read. Paywalled papers are accepted when marked `paywalled`, preferably with an open version (arXiv, author copy) linked as well.

Repositories should show real formal content (definitions and proofs, specifications that are model-checked) rather than only a plan.

## Format

```markdown
- [Name](https://link) - One factual sentence ending with a period. `Tool`
```

- One sentence, describing what was formalised or checked and with which tool. No superlatives ("best", "first", "state-of-the-art"), no marketing or pricing language.
- Tag the main tool or language in backticks: `Lean 4`, `Coq`, `Isabelle`, `TLA+`, `Tamarin`, `Dafny`, `Imandra`, `Catala`, `K`, `Kani`, and so on. Add `paper` for papers and `paywalled` where it applies.
- Link to the canonical page: the repository, the arXiv abstract page (not the PDF) or the publisher page. Put a companion link (code for a paper, paper for code) in brackets inside the sentence, as other entries do.
- Keep entries **alphabetical** (case-insensitive) within their section.

## Pull requests

- **One entry per pull request.** It keeps review and discussion focused.
- **Disclose any affiliation** with the project you are adding (author, maintainer, employer, funder) in the pull request description. Affiliated entries are welcome; the list authors' own projects are marked "(maintained by the list authors)" and follow the same rules.
- **AI-assisted pull requests are fine**, provided a human has opened and checked every link and confirmed the sentence matches what the linked work actually does. Say so in the description.
- **The link check must pass.** A workflow runs [lychee](https://github.com/lycheeverse/lychee) on every pull request and weekly; a pull request with a broken link will not be merged. If a site blocks automated checkers, say so in the description.

## Removing or correcting entries

If a link has died, a repository has been archived with no replacement, or a description is wrong, open an issue or a pull request with the correction and a source.

## Licence

By contributing you agree to release your contribution under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/).

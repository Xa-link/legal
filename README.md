# Evarelle — legal documents

Published at **https://xa-link.github.io/legal/**

| Document | Live at | Source |
|---|---|---|
| Privacy Policy | `/privacy/` | `privacy/index.html` |
| Terms of Service | not published | drafted in the planning repo, waiting on legal review |

## Why plain HTML and `.nojekyll`

No build step. GitHub Pages serves these files exactly as they are, so there is
no Jekyll run that can fail, no theme that can change the rendering, and the
charset is declared in the file rather than inherited from a generator's
default. A privacy policy that renders as mojibake is a privacy policy nobody
reads.

## The source of truth

The wording comes from `docs/07-operations/Privacy-Policy-Draft.md` §2 in the
private planning repo, which is written against what the app actually does and
is verified against the code rather than against the plan. **Change the draft
first, then this** — two copies that disagree is worse than one that is late.

The terms are drafted in §3 of the same document and are not published: Google
Play requires a privacy policy and does not require terms, and every genuinely
lawyer-shaped item — notice period, refund position, liability cap, governing
law — lives in the terms.

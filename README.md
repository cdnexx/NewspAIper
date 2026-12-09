# NewspAIper
> Compare how different news outlets cover the same story, with every claim traced back to its source.

---

## Why this project
 
The same event can read very differently depending on where you read it. Outlets choose which facts to highlight, which voices to quote and how to frame what happened. Separating *what happened* from *how it is being interpreted* usually means reading several articles side by side.
 
NewspAIper automates that comparison. Rather than claiming to produce a "neutral" version of the news (neutrality is itself an editorial judgement) it focuses on **traceability**: every statement in a story summary is linked to the outlets that reported it and labelled as:
 
- **Corroborated** — reported consistently by multiple independent sources
- **Single-source** — reported by only one outlet
- **Disputed** — sources contradict each other

## Features (planning)
 
| Feature | Status |
|---|---|
| Ingest articles from multiple news sources via RSS / official APIs | Planned |
| Group articles that cover the same event | Planned |
| Extract individual claims from each article | Planned |
| Align claims across sources (corroborated / single-source / disputed) | Planned |
| Source-attributed story summary | Planned |
| Side-by-side comparison of how each outlet frames the story | Planned |
| User-selected news sources | Planned |
| Ask questions about a story (RAG) | Planned |
| Cross-language compatibility | Planned |

## How it works
 
1. **Ingest:** A scheduled job fetches new articles from configured sources.
2. **Normalise:** Text is cleaned and enriched with metadata (source, date, language).
3. **Cluster:** Articles are embedded and grouped into *events* (articles covering the same story).
4. **Extract claims:** An LLM breaks each article into individual claims, returned as structured output.
5. **Align:** Claims are matched across sources and labelled as corroborated, single-source or disputed.
6. **Synthesise:** An attributed summary and a framing comparison are generated for each event.
7. **Serve:** Results are exposed through a REST API and displayed in the web UI.

## Tech stack (TBD)

## Data sources & licensing
 
News content is copyrighted, and many outlets restrict how their feeds may be used. This project respects those terms:
 
- **Public demo:** Only uses sources whose terms allow it (e.g. official government releases and open news APIs), or sources that have given explicit permission.
- **Local mode:** Any RSS feed can be configured for personal use on your own machine.
- **Display policy:** The app shows headlines, short excerpts and generated analysis, always linking back to the original article. Full article text is never republished.

## Evaluation

_Evaluation criteria is still TBD_

## Engineering decisions
 
- **Traceability over "neutrality":** A neutral summary is impossible to define or measure; attributed claims are both more honest and testable.
- **RSS and official APIs over scraping:** More stable, cheaper to maintain and respectful of publishers' terms.
- **Batch processing over real-time:** news comparison doesn't need second-level freshness, and batching keeps LLM costs predictable.
- **Tiered models:** A cheaper model for high-volume claim extraction, a stronger model only for final synthesis.
- **pgvector over a dedicated vector database:** Fewer moving parts for the scale of this project.

## Getting started (placeholder)
### Prerequisites
### Setup

## Project status & roadmap
 
- [ ] **Phase 0 — Design:** problem statement, architecture, data source review
- [ ] **Phase 1 — MVP:** fixed sources, scheduled ingestion, event clustering, basic web view
- [ ] **Phase 2 — AI core:** claim extraction, cross-source alignment, attributed summaries
- [ ] **Phase 3 — Comparison:** side-by-side framing view per outlet
- [ ] **Phase 4 — Personalisation:** user accounts and source selection
- [ ] **Phase 5 — Extras:** question answering over a story (RAG), bilingual support (English/Spanish)

## About me
 
Built by **Franco** — Computer Engineer from Chile 🇨🇱, currently living in New Zealand 🇳🇿.
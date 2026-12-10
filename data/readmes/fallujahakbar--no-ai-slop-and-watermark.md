# no-ai-slop

Agent skill for editing English and Indonesian drafts into sharper, more natural human writing while preserving facts, protected spans, and document formatting—paired with deterministic Unicode/watermark cleanup, Indonesian & English burstiness auditing, and PDF metadata sanitization.

**Author / Maintainer:** Fallujah Akbar Hujjatul I. N

## Repository Structure

```text
no-ai-slop/
├── SKILL.md                  # Core agent skill instructions & workflow
├── eval.md                   # Self-check evaluation rubric
├── LICENSE                   # MIT License
├── README.md                 # Documentation & quick-start guide
└── scripts/
    ├── clean_text.py         # Deterministic invisible Unicode & space sanitizer
    ├── inspect_text.py       # Unicode & stylometry inspector / auditor
    ├── score_stylometry.py   # Zero-LLM stylometry scoring library
    ├── text_unicode.py       # Unicode watermark & homoglyph tables
    ├── common.py             # Shared stdlib utilities
    ├── audit_id.py           # Indonesian/English AI-phrase & burstiness auditor
    └── clean_pdf_meta.py     # PDF generator metadata sanitizer (requires pypdf)
```

## Features

1. **Protected-Span & Formatting Lock:** Preserves code blocks, formulas, citations, legal IDs, numbers, proper nouns, verbatim quotes, and Markdown/LaTeX/Word/HTML layout.
2. **LLM Fingerprint & Symmetry Breaker:** Eliminates bold-lead-in numbered lists, mirror subsections, semicolons in narrative prose, English/Indonesian AI-slop collocations, and uniform sentence lengths.
3. **Deterministic Text Hygiene (`scripts/`):** Strips zero-width characters (`U+200B`, `U+200C`, `U+200D`, `U+2060`), stray bidi/tag characters, and exotic spaces using pure Python stdlib.
4. **PDF Metadata Sanitizer:** Strips automated browser/generator metadata (`/Creator`, `/Producer`) from compiled PDFs.

## Quick Usage (CLI)

```bash
# 1. Strip invisible Unicode & exotic spaces
python3 -B scripts/clean_text.py input.txt -o cleaned.txt --stats --no-normalize-spaces

# 2. Audit invisible Unicode & stylometry
python3 -B scripts/inspect_text.py --stylometry --json cleaned.txt

# 3. Audit Indonesian/English AI phrases, semicolons, and sentence burstiness
python3 -B scripts/audit_id.py cleaned.txt

# 4. Sanitize PDF metadata (requires pypdf)
python3 -B scripts/clean_pdf_meta.py document.pdf --title "My Document" --author "Your Name"
```

## Installing as an Agent Skill

Copy or clone this repository into your agent's skills directory (for example `~/.claude/skills/no-ai-slop` or upload the folder/ZIP via your platform's Skills Manager).

## Credits & Acknowledgments

- Layer A Unicode/watermark scripts (`clean_text.py`, `inspect_text.py`, `score_stylometry.py`, `text_unicode.py`, `common.py`) are adapted from [`guillaumemeyer/watermarks-remover`](https://github.com/guillaumemeyer/watermarks-remover).
- Anti-slop editing rules incorporate principles inspired by [`hardikpandya/stop-slop`](https://github.com/hardikpandya/stop-slop) and document-preservation concepts from `Turnitout-Humanizer` documentation.

# CLAUDE.md

Small, standalone Python scripts and one HTML page for working with CVE lists. No package, no tests, no build.

## Layout

- `KB-Correlation.py` – scrapes CVEs from a hard-coded nciipc.gov.in monthly page into `<Month>.txt` (appends).
- `RMM-Vulnerabilities.py` – parses an RMM HTML export (`RMM-Vulnerabilities.html`) into `cve_details.csv`.
- `Parse PDF/PDF-Parser.py` – extracts unique CVEs from a PDF into `unique_cves_parsed_from_pdf.txt`.
- `Compare-CVE-Lists/` – compares two text lists (sample inputs/outputs are committed).
- `Combined-Script/` – copies of the three scripts, adjusted to chain via `List1.txt`, run by `Combined-Script.py`.
- `HTML_CVE_checker/CVE_analyzer.html` – client-side analyser, uses SheetJS from cdnjs.

## Conventions

- Scripts are run from their own folder; file names and URLs are hard-coded.
- Dependencies: `beautifulsoup4`, `requests`, `pymupdf`.
- Keep the scripts in `Combined-Script/` in sync with the originals when changing logic.
- Generated outputs and real RMM exports are git-ignored; never commit real client or machine data.
- README is bilingual (Bulgarian + English) – update both sections together.

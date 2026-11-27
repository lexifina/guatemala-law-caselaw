# How this repository was made

Built by `scripts/guatemala-law/runner/gt_cases.py`: the Gaceta Jurisprudencial PDFs are listed by cc.gob.gt's
WordPress media API (`/wp-json/wp/v2/media?search=gaceta`, and `?search=sumario` for Nos. 119-152), fetched one at a time, and read from their own
born-digital text layer (no OCR). Each entry (`EXPEDIENTE n-año`, `Sentencia <fecha>`, summary) becomes one file;
the section heading gives the proceeding and the line before the expediente the outcome. Entries whose summary
mentions minors, family matters, sexual offences or violence against women are not written. A decision date far
from the issue's own quarter (a misprint) is held. An expediente already
in the repository with the same day is not written twice. consultajur.cc.gob.gt (full texts) is a search form
(ASP.NET postbacks) and is not used yet.

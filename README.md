# Togo: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Togo's case law, which global-law reads at `togo/national/caselaw/`.

Decisions of Togo's courts and of the international courts that judge Togolese cases, one file per decision and one commit per decision, in decision-date order, dated the day of decision:

| Folder | Contents | Source |
| --- | --- | --- |
| `cour-supreme/<année>/` | Arrêts of the Cour suprême (judicial and administrative chambers; electoral disputes) | Juricaf (AHJUCAF), pseudonymised text; Journal officiel for arrêts printed there |
| `cour-d-appel-de-lome/<année>/`, `tribunal-de-premiere-instance-de-lome/<année>/` | Decisions of the Lomé courts held by Juricaf | Juricaf (AHJUCAF) |
| `cour-constitutionnelle/<année>/` | Decisions and opinions of the Cour constitutionnelle printed in the Journal officiel | Journal officiel de la République togolaise (new.jo.gouv.tg) |
| `ccja/<année>/` | OHADA Cour commune de justice et d'arbitrage judgments on appeals from Togolese courts | Juricaf (AHJUCAF) |
| `cour-de-justice-cedeao/<année>/` | ECOWAS Court of Justice judgments in cases brought against (or by) Togo | courtecowas.org (judgment PDFs, text layer) |

Each file has YAML front matter (court, date, number, url, source). Protected cases (minors, family, sexual offences, health, asylum) are left out. Text as published: Juricaf's text is the pseudonymised version it publishes; the Journal officiel text of scanned issues is the publisher's OCR, not corrected.

Currently: 328 decisions from 1993-08-12 to 2026-05-06, 66.9% of the 490 published by these sources (Juricaf Togo collection 223; CCJA appeals from Togo 82 (9 found in 145 of Juricaf's 1,323 CCJA decisions read so far, scaled); ECOWAS Court cases involving Togo 30; Journal officiel decisions 155); 22 held back (protected, or no text). By court: Cour suprême du Togo 123, Cour constitutionnelle du Togo 110, Cour d'appel de Lomé 41, Tribunal de première instance de Lomé 30, Cour de justice de la Communauté (CEDEAO) 15, Cour commune de justice et d'arbitrage (OHADA) 9.

Contains information from Juricaf (https://juricaf.org), made available by the AHJUCAF under the Open Database License (ODbL) 1.0; see LICENSE.

### Kevin Madden, PharmD

Healthcare and pharmacy operations leader who designs, builds, and evaluates deterministic clinical AI workflows, interoperability gates, and pharmacy program desks.

My independent engineering work pairs working clinical software with reproducible benchmarks, explicit human-review gates, and clearly stated limitations.

**Selected work**

- [GLP-1 Start Desk](https://kvmadden.com/glp1): pharmacist clinical workflow and program desk for the first 12 weeks of GLP-1 persistence across 32 synthetic patients, pairing FDA DailyMed titration rules and discrete-time competing-risks hazard modeling with employer NPV math and a 92-store cluster-randomized pilot design across 283 automated tests ([source](https://github.com/kvmadden/glp1-start-desk)).
- [Part D Stars Desk](https://kvmadden.com/stars): Medicare Part D Star Ratings program desk on a synthetic 6,000-member plan reproducing 3,320/3,336 published CMS plan scores across 567 MA-PD contracts, with Tukey outer-fence outlier deletion, exact 5-cluster cut-point simulation, Empirical-Bayes contract shrinkage, and PDC outreach across 195 automated tests ([source](https://github.com/kvmadden/stars-desk)).
- [PA Desk](https://kvmadden.com/pa): deterministic PHI redaction, verbatim chart evidence mapping, 2021 race-free CKD-EPI eGFR and UCUM lab normalization, HL7 v2.5.1 to HL7 FHIR R4 Provenance steward gating, and CMS-0057-F Da Vinci CRD, DTR, PAS, and X12 278 AAA recovery verified across 86 automated tests and 48 synthetic case-by-plan evaluations ([source](https://github.com/kvmadden/fhir-handoff-desk)).
- [Pilot-to-Scale Desk](https://kvmadden.com/scale): multi-site GLP-1 continuity queue, Liang-Zeger cluster-robust Difference-in-Differences with pre-trend Wald gating, 340B Gross-to-Net waterfall, Bayesian Monte Carlo EVPI, and 3-year DCF variance bridges verified across 60 automated tests on synthetic data ([source](https://github.com/kvmadden/pilot-to-scale-desk)).
- [Clinical Evidence Map](https://kvmadden.com/evidence): prior-authorization fax review desk linking clinical findings to verbatim source lines. Across 120 blind criterion checks on 24 held-out synthetic packets, 4-model consensus routing assembled 73 of 120 calls with zero silent coverage errors and routed 47 uncertain items to review ([source](https://github.com/kvmadden/clinical-evidence-map)).
- [HIPAA Redaction Gate](https://kvmadden.com/redaction): deterministic clinical text redaction gate with CMS NPI 80840 Luhn, DEA checksum, CMS MBI positional grammar, Safe Harbor age/ZIP generalization, sealed fail-closed send guards, and 318 automated tests. Across 2,577 labeled identifiers in 132 blind synthetic notes, it preserved 99.4% of clinical spans, routed 120 notes to review, and left 12 silent leaks in clean-marked notes ([source](https://github.com/kvmadden/pii-redaction-gate)).
- [Knowledge MCP](https://kvmadden.com/mcp): shared AI agent memory server on Model Context Protocol with Plane 14 Unicode Tag-Block and Trojan Source canonicalization, Shannon entropy secret screening, operator hold queue, and 235 automated tests. Zero of 324 planted values persisted across all 10 MCP write tools, paired with a locked 564-case red-team evaluation ([source](https://github.com/kvmadden/knowledge-mcp)).
- [RxTriage](https://kvmadden.com/triage): transparent pharmacy shift callout ranking engine with counterfactual rank-flip thresholds, an 8-hour circadian acute-fatigue safety floor, rolling 7-day Gini burden fairness, and call audit logs across 56 automated tests on fictional data ([source](https://github.com/kvmadden/rxtriage)).

**Developer and clinical education tools**

- [Operator Skills](https://kvmadden.com/projects/?project=operator-skills): ten Claude Code skills encoding 118 engineering correction rules, epistemic guards, and reproducible behavioral evaluations ([source](https://github.com/kvmadden/operator-skills)).
- [Local Model Workshop](https://kvmadden.com/projects/local-model-workshop/): browser prompt-flow workbench and CLI evaluation harness comparing local LLMs on synthetic medication sig extraction with exact paired McNemar tests, Wilson score intervals, and Cohen's kappa / PABAK across 559 automated tests ([source](https://github.com/kvmadden/local-model-workshop)).
- [Jargon](https://kvmadden.com/jargon): spaced-repetition technical vocabulary learning app paired with a pharmacist verifier audit that flagged at least 9 of 78 AI-accepted explanations and confirmed 5-of-78 factual errors ([source](https://github.com/kvmadden/jargon)).
- [Counter Intelligence](https://kvmadden.com/counter): offline branching clinical dialogue simulation for pharmacy teams practicing 24 public-health-sourced vaccine conversations at pickup ([source](https://github.com/kvmadden/counter-intelligence-sim)).
- [Vax or Fiction](https://kvmadden.com/projects/vax-or-fiction-game/): multiplayer and solo immunization quiz game backed by primary CDC and ACIP source citations and difficulty rubrics ([source](https://github.com/kvmadden/vax-or-fiction-game)).

**[Explore all case studies, live workbenches, and 2,015+ automated portfolio audit checks at kvmadden.com/projects →](https://kvmadden.com/projects)**

Screens and benchmarks use synthetic or public reference data and make no clinical validation claims.

[Résumé](https://kvmadden.com/resume) · [LinkedIn](https://www.linkedin.com/in/kvmadden/) · [kevin@kvmadden.com](mailto:kevin@kvmadden.com)

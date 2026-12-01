# WGS and genetic profiles

[Clinical page](../genomics.html) · [Structured JSON](genomics.json) · [AI reading guide](../ai/genomics/index.html)

Secondary AI-assisted research interpretation, not a primary WGS callset or diagnosis. Null or missing fields mean not supplied or unresolved. Reported calls, withheld findings, population associations and hypotheses are distinct.

[RNA-seq catalogue](../transcriptomics.html) · [RNA-seq AI directory](../ai/rna/index.html)

## Genetic modifiers of postviral vulnerability

Expanded draft: 2026-12-01; initial draft: 2026-11-30; 7 pages; sample collection date: not supplied.

Selected findings and theoretical interpretation from supplied seven-page addendum; primary WGS, raw sequencing, 64-row ledger and other referenced reports were not supplied. No new raw-read analysis or functional testing.

### Full contextual analysis

#### Working model and reported chronology

Primary research priorities · [Addendum p. 1](../genomics.html#genomics-addendum-2026-12-01-working-model)

Working model: distinguish inherited differences in resistance to viral challenge (antigen presentation, target-specific immunity) from differences in resilience (neuronal activity regulation, mitochondrial reserve and recovery). Either may modify the transition to chronic illness; persistent infection is not required for the resilience hypothesis. No combined effect or patient-specific functional impairment has yet been demonstrated.

Reported chronology: longstanding photophobia/tinnitus; COVID in May 2023 followed by acquired disability, PEM and cognitive/sensory deterioration; further sustained worsening after reported NADH exposure in October 2024. Acute severity and exposure mechanisms are not established. [P1, P4]

#### 1 | Immune-response susceptibility

Primary research priorities · [Addendum p. 1](../genomics.html#genomics-addendum-2026-12-01-immune-resistance)

HLA-C*04:01 — supported human association; chronicity hypothesis unconfirmed. The retained xHLA call [P2] matches an allele associated with acute COVID severity in SCOURGE (OR 1.14, 95% CI 1.05–1.25; 9,373 infected participants and 5,943 controls). A separate multicentre study also associated carriage with intubation, although effects varied across cohorts. Altered peptide presentation is a plausible mediator, not a measured clearance defect. Transfer to the patient’s 2023 infection or long COVID is unknown. [1–2]

KIR–HLA — target-specific, not uniformly impaired. C2/C2 is strongly favored (not fully phased); KIR2DS1 is predicted and the KIR2DS4 deletion is read-supported, but absence of an intact copy is conditional. Existing reports describe KIR2DS1 tolerance and KIR2DL1 education. Newer human data show that the combined HLA-A/B/C signal-peptide repertoire predicts NKG2A-mediated education; inferred HLA-B −21T/T alone does not determine it. Thus test specific infected-target and missing-self responses rather than presume global NK suppression. [P2, 3]

OAS1 — counterevidence to a specific adverse haplotype. rs10774671 G/A and rs1131454 G/G imply G–G and A–G at these two sites, not the A–A combination associated with lower transcript abundance. A–G has intermediate expression in the published model. The separate p.Leu139Phe allele remains functionally unresolved. No claim of normal or enhanced patient antiviral function follows. [P1, P3, 4]

ME/CFS GWAS context. BTN2A2 rs9358913 G/G and ARFGEF2/CSE1L rs11482246 T/TA carry reported associated alleles; the latter retains manual indel status. These are modest population-level signals in the cited DecodeME preprint, not proven effector-gene defects. Do not add them to the HLA or rare-variant findings as a risk score. [P3, 5]

#### 2 | Neuronal stress tolerance: KCNT1

Primary research priorities · [Addendum p. 1](../genomics.html#genomics-addendum-2026-12-01-kcnt1)

p.Arg262Trp (R262W), heterozygous, DP19/GQ99, conflicting ClinVar. The original report records an exact-allele clinical case with confounding findings, but no functional study of R262W. A different substitution at the same residue, R262Q, produced increased current and shifted activation in vitro. At 1:1 wild-type/mutant coexpression, activation midpoint shifted from +1.9 to −11.5 mV; not all current properties changed. This is a strong reason to test R262W, not to assume the same gain of function. [P1, 6]

NADH correction: NAD+ and NADP+ potentiated wild-type Slack activity in excised patches, but NADH did not. The reported NADH-associated deterioration therefore motivates testing variant-specific metabolic sensitivity, not direct attribution to channel activation. Exposure, compartmental metabolism and network effects remain unmeasured. [P1, 7]

#### 3 | Mitochondrial and cellular recovery candidates

Primary research priorities · [Addendum p. 2](../genomics.html#genomics-addendum-2026-12-01-mitochondrial-recovery)

| Patient finding [P1, P3] | Additional mechanistic rationale and uncertainty |
| --- | --- |
| SLC25A39 p.Thr130Ile (older p.Thr122Ile), DP25/GQ99; p.Phe239Leu, DP18/GQ99, AD8/10. Both het; phase unknown. | Loss experiments link mitochondrial GSH import to iron–sulfur proteins, OXPHOS and metabolic-state-dependent fitness. SLC25A40 redundancy and feedback regulation may buffer partial defects. Normal whole-cell GSH would not exclude impaired mitochondrial import. Neither exact allele has demonstrated reduced transport. [8–10] |
| HSPD1 p.Glu335Lys Het, DP32; VUS. | Hspd1 heterozygous knockout mice show delayed motor deficits, reduced ATP synthesis and complex III assembly defects. A partial proteostasis-reserve effect could converge with SLC25A39 on respiratory-chain function. Mouse dosage loss is not evidence that this missense allele impairs chaperoning. [11] |
| CACNA1A p.Arg2205Gln Het, DP26; VUS. | CaV2.1 contributes to synaptic regulation; experimental lysosomal calcium-channel loss disrupts organelle fusion. Pre-existing sensory symptoms motivate a stress-recovery hypothesis. Neither neuronal excitability nor lysosomal dysfunction is established for this allele. [12] |

#### 4 | Focused tests that could distinguish modifiers from bystanders

Primary research priorities · [Addendum p. 2](../genomics.html#genomics-addendum-2026-12-01-focused-tests)

First, computational/sequence prerequisites: confirm exact alleles, transcripts and local evidence; resolve SLC25A39 cis/trans phase using informative reads or targeted long-read/segregation if needed (prior exact-window review found no shared fragments). A trans result would refine the experimental genotype, not establish dysfunction. [P3]

1. KCNT1: compare wild-type, R262W and 1:1 coexpression by patch clamp; assess current, gating, sodium dependence and separate NAD+/NADH responses. 2. SLC25A39: model the phased genotype; quantify mitochondrial isotope-labelled GSH uptake, GSH/GSSG, iron–sulfur enzymes and respiratory reserve under baseline and controlled metabolic stress. 3. CACNA1A/HSPD1: test channel/lysosomal fusion or chaperone/respiratory assembly, respectively, including recovery after stress. 4. HLA/KIR: confirm relevant types if necessary; compare receptor-defined NK subsets and antigen-specific T-cell responses against defined targets.

Discriminating result: reproducible genotype-dependent impairment, especially under stress, reversed by allele correction in matched cellular models. Normal results in relevant conditions lower priority; nonspecific abnormalities in patient cells alone cannot separate inherited susceptibility from acquired disease. These are specialist research assays, not routine clinical tests; no genotype-directed treatment or patient stress challenge is proposed.

#### Evidence register

Evidence and limitations · [Addendum p. 2](../genomics.html#genomics-addendum-2026-12-01-primary-references)

Patient sources: [P1] WGS_full_report_20261125_v2.txt, “Clinical context”, “Rare variants”, “Incidental findings”, “Medication-related findings”. [P2] KIR_HLA_clinical_report_v4.pdf, pp. 1–4 (PDF page numbering), and technical handoff §§4, 7, 9–11. [P3] PGS clinical report, “Disease-focused context”; technical report, “Separate targeted follow-up”. [P4] Sensory clinical interpretation, “Clinical relevance and next steps”.

[1–2] SCOURGE HLA study (2023), PMID 37528566; multicentre HLA-C*04:01 study (2021), PMC8410317. [3–5] Lin et al., Nat Immunol (2026); OAS1, Nat Genet (2022); DecodeME (2025; preprint cited in P3). [6–7] Filareto et al., Front Cell Neurosci (2025), Fig. 1; Tamsett et al., J Neurosci (2009), Figs. 5–6. [8–10] Wang et al., Nature (2021); Shi et al., Nat Commun (2022); Liu et al., Science (2023). [11–12] Hspd1 mouse study (2013), PMID 23466696; Tian et al., PLoS Biol (2015). Scope: synthesis of the revised Pro interpretation, supplied source reports and cited literature. No new raw-read analysis or patient functional testing; all original technical dispositions remain unchanged.

#### Appendix A — purpose

Secondary susceptibility candidates · [Addendum p. 3](../genomics.html#genomics-addendum-2026-12-01-secondary-scope)

Purpose: preserve the nine previously omitted candidate groups (KCNH5, GRM1, CNTN5, SLC6A13, NNT, C4A/C4B, CLYBL, GRIN2A and TUFM) for future research. Inclusion reflects a reason to retain evidence, not a finding of increased individual risk. Original observations, new biological context and proposed tests are distinguished below. No new patient callset, RNA, protein or functional assay was examined.

#### A1 | KCNH5 — neuronal excitability

Secondary susceptibility candidates · [Addendum p. 3](../genomics.html#genomics-addendum-2026-12-01-kcnh5)

Original evidence [A1]: GRCh38 chr14:62707663 T>C, p.Ile938Val, GT 0/1, DP22; VUS. The WGS report retained it for epilepsy/developmental phenotype and segregation; no variant-specific mechanism was demonstrated. Exact transcript version, GQ, AD and frequency are not printed in the supplied summary.

Additional rationale [13]: Kv10.2 regulates somatodendritic electrical coupling. Human disease studies implicate missense changes in voltage-sensing/pore domains; p.Arg327His changes channel gating. That is evidence for other alleles, not Ile938Val. A subtle stress-dependent effect is speculative; neither gain nor loss of function can be assigned. Next: recover exact transcript/domain, population frequency and current allele evidence before considering heterozygous patch-clamp testing alongside KCNT1.

#### A2 | GRM1 — glutamatergic regulation

Secondary susceptibility candidates · [Addendum p. 3](../genomics.html#genomics-addendum-2026-12-01-grm1)

Original evidence [A1]: chr6:146434416 C>A, p.Pro1069Thr, VUS; phenotype conditional. The supplied text does not give GT, GQ, DP, AD, frequency or transcript version for this row. The report did not establish a GRM1-related neurological disorder.

Additional rationale [14]: mGluR1 signals through G proteins, phospholipase C and intracellular calcium. Altered signaling could affect neuronal adaptation, but no direction of effect, functional evidence or postviral association is established for this allele here. Next: recover allele-level data; only then consider ligand-response and signaling assays in the appropriate isoform.

#### A3 | CNTN5 — sensory circuitry / structural uncertainty

Secondary susceptibility candidates · [Addendum p. 3](../genomics.html#genomics-addendum-2026-12-01-cntn5)

Original evidence [A1]: DELLY INV00001975, chr11:99819752–99820579; registry CF-CNTN5-JUNCTION. Nine split fragments and six potentially overlapping pairs support one 3-to-3 junction; no reciprocal junction, 7 bp query gap. Nominal interval crosses 13 terminal coding bases in three transcripts. Full structure, phase and functional effect unresolved; do not count 15 independent molecules or infer a simple inversion/knockout.

Additional rationale [15]: Cntn5-null mice show disturbed auditory-brainstem synapse development and delayed auditory response latencies. This makes sensory-circuit vulnerability worth retaining given longstanding tinnitus and later sound intolerance [P1, P4]; the animal developmental phenotype is not proof of this patient’s altered auditory physiology. Next: resolve both breakpoints and transcript consequences with local assembly or targeted long reads; correlate with existing hearing records before functional studies.

#### A4 | SLC6A13 — transport hypothesis, low priority

Secondary susceptibility candidates · [Addendum p. 3](../genomics.html#genomics-addendum-2026-12-01-slc6a13)

Original evidence [A1]: chr12:259833 CA>C, p.Val74CysfsTer32 on an alternative transcript. Function unproven; GT, depth, quality, frequency and precise transcript are not supplied in the summary.

Additional rationale/counterevidence [16]: GAT2 transports GABA and taurine, but mouse deletion studies localize it largely outside brain parenchyma and show altered tissue taurine, not a major synaptic GABA-inactivation role. Do not infer impaired central inhibition. Next: establish transcript relevance and true allele consequence before any transport experiment.

#### A5 | NNT — mitochondrial NADPH and stress reserve

Secondary susceptibility candidates · [Addendum p. 4](../genomics.html#genomics-addendum-2026-12-01-nnt)

Original evidence [A1]: chr5:43645469 C>G, p.Pro468Arg. Described as a single unclassified allele in a recessive disease gene, retained among uncertain/unclassified candidates. No patient NNT activity or adrenal phenotype established. Exact GT, transcript, DP, GQ, AD and population frequency are not printed in the supplied summary; do not assume pathogenic carrier status.

Additional rationale [17–18]: NNT uses the mitochondrial proton gradient to support NADPH production, supplying reducing equivalents for antioxidant systems, including glutathione recycling. Human NNT deficiency causes recessive glucocorticoid deficiency; knockdown experiments in adrenal cells demonstrate redox impairment. A partial-function allele could affect reserve under stress and converge with SLC25A39-mediated glutathione import, but this is a gene-level hypothesis. Neither redox deficit, adrenal dysfunction, nor interaction with the patient’s other alleles is established.

Discriminating test: recover exact annotation, frequency and read support; if credible, compare NNT activity, mitochondrial NADPH/redox state and recovery in matched cells under controlled stress. Check existing endocrine data if a specific adrenal-insufficiency question arises; biochemical abnormalities alone cannot attribute effects to Pro468Arg. Normal relevant allele-model function would lower its priority.

#### A6 | C4A/C4B — quantitative immune-response variation

Secondary susceptibility candidates · [Addendum p. 4](../genomics.html#genomics-addendum-2026-12-01-c4)

Original evidence [A2–A3]: C4Investigator, 25 Nov 2026, research-grade. Source BAM GRCh38, vendor-filtered/deduplicated; pinned commit a3bd9eb860bf9e7bb712554c61d8775e24eeeabb. Regional MHC read extraction yielded 525,280 pairs. Pileup-based result recovered after HTML export failure; numerical audit reproduced rounded calls from saved depth/count data, not a new specimen.

| Metric | Observed / reported | Interpretive limit |
| --- | --- | --- |
| Total C4 | 2 × 40 / 23 = 3.47826087; rounded 3 | 0.021739 below 3.5; +0.625% crosses boundary. No calibrated CI. |
| C4A / C4B | 2 / 1; exon 26 counts 18.8 / 8.0 | A-like fraction 70.15%; marker-derived, unphased. |
| Long / short | 2 / 1; depth signals 29.4275 / 11 | HERV insertion status, not phased to A/B. |
| Rodgers / Chido | 1 / 2; exon 28 counts 11 / 14 | Different marginals; recombination possible, not demonstrated. |
| If total rounded to 4 | A/B 3/1; L/S 3/1; Rg/Ch 2/2 | Sensitivity illustration only, not another measured genotype. |

Technical qualifications: combined C4 median 40 (six DP rows, columns 17,500–20,000); TNXB MHC median 23 denominator; C4 MHC median 17 passes gate ≥6. E29_16 G39/T1/INS0 is a narrow insertion-marker observation. The unused mhc_c4_copy and c4_exon_del zeros are not biology. Nine of 21,058 symbol strings differ in an intron-9 reconstruction; original R results retained. No functional copy count or read-backed phase. DELLY’s coding mask means its earlier negative result cannot clear C4.

Modifier rationale: C4 dosage may influence classical/lectin complement capacity and immune-complex handling. Three copies occur in population cohorts; neither low activity nor an adverse direction for viral clearance/chronicity follows from this genotype. HLA and C4 lie in the MHC; do not count them as independent additive risk evidence without haplotype/LD analysis. Next: review existing C3/C4 and CH50 (AH50 if indicated); targeted ddPCR if exact copy number is consequential. Normal complement function would weaken a broad complement-deficit hypothesis, not exclude every context-dependent effect. [A2, A3, 19]

#### A7 | CLYBL — mitochondrial B12 handling and immunometabolism

Secondary susceptibility candidates · [Addendum p. 5](../genomics.html#genomics-addendum-2026-12-01-clybl)

Original evidence [A4–A6]: rs117553493 C/C is the lead comparator (study contrast CC to CT; replication reported in UKB2). The preprint describes a blood cis-eQTL and candidate enhancer at this lead; the putamen analysis concerns other linked markers. Four supported shared-set genotypes lack alternate alleles associated with higher CLYBL expression in the reported model. No patient RNA, protein, B12 phenotype or haplotype phase was measured.

| rsID / GRCh38 chr13 POS | REF/ALT; final GT | GQ; DP / MIN; fragments | GWAS PIP T2 \| T3 |
| --- | --- | --- | --- |
| rs117553493 99911262 | C/T; C/C | 81; 31/28; C24 | Outside \| Outside |
| rs9585273 99907535 | G/A; WITHHELD | 57; 21/21; G16 | 0.515 \| Excluded |
| rs9585274 99910510 | G/A; G/G | 34; 23/23; G17, DEL1 | 0.134 \| 0.28 |
| rs79025431 99912382 | C/T; C/C | 72; 30/29; C21 | 0.114 \| 0.24 |
| rs60217909 99913530 | C/T; C/C | 72; 29/26; C27 | 0.051 \| 0.10 |
| rs79477241 99917322 | T/C; T/T | 44; 26/26; T18 | 0.182 \| 0.38 |

Hold preserved: rs9585273 source suggests G/G, but overlaps the generic mapping-exclusion interval at chr13:99,907,535. Concordant reads do not remove the hold. This is not evidence of a deletion. At rs9585274, 17/18 qualifying observations support G (94.44%); the single deletion-bearing fragment does not establish a deletion call. [A5, A6]

Fine-mapping: Table 2 is the five-variant full GWAS credible set. Table 3 refits 2,078 shared GWAS/eQTL variants and omits the highest-PIP member rs9585273. For its four shared variants the authors report colocalization PP.H4=0.994 with putamen CLYBL expression (GTEx v10). Do not combine or renormalize PIPs, treat four linked markers as four independent effects, or infer low patient expression. SuSiE compatibility with the nonadditive genotype-transition statistics and dosage LD was not verified. The separate Arg259-stop allele rs41281112 was outside the run; the paper reports no ME/CFS association for it. Its patient genotype is unknown.

Additional gene-level evidence [20]: experiments in CLYBL-deficient cells demonstrate accumulation of C5-pathway metabolites and disturbed mitochondrial cobalamin metabolism; itaconyl-CoA can inactivate the B12 cofactor of methylmalonyl-CoA mutase (MMUT). Itaconate is an immunomodulatory metabolite. This is a concrete route by which immune activation could interact with mitochondrial metabolism if relevant CLYBL function were reduced. However, even homozygous human CLYBL loss has been observed in apparently healthy people with lower circulating B12. The patient’s common tags are not a CLYBL knockout and do not establish this mechanism.

Research next step: resolve the existing map hold only if necessary; audit the allele-specific eQTL/LD and colocalization before testing expression. Existing B12, MMA and renal-function results can contextualize systemic B12 status, but cannot establish tissue-specific CLYBL effects. For research, measure CLYBL expression/activity and relevant metabolites in a validated genotype/allele-edited model, with controlled itaconate exposure and matched controls. Do not infer supplementation need or response from these markers.

Evidence level: plausible pathway hypothesis with preliminary, non-replicated-in-DecodeME association; no demonstrated patient metabolic defect. See next page for study-level counterevidence.

#### A8 | GRIN2A — glutamatergic signaling

Secondary susceptibility candidates · [Addendum p. 6](../genomics.html#genomics-addendum-2026-12-01-grin2a)

Original evidence [A4–A6]: rs74963073, chr16:10008215 C>T; C/C, GQ90, DP33/MIN_DP29, C21 qualifying fragments. Intronic association; author-reported enhancer context. Comparator CC to CT, reported replication in AoU. No patient nonreference allele at this site, gene-wide GRIN2A assessment, expression measurement or assigned receptor-function change.

Additional rationale [21]: GluN2A-containing NMDA receptors participate in calcium-dependent synaptic plasticity. This raises a neuronal adaptation hypothesis alongside GRM1 and channel candidates, but neither effector-gene assignment nor altered NMDA signaling is established. Verify enhancer/effector context and independent replication before allele-editing studies. No NMDA-directed treatment inference.

#### A9 | TUFM — mitochondrial translation / innate immune signaling

Secondary susceptibility candidates · [Addendum p. 6](../genomics.html#genomics-addendum-2026-12-01-tufm)

Original evidence [A4–A6]: SBK1-region rs76847656, chr16:28261692 T>C; T/T, GQ99, DP39/MIN_DP36, T27 fragments. Comparator TT to CT, replication reported in AoU. SBK1 is the nearest-gene label; SH2B1 and TUFM are regional hypotheses, with whole-blood cis-eQTLs reported for TUFM and CCDC101. Effect allele and slope were not independently verified. No TUFM coding variant or altered TUFM expression established by this run.

Additional rationale [22–23]: TUFM participates in mitochondrial protein translation. In cell experiments the NLRX1–TUFM complex promotes autophagy while limiting RIG-I-like receptor-induced type I interferon. Thus a real regulatory effect could influence both bioenergetics and antiviral responses; its net direction would depend on context. Neither diminished translation nor excessive viral immune suppression follows from T/T. First audit effect allele, tissue specificity, LD and competing effector genes; then consider expression/translation and IFN/autophagy assays in matched models if the signal holds.

#### Seven lead markers from the same source study [A4–A6]

Association study context · [Addendum p. 6](../genomics.html#genomics-addendum-2026-12-01-seven-leads)

| Locus / marker | GRCh38 POS; REF/ALT | GT; GQ; DP/MIN | Fragments; contrast; replication |
| --- | --- | --- | --- |
| ETV5 rs115186419 | 3:186075329 T/C | T/T; 90; 33/30 | T26; TT→CT; AoU |
| CSMD1 rs73175505 | 8:5338479 C/T | C/C; 90; 34/32 | C26; CC→CT; UKB2 |
| BICD1 rs261902 | 12:32323793 A/G | A/G; 99; 36/— | A10/G16; AG→AA; AoU |
| CLYBL rs117553493 | 13:99911262 C/T | C/C; 81; 31/28 | C24; CC→CT; UKB2 |
| RORA rs72741654 | 15:61322139 C/T | C/C; 63; 22/21 | C18; CC→CT; AoU |
| GRIN2A rs74963073 | 16:10008215 C/T | C/C; 90; 33/29 | C21; CC→CT; AoU |
| SBK1 rs76847656 | 16:28261692 T/C | T/T; 99; 39/36 | T27; TT→CT; AoU |

All seven calls match the first genotype in the selected comparison; the paper estimates a lower probability for the second. These are comparator genotypes, not seven damaging mutations. BICD1 is the sole supported nonreference allele: vendor/gVCF concordance, AD13/23, common G AF0.823, intronic NM_001714.4 / ENST00000652176.1:c.1006-3668A>G, VEP MODIFIER. Broad candidate mask only (diagnostic); no blocking depth/map overlap. ETV5 intronic; CSMD1 nearest-gene label with an unidentified second credible-set member; RORA distinct severe-ME/CFS signal not in LD. No causal gene assignment or summed risk score. [A4–A6]

#### Association evidence and technical boundaries [A4–A6]

Evidence and limitations · [Addendum p. 7](../genomics.html#genomics-addendum-2026-12-01-association-boundaries)

Slaughter v2 is a preprint: UKB discovery 1,268 cases/113,132 controls; UKB2 319 cases, AoU 371 cases. No lead was significant in all three primary cohorts. Explicit PEM was not required by biobank phenotyping. The risk differences describe genotype transitions, not additive ORs or calibrated individual risks. DecodeME lookups were near-null: ETV5 RD −0.0014 (95% CI −0.0036,+0.0008), p=.23; CSMD1 +0.0004 (−0.0018,+0.0026), p=.72; BICD1 +0.0000 (−0.0029,+0.0029), p=.99; CLYBL −0.0002 (−0.0024,+0.0019), p=.85. Shared UKB controls and omitted age limit independence. FDR audit: displayed q-values match BH over 176 displayed rows; under one 670,243-test BH family with 176 rejections, largest rejected p ≤1.313×10⁻⁵; six displayed p-values exceed this. Export/selection definitions need reconciliation; not proof of invalidity.

The bounded 12-site run used original GRCh38 gVCF, vendor SNP/indel VCFs, BAM and FASTA, bcftools 1.22/samtools 1.22.1; VEP116.3. All 12 REF checks and 52 commands completed; 11 supported GTs (10 reference, one nonreference), one hold. GQ≥20/DP≥10, explicit reference blocks, concordant vendor PASS for accepted SNP ALT, AD/fragment balance, MQ/BQ≥20 and three masks; all 11 pass GQ30. Aggregate dispositions replayed, not raw-read counts. Missing variant-only rows are not reference calls. Raw inputs/full 64-row table not supplied here; exact unreported GT/quality/AF/transcript fields remain unknown.

#### Practical research order (not a disease-risk ranking)

Evidence and limitations · [Addendum p. 7](../genomics.html#genomics-addendum-2026-12-01-research-order)

First: retain primary KCNT1/SLC25A39/CACNA1A/HSPD1 and HLA/KIR priorities from pages 1–2. For secondary candidates, obtain existing WGS 64-row ledger and CNTN5 junction evidence before new sequencing. Consider CLYBL and TUFM for pathway-specific literature/association work, not confirmed deficiencies. Reconcile C4 only if functional evidence/decision warrants it. NNT and CNTN5 merit focused resolution; KCNH5 and GRM1 need exact-allele evidence; SLC6A13 is transcript-dependent and biologically weaker for central inhibition. GRIN2A requires replicated regulatory evidence. Normal targeted assays may lower priority; patient-cell abnormalities alone cannot prove inherited effects. No ad hoc multi-gene risk score or genotype-directed therapy.

#### Patient-source register (additional to P1–P4)

Evidence and limitations · [Addendum p. 7](../genomics.html#genomics-addendum-2026-12-01-appendix-references)

[A1] WGS_full_report_20261125_v2.txt: “Rare variants: principal clinical questions”, “Incidental findings and biological hypotheses”, “Other retained structural findings”, “Additional retained nuclear alleles”, “What remains unresolved”. Underlying register: 02_registers/nuclear/reconciled_nuclear_20261125.tsv (not supplied as a separate file); E5 structural register. [A2] C4 clinical report (sample identifier omitted).pdf, pp. 1–3. [A3] TECHNICAL_REPORT.md (C4Investigator), §§1, 3–5, 8. [A4] MECFS_clinical_report.md, §§1–3. [A5] MECFS_technical_report.md, §§1, 3–5. [A6] PRO_final_interpretation_original.pdf, pp. 1–3. Slaughter v2: doi:10.64898/2026.09.09.26362115 (as recorded in supplied reports; preprint).

Additional scientific references (gene-level, not patient validation)

[13] KCNH5 disease and domain study, Neurology (2023). PMC9946193

[14] NCBI Gene: GRM1; RefSeq curated function. Gene 2911

[15] Toyoshima et al., CNTN5-deficient auditory pathways, Dev Biol (2009). PMID 19818338

[16] GAT2 deletion alters liver and brain taurine, J Biol Chem (2012). PMID 22896705

[17] NCBI Gene: NNT; RefSeq curated function. Gene 23530

[18] Meimaridou et al., NNT and glucocorticoid deficiency, Nat Genet (2012). PMID 22634753

[19] C4Investigator method and population context, HLA. PMID 37899688

[20] Shen et al., CLYBL connects itaconate to vitamin B12, Cell (2017). PMID 29056341

[21] NCBI Gene: GRIN2A; RefSeq curated function. Gene 2903

[22] NCBI Gene: TUFM; RefSeq curated function. Gene 7284

[23] Lei et al., NLRX1–TUFM, IFN and autophagy, Immunity (2012). PMID 22749352

Scope: this appendix preserves the nine discussed secondary candidate groups and the related 12-site context. It does not promote other incidental, benign or downgraded original findings, repeat genome-wide work, or replace the complete WGS, C4, KIR/HLA, PGS, sensory or STR archives. New gene-level references are contextual, not an exhaustive current exact-allele literature or ClinVar reclassification.

### Selected genomic findings

Reported dispositions, not clinical risk assignments. Complete normalized fields, including allele depths, phase and technical details, are in the JSON export.

| Gene / variant | Locus | Reported call | Disposition / classification | Call evidence | Phase | Context |
| --- | --- | --- | --- | --- | --- | --- |
| HLA-C | — | HLA-C*04:01 | retained call | — | — | [p. 1](../genomics.html#genomics-addendum-2026-12-01-immune-resistance) |
| HLA-C | — | C2/C2 | strongly favored | — | not fully phased | [p. 1](../genomics.html#genomics-addendum-2026-12-01-immune-resistance) |
| KIR2DS1 | — | Not specified | predicted | — | — | [p. 1](../genomics.html#genomics-addendum-2026-12-01-immune-resistance) |
| KIR2DS4 | — | Not specified | conditional | — | — | [p. 1](../genomics.html#genomics-addendum-2026-12-01-immune-resistance) |
| HLA-B | — | −21T/T | inferred | — | — | [p. 1](../genomics.html#genomics-addendum-2026-12-01-immune-resistance) |
| OAS1 · rs10774671 | — | G/A | reported | — | — | [p. 1](../genomics.html#genomics-addendum-2026-12-01-immune-resistance) |
| OAS1 · rs1131454 | — | G/G | reported | — | — | [p. 1](../genomics.html#genomics-addendum-2026-12-01-immune-resistance) |
| OAS1 · p.Leu139Phe | — | Not specified | function unresolved | — | — | [p. 1](../genomics.html#genomics-addendum-2026-12-01-immune-resistance) |
| BTN2A2 · rs9358913 | — | G/G | reported association marker | — | — | [p. 1](../genomics.html#genomics-addendum-2026-12-01-immune-resistance) |
| ARFGEF2/CSE1L · rs11482246 | — | T/TA | manual indel | — | — | [p. 1](../genomics.html#genomics-addendum-2026-12-01-immune-resistance) |
| KCNT1 · p.Arg262Trp | — | heterozygous | reported · conflicting ClinVar | DP 19 · GQ 99 | — | [p. 1](../genomics.html#genomics-addendum-2026-12-01-kcnt1) |
| SLC25A39 · p.Thr130Ile | — | heterozygous | reported | DP 25 · GQ 99 | unknown | [p. 2](../genomics.html#genomics-addendum-2026-12-01-mitochondrial-recovery) |
| SLC25A39 · p.Phe239Leu | — | heterozygous | reported | DP 18 · GQ 99 · AD 8/10 | unknown | [p. 2](../genomics.html#genomics-addendum-2026-12-01-mitochondrial-recovery) |
| HSPD1 · p.Glu335Lys | — | heterozygous | reported · VUS | DP 32 | — | [p. 2](../genomics.html#genomics-addendum-2026-12-01-mitochondrial-recovery) |
| CACNA1A · p.Arg2205Gln | — | heterozygous | reported · VUS | DP 26 | — | [p. 2](../genomics.html#genomics-addendum-2026-12-01-mitochondrial-recovery) |
| KCNH5 · p.Ile938Val | chr14:62707663 T>C | 0/1 | reported · VUS | DP 22 | — | [p. 3](../genomics.html#genomics-addendum-2026-12-01-kcnh5) |
| GRM1 · p.Pro1069Thr | chr6:146434416 C>A | Not specified | phenotype conditional · VUS | — | — | [p. 3](../genomics.html#genomics-addendum-2026-12-01-grm1) |
| CNTN5 | chr11:99819752–99820579 | Not specified | structure unresolved | — | — | [p. 3](../genomics.html#genomics-addendum-2026-12-01-cntn5) |
| SLC6A13 · p.Val74CysfsTer32 | chr12:259833 CA>C | Not specified | transcript dependent | — | — | [p. 3](../genomics.html#genomics-addendum-2026-12-01-slc6a13) |
| NNT · p.Pro468Arg | chr5:43645469 C>G | Not specified | unclassified · unclassified | — | — | [p. 4](../genomics.html#genomics-addendum-2026-12-01-nnt) |
| C4A/C4B | — | Estimated 3 copies | threshold sensitive | — | — | [p. 4](../genomics.html#genomics-addendum-2026-12-01-c4) |
| CLYBL · rs117553493 | chr13:99911262 C>T | C/C | supported reference | DP 31 · GQ 81 · MIN_DP 28 | — | [p. 5, 6](../genomics.html#genomics-addendum-2026-12-01-clybl) |
| CLYBL · rs9585273 | chr13:99907535 G>A | WITHHELD | withheld | DP 21 · GQ 57 · MIN_DP 21 | — | [p. 5](../genomics.html#genomics-addendum-2026-12-01-clybl) |
| CLYBL · rs9585274 | chr13:99910510 G>A | G/G | supported reference | DP 23 · GQ 34 · MIN_DP 23 | — | [p. 5](../genomics.html#genomics-addendum-2026-12-01-clybl) |
| CLYBL · rs79025431 | chr13:99912382 C>T | C/C | supported reference | DP 30 · GQ 72 · MIN_DP 29 | — | [p. 5](../genomics.html#genomics-addendum-2026-12-01-clybl) |
| CLYBL · rs60217909 | chr13:99913530 C>T | C/C | supported reference | DP 29 · GQ 72 · MIN_DP 26 | — | [p. 5](../genomics.html#genomics-addendum-2026-12-01-clybl) |
| CLYBL · rs79477241 | chr13:99917322 T>C | T/T | supported reference | DP 26 · GQ 44 · MIN_DP 26 | — | [p. 5](../genomics.html#genomics-addendum-2026-12-01-clybl) |
| CLYBL · rs41281112 · Arg259-stop | — | Unknown (outside run) | outside run unknown | — | — | [p. 5](../genomics.html#genomics-addendum-2026-12-01-clybl) |
| ETV5 · rs115186419 | chr3:186075329 T>C | T/T | supported reference | DP 33 · GQ 90 · MIN_DP 30 | — | [p. 6](../genomics.html#genomics-addendum-2026-12-01-seven-leads) |
| CSMD1 · rs73175505 | chr8:5338479 C>T | C/C | supported reference | DP 34 · GQ 90 · MIN_DP 32 | — | [p. 6](../genomics.html#genomics-addendum-2026-12-01-seven-leads) |
| BICD1 · rs261902 | chr12:32323793 A>G | A/G | supported nonreference | DP 36 · GQ 99 · AD 13/23 | — | [p. 6](../genomics.html#genomics-addendum-2026-12-01-seven-leads) |
| RORA · rs72741654 | chr15:61322139 C>T | C/C | supported reference | DP 22 · GQ 63 · MIN_DP 21 | — | [p. 6](../genomics.html#genomics-addendum-2026-12-01-seven-leads) |
| GRIN2A · rs74963073 | chr16:10008215 C>T | C/C | supported reference | DP 33 · GQ 90 · MIN_DP 29 | — | [p. 6](../genomics.html#genomics-addendum-2026-12-01-grin2a) |
| SBK1 · rs76847656 | chr16:28261692 T>C | T/T | supported reference | DP 39 · GQ 99 · MIN_DP 36 | — | [p. 6](../genomics.html#genomics-addendum-2026-12-01-tufm) |

## Genetic Genie profiles

Existing consumer genotype annotations; underlying sample date and assay unknown.

### Genetic Genie legend

- **+/+** — Homozygous — two copies of the vendor-designated allele

- **+/-** — Heterozygous — one copy of the vendor-designated allele

- **-/-** — Normal (vendor label) — no copies of the vendor-designated allele

These are the vendor’s designations for diploid genotypes relative to its selected allele; sex-linked loci may use a different convention. The designated allele need not be the reference or a pathogenic allele. These symbols do not establish pathogenicity, enzyme activity or a clinical diagnosis.

### Genetic Genie Detox Profile

Report date: 2026-11-25; sample date: unknown. [Original report chronology](../timeline.html#reports:report:513c897e57d98de9433573018f36230a) · [Profile](../genomics.html#report-report:513c897e57d98de9433573018f36230a)

| Gene / variant | rsID | Genotype | Vendor annotation | Source page |
| --- | --- | --- | --- | --- |
| CYP1A1 C2453A | rs1799814 | GG | -/- | 1 |
| CYP1A1 m3 T3205C | rs4986883 | TT | -/- | 1 |
| CYP1A1*2C A4889G | rs1048943 | TT | -/- | 1 |
| CYP1A2 164A>C | rs762551 | AA | -/- | 1 |
| CYP1B1 L432V | rs1056836 | GC | +/- | 1 |
| CYP1B1 N453S | rs1800440 | TT | -/- | 1 |
| CYP1B1 R48G | rs10012 | GC | +/- | 1 |
| CYP2A6*2 1799T>A | rs1801272 | AA | -/- | 1 |
| CYP2A6*20 | rs568811809 | II | -/- | 1 |
| CYP2C19*17 | rs12248560 | CC | -/- | 1 |
| CYP2C9*2 C430T | rs1799853 | CC | -/- | 1 |
| CYP2C9*3 A1075C | rs1057910 | AA | -/- | 1 |
| CYP2D6 100C>T | rs1065852 | AA | +/+ | 1 |
| CYP2D6 2850C>T | rs16947 | GG | -/- | 1 |
| CYP2D6 S486T | rs1135840 | GG | -/- | 1 |
| CYP2E1*1B 10023G>A | rs55897648 | GG | -/- | 1 |
| CYP2E1*1B 9896C>G | rs2070676 | GC | +/- | 1 |
| CYP2E1*4 4768G>A | rs6413419 | GG | -/- | 1 |
| CYP3A4*16 T185S | rs12721627 | GG | -/- | 1 |
| CYP3A4*1B | rs2740574 | TT | -/- | 1 |
| CYP3A4*2 S222P | rs55785340 | AA | -/- | 1 |
| CYP3A4*3 M445T | rs4986910 | AA | -/- | 1 |
| GSTP1 A114V | rs1138272 | CC | -/- | 1 |
| GSTP1 I105V | rs1695 | AG | +/- | 1 |
| NAT1 R187Q | rs4986782 | GG | -/- | 1 |
| NAT1 R64W | rs1805158 | CC | -/- | 1 |
| NAT2 G286E | rs1799931 | GG | -/- | 1 |
| NAT2 I114T | rs1801280 | CC | +/+ | 1 |
| NAT2 K268R | rs1208 | GG | +/+ | 1 |
| NAT2 R197Q | rs1799930 | GG | -/- | 1 |
| NAT2 R64Q | rs1801279 | GG | -/- | 1 |
| SOD2 A16V | rs4880 | AG | +/- | 1 |

### Genetic Genie Methylation Profile

Report date: 2026-11-25; sample date: unknown. [Original report chronology](../timeline.html#reports:report:a7e6f09fe5eee1f572acb5703912d17d) · [Profile](../genomics.html#report-report:a7e6f09fe5eee1f572acb5703912d17d)

| Gene / variant | rsID | Genotype | Vendor annotation | Source page |
| --- | --- | --- | --- | --- |
| ACAT1-02 | rs3741049 | GG | -/- | 1 |
| AHCY-01 | rs819147 | CT | +/- | 1 |
| AHCY-02 | rs819134 | GA | +/- | 1 |
| AHCY-19 | rs819171 | CT | +/- | 1 |
| BHMT-02 | rs567754 | TT | +/+ | 1 |
| BHMT-04 | rs617219 | CC | +/+ | 1 |
| BHMT-08 | rs651852 | TT | +/+ | 1 |
| CBS A360A | rs1801181 | GG | -/- | 1 |
| CBS C699T | rs234706 | GG | -/- | 1 |
| CBS N212N | rs2298758 | GG | -/- | 1 |
| COMT H62H | rs4633 | TT | +/+ | 1 |
| COMT P199P | rs769224 | GG | -/- | 1 |
| COMT V158M | rs4680 | AA | +/+ | 1 |
| MAO-A R297R | rs6323 | TT | +/+ | 1 |
| MTHFR 03 P39P | rs2066470 | GG | -/- | 1 |
| MTHFR A1298C | rs1801131 | TG | +/- | 1 |
| MTHFR C677T | rs1801133 | GG | -/- | 1 |
| MTR A2756G | rs1805087 | AA | -/- | 1 |
| MTRR A664A | rs1802059 | GG | -/- | 1 |
| MTRR A66G | rs1801394 | GG | +/+ | 1 |
| MTRR H595Y | rs10380 | CC | -/- | 1 |
| MTRR K350A | rs162036 | AA | -/- | 1 |
| MTRR R415T | rs2287780 | CC | -/- | 1 |
| SHMT1 C1420T | rs1979277 | GA | +/- | 1 |
| VDR Bsm | rs1544410 | TT | +/+ | 1 |
| VDR Taq | rs731236 | GG | -/- | 1 |

#### Vendor background and interpretation

Summary of the Genetic Genie methylation report, pages 2–4. The proposed functional effects and clinical associations are vendor commentary, not established findings in this patient.

**Folate and homocysteine.** The report discusses MTHFR variants in relation to folate metabolism and homocysteine, MTR and MTRR in relation to vitamin B12-dependent methionine synthesis, and BHMT as an alternative remethylation pathway. AHCY is discussed in relation to S-adenosylhomocysteine metabolism.

**Neurotransmitters and vitamin D.** The report relates COMT and MAO-A to catecholamine metabolism and discusses VDR in connection with vitamin D signaling and proposed methyl-donor tolerance. It notes that its VDR Taq and MAO-A conventions may differ from other literature; MAO-A is X-linked.

**Transsulfuration and related pathways.** The report discusses CBS in relation to homocysteine and sulfur metabolism, and includes ACAT/SHMT background. It explicitly acknowledges limited evidence for several proposed CBS and VDR associations.

**Clinical interpretation.** The report distinguishes genotype from gene expression and describes its material as informational rather than diagnostic. The listed variants alone do not demonstrate impaired methylation, nutrient deficiency or a need for supplements.

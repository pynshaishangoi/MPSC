# MPSC Smart Study Hub V5

A mobile-friendly GitHub Pages study hub for Meghalaya competitive examinations. Priority tracks: MPSC Inspector of Taxes, DSC East Khasi Hills LDA-cum-Typist and MPSC Secretariat LDA.

## Verified repository snapshot — 3 December 2026

- **1,413 active unique question records**: 592 legacy embedded questions plus 821 records mirrored in 23 archived batches. All 1,413 are embedded directly in `index.html` for immediate offline availability; the archives are preserved for audit and are not a runtime dependency.
- **111 records tagged PYQ**. A PYQ tag is not the same as a complete paper.
- **226 structured detailed explanations** across eight libraries: 52 History, 83 Polity, 20 English, 11 Arithmetic, 20 Meghalaya GK, 12 General Studies, 15 GST / Inspector of Taxes and 13 Current Affairs. This is **16.0% of the active bank**; 1,187 active IDs still need structured library explanations. The Meghalaya GK library explains 20 of 102 active regional questions (19.6%); 82 remain. The Arithmetic library adds worked solutions for 11 of 197 active questions (5.6%); 186 remain. Coverage is audited by ID in `audit/explanation-coverage-2026-11-06.json`.
- **Study Notes:** 15 subject collections and 40 revision chapters (including 4 newly integrated collections from the 6 November uploaded-note analysis).
- **MPSC Secretariat LDA May 2025 recruitment-cycle Series I:** all 150 questions transcribed and independently explained. 147 are scoreable; Q27, Q141 and Q148 are explicitly unscored because the printed options do not support a defensible unique answer. The official final answer key dated 17 December 2025 is preserved separately; Q133 retains the documented independent-answer (D) versus official-key (C) discrepancy.

## Evidence-led exam preparation

### MPSC Inspector of Taxes

An official MPSC question booklet for **Inspector of Tax, Series III** confirms that the examination for the April 2017 recruitment was held on **27 February 2021**. The complete booklet contains **150 questions for 300 marks in 2½ hours**, with no negative marking stated: Part A General English (50 questions / 100 marks), Part B General Knowledge & Aptitude (50 / 100) and Part C Mathematics (50 / 100). Each question carries 2 marks. The booklet is linked below.

Observed English format in this one paper: 10 error-identification questions, 10 idioms/phrases, 10 word-meaning/synonym questions, 10 antonyms and 10 fill-in-the-blanks. Part B is split by printed numbering into 25 General Knowledge questions (51–75) and 25 Aptitude questions (76–100). Mathematics contains 50 quantitative problems, including speed/distance, ages and averages, simple/compound interest, number properties and series, mensuration, percentages, ratios, profit/loss, partnership and work/rate problems. These are **within-paper observations**, not recurring multi-year frequencies.

The MPSC syllabus index reviewed on 4 November 2026 does not list a current post-specific Inspector of Taxes syllabus. No verified final answer key for the 2021 booklet was located in this review, so the hub does not attach unverified answer indices to it. The paper is one historical sample from the 2017 recruitment cycle, not a promise of the next pattern. Use the 50/50/50 structure as a historical timed-practice benchmark only; match future preparation to the next official advertisement and syllabus. GST, tax administration, constitutional finance and public audit remain useful role-related study, but the 2021 paper does not contain a separate technical GST section.

### DSC East Khasi Hills LDA-cum-Typist

Official district notices for the 2025–26 cycle record a written examination on 8 November 2025, a typing speed test on 9 December 2025 and a Khasi local-language paper on 17 January 2026. These notices confirm the stages, not a complete marks/section blueprint for a future cycle. Keep this track separate from the MPSC Secretariat LDA paper.

Preparation coverage: English, arithmetic, general awareness with Meghalaya focus, reasoning, computer basics, typing speed/accuracy and Khasi language where required by the next district notification.

### MPSC Secretariat LDA — May 2025 recruitment cycle

The Series I written paper was held on 13 September 2025. Its verified structure is 150 questions, 300 marks and 150 minutes: 75 General English plus 75 General Awareness & Aptitude. The hub now contains the complete 150-question transcription in `pyq-papers/lda-secretariat-2025-series-i.json`, with all printed sections, directions, passages, underlined targets and four options preserved. All 150 items have independently written explanations. Of these, 147 are scoreable; Q27, Q141 and Q148 are explicitly unscored because the printed options do not support a defensible unique answer. The official MPSC Series I key is stored separately. Q133 has an independent answer of D while the official key records C; the discrepancy is displayed and the official key is not silently substituted for the independent scoring answer.

The paper is available as a complete timed PYQ: 150 minutes, 2 marks per question, 300 original marks and no negative marking. The score card excludes the three unscored items from scoreable marks and reports them separately. The paper is an official historical PYQ transcription; it is not part of the original-practice question count.

Editorial classification of the 75 English questions remains: 4 reading-comprehension, 6 idiom/phrase, 5 one-word substitution, 10 synonym/antonym, 5 direct/indirect speech, 10 grammar/sentence correction, 5 rearrangement, 5 cloze, 17 contextual vocabulary, 1 infinitive/purpose and 7 vocabulary/usage items. The official key does not rate difficulty; this is an editorial format count, not an official topic-weightage claim.

## Question-bank composition (not exam-frequency data)

| Subject | Active records |
|---|---:|
| Arithmetic | 197 |
| English | 189 |
| Polity | 133 |
| Meghalaya GK | 102 |
| Science | 95 |
| Economy | 90 |
| Current Affairs | 64 |
| Geography | 93 |
| Aptitude | 32 |
| Environment | 69 |
| Officer Technical | 17 |
| GST / Inspector of Taxes | 100 |
| Reasoning | 60 |
| General Science | 11 |
| Computer | 63 |
| History | 93 |
| Static GK | 3 |
| Art & Culture | 1 |
| International Organisations | 1 |
| Books & Authors | 1 |

These figures describe hub content, not official exam weightage or predicted question frequency.

## GKToday and specialist source strategy

GKToday (gktoday.in) is used as a recurring discovery and reference source across the full static General Studies range: Indian history, culture, geography, polity and Constitution, economy, science and technology, environment, international organisations, books/authors and related GK topics. Questions and explanations are written in original wording; protected question-bank wording and explanations are not copied.

High-stakes legal, constitutional, treaty, standards and time-sensitive facts are cross-checked against primary official sources. Meghalaya facts prioritise Meghalaya Government, MPSC and district-administration sources. English uses standard grammar/textbook references; arithmetic and reasoning use worked solutions; GST uses the CGST/IGST Acts, rules, CBIC and GST Portal guidance; computer and technical topics use specialist references.

## Detailed explanations and learning tools

The structured libraries are:

- `explanations/history.json`
- `explanations/polity.json`
- `explanations/english.json`
- `explanations/arithmetic.json`
- `explanations/meghalaya-gk.json`
- `explanations/general-studies.json`
- `explanations/gst.json`
- `explanations/current-affairs.json`

Practice answers and mock review now show multiple references where available. Topic selection and revision tracking are separate: selecting a topic filters the practice bank to that topic, while the separate Revised checkbox tracks study progress. The existing `mpscV4` progress, bookmarks, notes and study logs remain preserved.

The hub includes topic-wise practice, timed mocks, post-test explanations, progress analytics, wrong-question review and study notes. The 175-question mixed simulation is hub-created practice, not an official examination pattern.

## Arithmetic explanation update — 5 November 2026

The new `explanations/arithmetic.json` library provides formula-first teaching for active question IDs 3004, 4001, 4002, 4003, 4005, 4020 and 5021–5025. Each entry includes a formula, worked steps, a reverse/check calculation, common error warnings and NCERT/CBSE reference links. The existing short answer explanations and question options were preserved. The arithmetic bank contains 161 questions; 11 now have structured detailed explanations and 150 remain.

## Meghalaya GK explanation update — 6 November 2026

The new `explanations/meghalaya-gk.json` library adds 20 source-checked teaching explanations for active IDs 11, 12, 14, 15, 17, 18, 127, 128, 183, 186, 188, 189, 195, 3003, 4006, 4008, 4010, 5004, 5089 and 5090. Topics include State formation, district headquarters, the Sixth Schedule, living root bridges, indigenous communities, Wangala, Khasi matriliny, Nartiang heritage, Nokrek Biosphere Reserve, language classification, Nohsngithiang Falls and Mawsynram rainfall. The library distinguishes autonomous-state status (2 April 1970) from full statehood (21 January 1972), and explains the official meteorological caveat attached to Mawsynram rainfall rankings. Source references prioritise Meghalaya Government, district administrations, the Legislative Department, Meghalaya Biodiversity Board, Meghalaya Tourism, UNESCO and academic research. The active Meghalaya GK bank contains 69 questions; 20 have structured explanations and 49 remain.

## Dated current affairs

The 3 November 2026 feed contains six dated items: Exercise Tiger Triumph, India–Sri Lanka Coast Guard cooperation, the NITI Aayog India S&T Scoreboard (including Meghalaya's State/UT profile context; no unverified state-level numerical ranking is claimed), TRAI's Third Amendment Regulations, the Indian Navy rescue of Azini and COP31 in Antalya. See [current-affairs/2026-11-03.json](current-affairs/2026-11-03.json). All current-affairs questions are labelled practice, not PYQ.

## Official source links

- [MPSC official website](https://mpsc.meghalaya.gov.in/)
- [MPSC syllabus](https://mpsc.meghalaya.gov.in/syllabus.html)
- [MPSC previous-year questions](https://mpsc.meghalaya.gov.in/pyq.html)
- [Official Inspector of Tax question booklet — Series III, 27 February 2021](https://mpsc.meghalaya.gov.in/misc/27022021IOT21.pdf)
- [MPSC answer keys](https://mpsc.meghalaya.gov.in/anskey.html)
- [East Khasi Hills DSC written-exam notice](https://eastkhasihills.gov.in/notice/notice-written-examination-for-the-post-of-lda-cum-typist-advertisement-no-dsc-127-dsc-ekh-advt-2024-64-dated-2nd-september-2025/)
- [Constitution of India — Legislative Department](https://www.legislative.gov.in/static/uploads/2025/08/b9a933fb88c0a5afba254256bc55a3f0.pdf)
- [CBIC GST Acts and rules](https://cbic-gst.gov.in/)
- [GST Portal](https://www.gst.gov.in/)
- [GKToday GK questions and topic reference](https://www.gktoday.in/gk-questions/)
- [GKToday vocabulary for competitive exams](https://www.gktoday.in/vocabulary-for-competitive-exams/)
- [British Council reported speech](https://learnenglish.britishcouncil.org/free-resources/grammar/b1-b2/reported-speech-statements)
- [British Council active and passive voice](https://learnenglish.britishcouncil.org/free-resources/grammar/english-grammar-reference/active-passive-voice)
- [British Council articles: a, an and the](https://learnenglish.britishcouncil.org/free-resources/grammar/a1-a2-grammar/articles-a-an-the)
- [NCERT Mathematics textbooks](https://ncert.nic.in/textbook.php)
- [CBSE Applied Mathematics, Class XI — Student Support Material](https://cbseacademic.nic.in/web_material/Manuals/Applied_Mathemathics.pdf)
- [CBSE Financial Markets Management handbook](https://cbseacademic.nic.in/web_material/Manuals/FMM-XII_Jan22.pdf)
- [CAG constitutional provisions](https://www.cag.gov.in/en/pages/single/2)
- [Election Commission of India](https://www.eci.gov.in/about-eci/)
- [Finance Commission constitutional provisions](https://fincomindia.nic.in/constitutional-provisions)

## Quality rules

- Preserve official PYQ wording, option order, printed numbering and official answer-key mapping.
- Label original questions as practice, never as PYQs.
- Do not infer exam frequency from the size of question-bank categories.
- Do not enable exact-paper mode until the complete paper, options and official key are verified.
- Preserve the `mpscV4` local progress key, bookmarks, notes and study logs.
- Validate question IDs, four-option structure, answer indices, explanation coverage, loader paths, JSON, JavaScript and service-worker cache.


## Uploaded Study Notes integration — 6 November 2026

Four user-supplied study-note archives were analysed: 56 PDFs (267 pages) and 10 geography map images. Their content has been rewritten into the existing Study Notes library as four new subject collections with 27 revision chapters: expanded Environment & Ecology, Indian & World Geography, Indian History, and Indian Polity & Constitution. The original third-party PDFs and watermarked map images are not republished in the repository; the site contains original concise teaching notes and official reference links. The additions preserve existing browser progress, bookmarks, personal notes and study logs.

The analysis corrected the Cabinet Mission provincial grouping (Group B: Punjab, NWFP and Sind; Group C: Bengal and Assam), expanded IMD heat-wave criteria beyond absolute temperature thresholds, qualified time-sensitive biosphere-reserve and E20 facts, and flagged dynamic PVTG, protected-area, carbon-market and PFAS information for current official verification. See `audit/study-notes-upload-2026-11-06.json` for the source inventory, editorial corrections and references.


## Cross-subject question expansion — 14 November 2026

Added 12 original, source-linked practice questions across Arithmetic, English, Meghalaya GK, Polity, History, Geography, Science, Economy, Environment, Reasoning, Computer and GST / Inspector of Taxes. The batch is loaded by the practice-bank loader and precached by the service worker. All 12 are explicitly labelled original practice, not official PYQs. Explanations include the key reasoning or statutory distinction; legal and policy questions must always be read with the latest official text. See `question-batches/2026-11-14-subject-expansion.json`.


## Original practice expansion — 16 November 2026

Added **33 original, source-linked questions** (IDs 7228–7260) across GST / Inspector of Taxes, Meghalaya GK, Polity, History, Geography, Environment, Economy, Computer and English. The statutory GST items were checked against the consolidated India Code CGST Act published 11 June 2026; constitutional items were checked against the Legislative Department edition dated 10 September 2026. All items are labelled Original Practice, not PYQ. The batch is loaded by the application and precached by the service worker. See [question-batches/2026-11-16-original-practice.json](question-batches/2026-11-16-original-practice.json), [audit/dedup-index-2026-11-16.json](audit/dedup-index-2026-11-16.json) and [audit/dedup-audit-2026-11-16.json](audit/dedup-audit-2026-11-16.json).

## Original practice expansion and ramp-up — 20 November 2026

The 20 November batch adds **70 newly authored Original Practice questions** (IDs 9101–9170) across 13 subject areas. Eighty-one candidate concepts/stems were screened; 11 were rejected for exact, near-semantic, same-skill or coupled-concept overlap. The retained 70 passed schema, answer, explanation, source and full-bank deduplication checks and were merged in PR [#108](https://github.com/pynshaishangoi/MPSC/pull/108). The batch is archived in `question-batches/2026-11-20-original-practice.json` and all 70 records are embedded in the canonical offline-first `Q` array.

The pre-draft comparison included 973 active questions, 451 mirrored archive records, all 18 official PYQ transcription files (2,433 records), and the 139-record partial Labour Inspector file verified as an exact subset of the complete paper. No official PYQ text or private uploaded source material was published. A follow-up source review corrected three mismatched NCERT subject references (questions 9164–9166) and clarified the Class XII Ecosystem source label (question 9167); stems and answers were unchanged.

The revised ramp started at **50 questions per day**. The 19 November run passed 50/50 and merged, raising the target to 70. On 20 November, 70/70 passed and merged, so the next target is **90**. The active bank contains 1,043 unique questions; **8,957** remain to reach 10,000. The original 20 November content commit's GitHub Actions validation and GitHub Pages build/deploy workflows succeeded. The follow-up source-correction commit passed validation, but its Pages deployment and the live build marker have not been independently confirmed, so live deployment remains unverified.


## 21 November 2026 — 54 additional original practice questions

The 21 November batch was merged in [PR #112](https://github.com/pynshaishangoi/MPSC/pull/112) at commit `8f05820b99000d740d0bd7f28db7ba3f0f092f36`. Repository validation and the GitHub Pages build/deployment workflow both succeeded. The 21 November run used a target of 90. Sixty candidates were drafted; 54 passed validation and the full-bank duplicate review, while six were rejected for exact or semantic overlap. The accepted batch covers Meghalaya GK, History, GST/Inspector of Taxes, Polity, Economy, Geography, Science, Environment, Computer, Arithmetic, Reasoning and English. All 54 are labelled Original Practice and are not official PYQs.

The canonical bank now contains 1,097 embedded questions. The matching archive is question-batches/2026-11-21-original-practice.json. The 19 archive files contain 505 mirrored records; archives remain preserved but are not required for runtime question visibility. The full comparison covered 1,043 active questions and 2,572 official-PYQ transcription records (including the 139-record partial file, which is an exact subset); the 451 prior archive records were treated as mirrors rather than double-counted. Five near-semantic candidates and one within-batch near pair were rejected; the accepted batch has zero unresolved collisions.

Because 54 of 90 target questions passed (60%), the next daily target remains 90. The new canonical build marker is 2026-11-21-original-practice-54. GitHub Pages deployment will remain unverified until the live site is fetched and shown to serve that marker.

## 22 November 2026 — 90 additional original practice questions

The 22 November batch adds **90 newly authored Original Practice questions** (IDs 9225–9314), merged in [PR #115](https://github.com/pynshaishangoi/MPSC/pull/115) at content commit `2347226f2f5e91ec481ae05a95ebc3b8d9140893`. The run initially drafted 102 candidates; post-merge semantic review identified three overlaps (two within-batch and one cross-bank), bringing the total to 105 drafted candidates and 15 rejected/replaced candidates while retaining 90 accepted questions. The post-merge review identified three overlaps and one stale district-count source; all four question corrections were merged in [PR #117](https://github.com/pynshaishangoi/MPSC/pull/117) at commit `745db9ff1200e788f4ef169e54e242f6b99af1c4`. The corrected 90-question batch now passes the quality, source, deduplication and repository gates. They are tagged for MPSC Inspector of Taxes, DSC East Khasi Hills LDA-cum-Typist and MPSC Secretariat LDA, and are explicitly labelled Original Practice, never PYQ.

Subject coverage: Meghalaya GK 6, Polity 10, English 8, Arithmetic 5, Economy 8, History 10, Geography 9, Science 9, Environment 7, Computer 7, Reasoning 3, GST / Inspector of Taxes 6 and Current Affairs 2. The full scan compared 1,097 active questions, all 19 official/partial PYQ files (2,572 records, including the 139-record partial Labour Inspector subset) and 19 pre-existing archive files (505 mirrored records). After merge, the canonical bank contains **1,187 unique questions** and 20 archive files contain 595 mirrored records. Archives remain audit mirrors, not a runtime source of truth.

The accepted batch has **zero exact stem collisions, zero stem-plus-option collisions, zero within-batch near-duplicate pairs and zero unresolved semantic collisions**. Six option-only fingerprint hits were manually reviewed and confirmed non-duplicates: two active-bank option-set matches (a divisibility item and a gerund-after-preposition item), one negative-sign normalization artifact, and three generic 10–13 option sets. Fifteen candidates were rejected/replaced, including three same-skill or same-learning-objective overlaps identified in post-merge review; the rejection log and historical duplicate clusters are kept separately in `audit/dedup-audit-2026-11-22.json` and `audit/dedup-index-2026-11-22.json`. The same 90 accepted records are embedded in `index.html`, the dashboard count is derived from `Q.length`, and the service-worker cache was advanced to `mpsc-smart-study-v5-58-20261122`.

GST questions were checked against CGST Act Sections 16(4), 17(5)(a), 17(5)(c), 17(5)(h), 18(1)(a) and 56, alongside the November 2026 commencement review. The Finance Act 2026 changes to Sections 15, 34 and 54 effective 1 November 2026 do not change the specific provisions tested. Meghalaya regional facts were rechecked against the current Government of Meghalaya district directory and the Eastern West Khasi Hills district portal. The older CEO profile's 11-district figure is stale; the current State directory lists 12 districts. NEFT and RTGS questions use current RBI FAQs. Repository validation passed in [GitHub Actions run #44985252764](https://github.com/pynshaishangoi/MPSC/actions/runs/44985252764).

The 21 November run achieved 54/90 (60%), so the target stayed at 90. The 22 November batch achieved 90/90 and merged in [PR #115](https://github.com/pynshaishangoi/MPSC/pull/115). A post-merge review found three same-skill or same-learning-objective overlaps and one stale district-count source; all four question records were corrected in [PR #117](https://github.com/pynshaishangoi/MPSC/pull/117), merged at commit `745db9ff1200e788f4ef169e54e242f6b99af1c4`. Correction validation passed in [run #44986400869](https://github.com/pynshaishangoi/MPSC/actions/runs/44986400869), and main-branch validation passed in [run #44986428297](https://github.com/pynshaishangoi/MPSC/actions/runs/44986428297). The GitHub Pages build/deployment workflow succeeded in [run #44986428168](https://github.com/pynshaishangoi/MPSC/actions/runs/44986428168), but the live URL could not be fetched to confirm build marker `2026-11-22-original-practice-90`; live deployment remains **unverified**. All correction gates passed, so the next daily target is **110**. Cumulative additions since the ramp began remain 306; 8,813 more unique questions are needed to reach 10,000. No private uploaded PDFs, personal data, private correspondence or copyrighted PYQ question-bank text were published.


## Meghalaya job advertisements and 3 December current affairs — 2026-12-03

The site now has a dedicated **Jobs** tab and a dated current-affairs feed, based on primary official sources checked on 3 December 2026.

- MPSC Advertisement No. 01/2026–2027: 20 vacancies across five post categories; applications close 12 December 2026 at 17:00.
- MPSC Advertisement No. 02/2026–2027: 18 Stenographer Grade III vacancies; graduate in any discipline plus 80 WPM shorthand; applications close 26 December 2026 at 17:00.
- MATI Grade IV: the 1 December corrigendum says the online portal will be made operational shortly and revised application dates will be notified separately. It is not labelled as currently open.
- The 3 December current-affairs feed covers the MPSC notices, MATI corrigendum, MoSPI's Q2 FY 2026–27 GDP estimate and RBI's draft wilful-defaulter directions.
- Eight new question records (IDs 9543–9550) are embedded in the canonical question bank and mirrored in `question-batches/2026-12-03-current-affairs.json`. They are Original Practice, not PYQs.
- Eight detailed explanations are added to `explanations/current-affairs.json`; the Study Notes library gains a dated Meghalaya recruitment and national current-affairs collection.

Primary references: [MPSC Advertisement No. 01/2026–2027](https://mpsc.meghalaya.gov.in/advt/Advt12Nov2026.pdf), [MPSC Advertisement No. 02/2026–2027](https://mpsc.meghalaya.gov.in/advt/Advt26Nov2026.pdf), [MATI corrigendum](https://meghalaya.gov.in/announce/content/52444), [MoSPI Q2 GDP note](https://mospi.gov.in/uploads/latestreleasesfiles/1796035596614-Press%20Note%20on%20GDP%20Estimates%20for%20Q2%202026-27.pdf), and [RBI draft-directions release](https://rbi.org.in/scripts/BS_PressReleaseDisplay.aspx?prid=64107).

The service-worker cache version is advanced to `mpsc-smart-study-v5-62-20261203` and includes the new dated JSON resources.


## Meghalaya Monthly Current Affairs — September 2026

Added a dedicated September 2026 monthly module to the Current Affairs tab, with structured archive data, official-source links, quick-revision figures and **15 new original practice questions (IDs 9551–9565)**. The quiz is embedded separately in the monthly Current Affairs module and archived in `current-affairs/2026-09.json`; it does not alter the audited canonical question-bank totals or PYQ counts. Each answer displays immediate feedback, an explanation and its official source. These are Original Practice, not official PYQs.

The archive covers:
- Tracing the Roots, including the 8 September clarification that the 75-person research pool was indicative and did not mean all 75 would travel abroad.
- Ganol and Umiew catchment-protection MoUs and the September FOCUS Plus instalment.
- The Vice-President's five foundation-stone projects totalling ₹1,010.95 crore, with item-wise costs and purposes.
- North East Zone Inter-State Badminton Championship, Meghalaya sports policy facts and the Western Range Police T20 winner.
- Shillong Technology Park Phase II, Malki Market, Ri-Bhoi banana-fibre CFC, SPARK, health infrastructure and local development grants.

Editorial safeguards: the archive distinguishes foundation stones from completed facilities and targets from achieved outcomes. It also flags the official CMSDF/CMSG release's internal count discrepancy (headline: 62 sanctions; listed subcategories: 54 + 10) instead of silently reconciling it. The Ri-Bhoi CFC is described as not yet formally open as of its 21 September release.

Primary references: [Tracing the Roots launch](https://www.meghalaya.gov.in/meghalaya/index.php/press/content/51680), [8 September clarification](https://www.meghalaya.gov.in/meghalaya/index.php/press/content/51734), [Vice-President's five projects](https://meghalaya.gov.in/meghalaya/sites/default/files/press_release/Press_Release_DIPR_170.pdf), [FOCUS Plus and catchment MoUs](https://meghalaya.gov.in/press/content/51866), [Sports & Youth Affairs release](https://www.meghalaya.gov.in/press/content/51827), [Shillong Technology Park Phase II](https://meghalaya.gov.in/meghalaya/index.php/press/content/51872).

The service-worker cache is advanced to `mpsc-smart-study-v5-64-20261211` and precaches the September monthly archive.

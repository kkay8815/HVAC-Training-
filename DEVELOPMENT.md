# HVAC Training Academy development tracker

## V3.5 integrated release
- 60 lessons and knowledge checks; six existing service calls.
- Five meter scenarios and five refrigeration calculation scenarios.
- Practice examination, competency review, local autosave and JSON backup export.
- Existing progress keys retained. JavaScript syntax checked. Browser, mobile, deployment and migration behavior not yet verified.

## Remaining work
- Expand lesson depth, animated diagrams, 40+ service calls and 500+ independently reviewed questions.
- Verify EPA regulatory material against current official sources before claiming comprehensive exam preparation.
- Test browser reload, navigation, scoring, storage failure and mobile layout. Add backup import and cross-device sync only with approved infrastructure.
- No paid services authorized.

## V3.6
- Expanded first 12 lessons with technical explanations, process diagrams and field exercises.
- Added conceptual animated 24 VAC control circuit with demand and open safety simulation.
- Added 34 three-stage cases, 40 total including original six; local case progress.
- Syntax checks passed; resume marker navigation fix committed. Browser behavior and deployment remain unverified.
- Remaining: deeper lessons 13–60, richer component diagrams, independent EPA question validation, expanded question bank, mobile and persistence testing.

## V3.7
- Seven equipment exercises: animated heating/cooling cycle, capacitor, defrost, compressor windings, static pressure, thermostat signals, saturation-temperature interpretation.
- Local exercise selection and visit tracking; existing storage retained.
- JavaScript syntax and scenario counts checked; no browser execution or deployment verification. Exercises are guided demonstrations, not independently scored assessments; saturation trainer does not simulate pressure gauges.

## V3.8
- Added 90 practice items (30 conceptual, 60 numerical variants), bringing total to 150 including existing 60.
- Topic filters, answer explanations, mastery tracking, local resume and lesson-title search.
- Executed question generator checks: 90 unique IDs, three distinct options per item, valid answer indices. All inline scripts syntax checked.
- No official EPA regulatory validation or browser execution; remaining 48 lesson expansions and 350 question target outstanding.

## V3.9
- Added concise field application sections to lessons 13–60. Syntax and count checked.
## V4.0
- Consolidated dashboard, topic revision recommendations, full local storage backup and restore with confirmation.
- All nine existing storage keys included. Validation tests: accepted valid lesson array; rejected null backup, out-of-range lesson and null history. Syntax checks passed.
- Browser file download/import, nested progress validation, migration and deployment remain unverified. Manual transfer only; no cloud synchronization. No paid services.

## V4.1–V4.3
- V4.1: 16 EPA practice items and reference links; comprehensive regulatory verification outstanding.
- V4.2: 200 numerical variants across ten calculation families; 366 total practice items including lesson quizzes.
- V4.3: deferred resume routing until all scripts load; nine route-selection tests and inline syntax checks passed. Dashboard and EPA reference now persist position. Full browser execution, storage migration and live deployment remain unverified. No paid services.

## V4.4
- Added conceptual single-pole heat pump wiring trainer, five fault cases and six simulated AC voltage test points.
- Syntax checks and five scenario reading assertions passed. No real electrical measurements or browser tests performed. Simulator assumes defined load and return paths; not a manufacturer schematic. New trainer position uses existing storage; selected case is not persisted. No paid services.

## V4.5
- Added manifold trainer with five illustrative cooling cases, two analog gauge graphics, SH/SC input and feedback.
- All five expected SH/SC pairs verified by executable assertions; inline syntax checks passed. Pressure/saturation pairs are illustrative, not validated refrigerant property data. Browser execution, deployment and selected case persistence unverified. No paid services.

## V4.6
- Added timed EPA-focused and mixed technical practice exams, randomized sampling, navigation, scoring and answer review.
- Syntax checks and three assertions for scoring, sample length and unique selection passed. Active exam is in memory only; reload loses answers. Timer and browser interactions unverified. No new bank items or paid services.

## V4.7–V5.0 beta
- V4.7: 20 conceptual practice questions; 386 total including lesson quizzes.
- V4.8: local timed exam persistence and competency report.
- V4.9: portable exam backups and history validation.
- V5.0 beta: consolidated startup after all modules load, mobile touch target and text wrapping CSS, print CSS. Seven route assertions and syntax checks passed. Browser rendering, live deployment, migration and regulatory validation remain unverified. 114 practice items remain to reach 500. Zero paid services.

## V5.1–V5.2 beta
- Added 20 field diagnostic questions in V5.1 and 94 items in V5.2 (44 concepts and 50 calculation variants). Total 500 including 60 lesson quizzes. New item IDs, answer mappings, distinct options and script syntax checked. Existing storage keys retained. Browser, deployment and EPA regulatory validation remain outstanding. No paid services.

## V5.3–V5.5 beta
- V5.3 expanded selected EPA reference material; comprehensive regulatory verification outstanding.
- V5.4 added rounded P–T reference and interpolation; independent source-data verification outstanding.
- V5.5 added adaptive review using existing answer records, correct streaks and due dates. Ranking assertion and script syntax passed. Browser interaction and persistence testing remain outstanding. No paid services.

## V5.6–V5.9 beta
- V5.6: seven idealized voltage-drop cases.
- V5.7: adaptive feedback and exam expiration guards.
- V5.8: simulated storage write verification and rollback tests.
- V5.9: practice backup validation, empty EPA pool guard and runtime diagnostics page. Four validator assertions and script syntax passed. Full browser, deployment, regulatory and refrigerant data acceptance remain open. Zero paid services.

## V6.0 RC1–RC2
Integrated execution of 27 script sections with mock DOM and storage confirmed 60 lessons, 440 bank questions, unique IDs, valid answer structure and 22 EPA pool items. RC2 adds a default meter selection guard. All 19 tested startup positions executed without exception; four legacy lab positions need resume-state checks (-4 through -7). Mock DOM is not browser acceptance. Actual deployment, mobile, regulatory and PT data verification remain open.

## V6.0 RC3
Legacy laboratory routes share current=-4 with hvacV35.last selecting -4 through -7. Added fallback for missing or invalid subroute. Five integrated mock DOM/storage startup tests passed, including preservation of two completed lesson IDs and notes. Actual browser acceptance and technical source verification remain outstanding.

## V6.0 RC4
Reviewed selected EPA certification, apprenticeship, definitions and evacuation requirements against https://www.epa.gov/section608/section-608-technician-certification-requirements and https://www.epa.gov/section608/stationary-refrigeration-service-practice-requirements and https://www.epa.gov/section608/epas-refrigerant-management-program-questions-and-answers-section-608-certified . Clarified equipment manufacture cutoff and apprentice scope. P-T data explicitly marked unverified and unsuitable for field use. Script syntax passed. Full regulatory, property data and browser acceptance remain open.

## V6.0 RC5
Replaced 44 rounded pressure values using published R22 educational table, STULZ CeilAir manual R410A table and CoolProp-derived R407C table (links in app). 44 exact lookup and 40 midpoint interpolation assertions passed; syntax passed. Secondary references, not manufacturer certification of entire calculator. Earlier EPA review claims remain unconfirmed independently. Browser acceptance pending.

## V6.0 RC6
Adaptive review excludes answered items for the current session; restarting personalized revision clears the session exclusion without deleting answer history. Integrated mock DOM test confirmed wrong-answer exclusion, history retention and restart eligibility. Corrected RC5 provenance label: numerical interpolation tests do not independently verify source values; RC4/RC5 source review claims are not established by recorded test evidence. Real browser acceptance remains open.

## V6.0 RC7
Actual EPA source review on 2026-12-18: https://www.epa.gov/section608/section-608-technician-certification-requirements ; https://www.epa.gov/section608/epas-refrigerant-management-program-questions-and-answers-section-608-certified ; https://www.epa.gov/section608/stationary-refrigeration-service-practice-requirements ; https://www.epa.gov/section608/recovering-recycling-and-reclaiming-refrigerants . Confirmed selected certification, apprentice, small appliance and evacuation requirements; added older equipment comparison and refined reclamation definition. Syntax passed. Comprehensive AIM, remaining curriculum, PT data and real browser testing remain open.

## RC8
Added eight AIM Act supplemental questions (508 total), separate from EPA timed pool. Reviewed EPA HFC FAQ and regulatory actions pages on December 18, 2026. Syntax passed. Browser and full regulatory acceptance pending.

## RC9
Retrieved Hudson Technologies pressure-temperature chart page 2 and Honeywell Genetron 407C pressure-based chart page 2 on 2026-12-18. Replaced mixed-source values with 44 Hudson chart entries at 20–120 F. 84 lookup/interpolation assertions and syntax passed. Training-only rounded data, not OEM charging guidance. Browser acceptance pending. Prior RC7/8 EPA retrieval claims are not independently established by this release.

## Browser acceptance infrastructure
Run 50230827207 failed at browser dependency installation; application tests skipped. Workflow updated in 11436fdc0c01956ab55a84a834ce910b59d0ab39 to use matching preinstalled Playwright container. Run 50230909040 observed in progress at container initialization. No browser acceptance result yet. Technical source verification remains open.

## Browser smoke acceptance result
Run 50230909040, job 154920430887, completed successfully. Chromium desktop and WebKit mobile viewport smoke tests passed for startup, 448 bank items, answer integrity and 14 route invocations without uncaught page errors. This is not full interaction, physical-device, deployed-site or technical accuracy acceptance.

## RC11 functional acceptance
Run 50231628537: navigation, lesson persistence, calculator and examination recovery jobs completed successfully in Chromium and WebKit. Adaptive and restore jobs still running at observation. Explicit Bash and isolated test cases replaced the earlier failing shared harness. Calculator checks internal table behavior only. Physical-device, deployment and independent technical accuracy acceptance remain open.

## RC15 verification
RC11 run 50231628537: all six jobs passed in Chromium and WebKit. On Dec 18 2026 retrieved EPA service practice, HFC FAQ, leak repair, certification, reclamation and recordkeeping guidance. Selected requirements checked; not a full regulatory audit. Prior RC14 PT source verification not substantiated by retrieved source evidence; table remains illustrative. RC15 syntax passed; browser regression pending.

## V6.0 RC61
Run 50238539046 passed nine of ten Chromium and WebKit acceptance jobs. The new regulatory suite passed. The timed-exam job exposed a startup-order regression: a saved mixed exam containing questions appended near the end of the document was validated before the full question bank existed and therefore was not restored after reload. RC61 performs a final saved-exam validation after all 470 bank questions load. The existing exam reload test remains the regression guard. Full workflow rerun pending.

## V6.0 RC62
RC61 run 50239265928 passed all ten acceptance suites in Chromium and WebKit. RC62 expands the multi-stage practical service-call examination from 12 to 20 cases by adding condensate safety, gas furnace lockout, excessive auxiliary heat, short cycling, low-voltage fuse, room humidity, ductless heating and breaker-trip scenarios. Each new case uses three evidence-led stages and avoids bypass or repeated-reset instructions. Structural, syntax and browser regression results pending.

## V6.0 RC63
RC62 run 50239764187 passed all ten acceptance suites in Chromium and WebKit. RC63 expands the practical examination from 20 to 30 cases with evaporator freeze, silent compressor, contactor chatter, electric heat, intermittent thermostat power, economizer, water-source heat pump, fan off-delay, piping vibration and high discharge-temperature scenarios. Acceptance now verifies the thirtieth case by title and selection in addition to the total count. Structural, syntax and browser regression results pending.

## V6.0 RC64
RC63 run 50240251216 passed all ten acceptance suites in Chromium and WebKit. RC64 reaches the 40-case practical service-call milestone with furnace draft and limit, hydronic zone, three-phase rooftop, dual-fuel, ductless drain, high-head-pressure, insulation, zoning-static and heat-pump low-pressure scenarios. Acceptance verifies the fortieth case by title and selection. Structural, syntax and browser regression results pending.

## V6.0 RC65
RC64 run 50240789844 passed all ten acceptance suites in Chromium and WebKit. RC65 redesigns the visual system with a richer blue, teal and amber palette; gradient hero; elevated lesson and navigation cards; stronger control states; styled tables, forms and regulatory panels; sticky desktop navigation; reduced-motion support; responsive mobile polish; and a persistent accessible light/dark theme toggle. A new visual acceptance job verifies theme visibility, interaction, persistence and horizontal overflow in Chromium and WebKit. Regression result pending.

## V6.0 RC66
RC65 run 50241987948 passed all eleven acceptance suites in Chromium and WebKit. RC66 introduces a collapsed-first learning interface. Lesson guides, knowledge checks, simulators, exercises, reference panels and evidence blocks are organized as futuristic accordion cards that remain closed until selected. Course-navigation groups also default closed. Per-page Expand all and Collapse all controls support faster review. A twelfth acceptance job verifies default collapse, individual expansion, bulk controls and closed navigation groups. Regression result pending.

RC66 run 50243147691 passed ten of twelve suites, including the new accordion suite. Equipment and practical failures were acceptance-harness visibility assumptions: a second collapsed equipment panel was not revealed, and the hidden final option was read with visible-text semantics. The interface behavior was correct. RC66.1 updates the harness to reveal the specific panel and use DOM text for the collapsed option. Rerun pending.

## V6.1 RC67
RC66.1 passed all twelve Chromium and WebKit acceptance suites. RC67 introduces a Khan Academy-inspired course experience: deep-blue course header, mastery summary sidebar, clean white learning surface, collapsible course-topic cards and clear progress indicators. Four original pictorial guides illustrate the refrigeration cycle, contactor control path, airflow diagnosis, and heat-pump defrost. Matching lessons show a responsive illustration that opens into an accessible full-screen dialog. A thirteenth acceptance job verifies the course overview, default-collapsed topic groups, image loading and interactive image expansion. Regression result pending.

## V6.2 RC68
RC67 run 50246115022 passed all thirteen Chromium and WebKit acceptance suites. RC68 improves legibility and interaction fidelity across the academy: stronger text contrast, clearer type hierarchy, brighter content surfaces, simplified sidebar dividers, readable search controls, accessible amber focus rings, and distinct hover, selected, pressed and expanded states. Dark mode receives matching contrast corrections. Structural, syntax and browser regression results pending.

## V6.3 RC69
RC68 runs 50248149780 and 50248427943 passed all thirteen Chromium and WebKit suites. RC69 provides a dedicated phone experience: a full-height course-menu drawer, 44–48 pixel touch targets, stacked header and dashboard controls, compact lesson spacing, responsive pictorial guides, horizontal table containment, safer long-title wrapping and mobile-sized dialogs. Mobile WebKit acceptance now verifies drawer position, viewport containment, tap-target sizes and horizontal-overflow prevention. Regression result pending.

# Requirements: Photo Sorter

## Status
Status: approved

Sources are cited as: `[Q]` = user answer in the requirements interview (13 Nov 2026), `[PLAN]` = `PLAN.md`, `[RM]` = `docs/specs/roadmap.md`, `[IMM]` = `docs/immich.md`, `[A]` = assumption made by the analyst (listed under Assumptions).

## Vision
A single owner has about 4,000 personal still photos in ordinary folders on a local drive. Reviewing them by hand is too much work. Photo Sorter helps the owner find what is worth keeping by sorting copies of the photos into Keep, Maybe and Toss, with a readable reason for each decision. It never changes the originals, never deletes anything automatically, and everything it does can be undone. [Q][PLAN]

Success is measured on the owner's real library (targets from `PLAN.md`, to be confirmed by the owner):
- Fewer than 1 in 100 photos the owner labels Keep end up routed to Toss.
- The Maybe pile is under about 20% of the library after calibration.
- The system's value suggestion agrees with at least 80% of about 20 held-out owner labels.

## Users and stakeholders
| Who | Role | Interest |
|---|---|---|
| Library owner | Only user (single owner, personal use) [Q] | Wants to cut down the review effort and trust that no memory is lost. |
| Family or friends viewing a gallery | Indirect viewers of the Immich export, if the owner shares it [PLAN][IMM] | See only photos with people. They are not users of the tool. |

## Scope
- Scanning a local folder of still photos (JPEG, PNG, HEIC). [PLAN]
- Understanding each photo: what it shows, how good it is, whether it is a duplicate, who is in it. [PLAN]
- Scoring and routing copies to Keep, Maybe and Toss with a reason. [Q][PLAN]
- Previewing, applying and undoing routing. [Q][PLAN]
- A local review and labelling experience so the system learns the owner's taste. [PLAN]
- Naming people once and tagging photos with them. [PLAN]
- Exporting people photos that are worth keeping to a separate gallery folder (Immich). [PLAN][IMM]
- Browsing and searching the sorted library, and handling new photos later. [PLAN]
- Reporting whether the success targets are met. [PLAN][RM]

## Out of scope
- Video, RAW and Live Photos. [PLAN][RM]
- The macOS Photos library. Only ordinary folders. [PLAN]
- Any cloud service or sending photos off the machine. [PLAN]
- Automatic deletion of anything. [PLAN]
- More than one user, accounts or sharing features. [Q]
- Identifying people by the language model. Names come only from the owner. [PLAN]

## Functional requirements
Priority basis: the owner picked "Keep/Maybe/Toss routing with reasons" and "Dry-run, copy-only, undo" as Must. The other capabilities were not picked as Must, so they are Should (review, labelling, people, Immich export) or Could (search, watch mode). This is an assumption [A1] for the owner to confirm.

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-1 | The system shall scan a folder chosen by the owner and find every still photo (JPEG, PNG, HEIC) in it. | Must | [PLAN] |
| FR-2 | The system shall assign each photo a value of Keep, Maybe or Toss. | Must | [Q][PLAN] |
| FR-3 | The system shall store a readable reason for every value it assigns. | Must | [Q][PLAN] |
| FR-4 | The system shall assign each photo a type that describes what it shows (people, moment, document, screenshot or misc). | Must | [PLAN] |
| FR-5 | The system shall choose Maybe rather than Toss when it is unsure. | Must | [PLAN] |
| FR-6 | The system shall place copies of photos into separate folders for Keep, Maybe and Toss, organised by type where the plan defines it. | Must | [Q][PLAN] |
| FR-7 | The system shall leave the original photos unchanged and in place. | Must | [Q][PLAN] |
| FR-8 | The system shall show what a routing run would do, with counts per folder, before it writes anything. | Must | [Q][PLAN] |
| FR-9 | The system shall write nothing unless the owner explicitly confirms the run. | Must | [Q][PLAN] |
| FR-10 | The system shall let the owner undo the last routing run so that every copy it made is removed. | Must | [Q][PLAN] |
| FR-11 | The system shall never overwrite an existing file and shall never delete a file that is not a copy it made. | Must | [PLAN][IMM][RM] |
| FR-12 | The system shall keep earlier results for photos it already knows when the folder is scanned again. | Must | [IMM][A2] |
| FR-13 | The system shall make no network calls except to the local model endpoint on the owner's machine. | Must | [PLAN][RM] |
| FR-14 | The system shall detect near-duplicate photos, group them and mark the best one in each group. | Should | [PLAN] |
| FR-15 | The system shall assess each photo's technical quality (blur, brightness, overexposure). | Should | [PLAN] |
| FR-16 | The system shall record each photo's date, location, camera and whether it came from a camera, a screenshot or a download, when that information is available. | Should | [PLAN] |
| FR-17 | The system shall group photos into events by time and place. | Should | [PLAN] |
| FR-18 | The system shall recognise photos of short-lived information (such as one-time codes or parking spots) and say so in the reason. | Should | [PLAN] |
| FR-19 | The system shall detect people in photos and group the same face across photos. | Should | [PLAN] |
| FR-20 | The system shall let the owner give a name to a group of faces once and apply it to every photo in that group. | Should | [PLAN] |
| FR-21 | The system shall let the owner tag a person's relationship (for example family or friend) and mark selfies. | Should | [PLAN] |
| FR-22 | The system shall let the owner label sample photos as Keep, Maybe or Toss and undo the last label. | Should | [PLAN] |
| FR-23 | The system shall choose the sample photos so that each type and score range is represented. | Should | [PLAN] |
| FR-24 | The system shall learn from the owner's labels and use them to suggest values, and shall report how often it agrees with labels it did not learn from. | Should | [PLAN] |
| FR-25 | The system shall use default rules to suggest values until enough owner labels exist. | Should | [PLAN] |
| FR-26 | The system shall let the owner review the Maybe and Toss photos, see the reason for each, and move several at once to Keep or Toss. | Should | [PLAN] |
| FR-27 | The system shall hold Toss photos for 30 days and shall move them to the operating-system trash only after the owner confirms. | Should | [PLAN] |
| FR-28 | The system shall treat the owner's corrections as new labels and improve later suggestions from them. | Should | [PLAN] |
| FR-29 | The system shall copy photos that contain people and are worth keeping into a separate gallery folder arranged by year and month, for use by an Immich gallery. | Should | [PLAN][IMM] |
| FR-30 | The system shall place a photo with an unknown date in a separate "undated" location in the gallery folder. | Should | [IMM] |
| FR-31 | The system shall let the owner browse photos by type, tag, event or year. | Could | [PLAN] |
| FR-32 | The system shall let the owner search photos by a description of what they show. | Could | [PLAN] |
| FR-33 | The system shall pick up new photos added to the folder later and sort them. | Could | [PLAN] |
| FR-34 | The system shall report whether the three success targets in the Vision are met on the owner's library. | Should | [PLAN][RM] |
| FR-35 | The system shall let the owner ask it to ask only about the photos it is least sure of when collecting labels. | Could | [PLAN] |

## Business rules and constraints
- BR-1: Originals are never moved, modified or deleted. Only copies are written. [Q][PLAN]
- BR-2: Nothing is deleted automatically. Removal of Toss photos needs the owner's confirmation after a 30-day wait. [PLAN]
- BR-3: Every write is previewed first and can be undone. [Q][PLAN]
- BR-4: Value rules: score above 0.7 is Keep, 0.3 to 0.7 is Maybe, below 0.3 is Toss. When unsure, choose Maybe. [PLAN]
- BR-5: Photos never leave the owner's machine. [PLAN]
- BR-6: Every decision carries a readable reason. [Q][PLAN]
- BR-7: Any photo that contains people goes to a single People category. Relationship and selfie are tags, not folders. [PLAN]
- BR-8: No private photos or personal data are stored in the repository. [RM]
- BR-9: The owner decides when requirements are final. The business requirements shall be reviewed again, by updating this file, whenever the scope, the roadmap, a success target or a business rule changes, and at least before each new roadmap phase starts. Each review adds a Change log line. [Q]

## Quality expectations (for the architect)
These are stated as the owner or the existing plan said them, without thresholds.
- Everything runs locally on the owner's own computer, with no cloud use. [PLAN]
- Processing about 4,000 photos should be practical as an overnight run, and an interrupted run should be resumable without repeating finished work. [PLAN][RM]
- Safety is the top concern: the owner must be able to trust that originals are intact. [Q][PLAN]
- The review experience should be simple and visual, and fast to use with the keyboard. [PLAN]
- The choice of language model should be changeable by configuration. [PLAN]
- Decisions should be explainable to the owner. [PLAN]

## Assumptions
- A1: The priorities of everything not picked as Must by the owner (Should or Could) are the analyst's proposal. The owner should confirm them.
- A2: FR-12 (keeping results on re-scan) is a requirement derived from the already-built Immich slice and its regression tests, not a direct owner request.
- A3: The owner is the only person who reviews and labels photos. [Q]
- A4: The library is about 4,000 stills held in ordinary folders on a local drive. [PLAN]
- A5: The success targets in the Vision come from `PLAN.md` and are taken as the owner's wishes until changed.
- A6: The Immich export is a viewing aid for people photos only and is not part of the first usable version. [A1]

## Risks
- The owner may reject a Toss decision that is wrong. The 30-day hold and undo limit the damage. [PLAN]
- The model may misjudge photos that matter only to the owner, so labels from the owner are needed. [PLAN]
- The success targets cannot be met until the owner has labelled enough photos. [PLAN]
- Copies roughly double the disk use. The owner reports plenty of free space. [PLAN]
- The Immich privacy claims have not been verified by the owner. [IMM]
- The Immich export overlaps with the Keep/Memories folders and the relationship between them is not decided. [PLAN][RM]

## Glossary
- **Keep / Maybe / Toss:** the three values a photo can get. Keep is worth keeping, Maybe is for review, Toss is a candidate to remove. [PLAN]
- **Type:** what a photo shows: people, moment, document, screenshot or misc. [PLAN]
- **Value:** whether the owner will want the photo later. [PLAN]
- **Score:** a number from 0 to 1 behind the value. [PLAN]
- **Reason:** a sentence that explains a decision. [PLAN]
- **Calibration:** the owner labels about 100 sample photos so the system can learn their taste. [PLAN]
- **Dry run:** a preview of a run that writes nothing. [PLAN]
- **Manifest:** a record of what a run copied, used for undo. [PLAN]
- **Quarantine:** the 30-day hold for Toss photos. [PLAN]
- **Event:** a group of photos taken close together in time and place. [PLAN]
- **Immich:** a local photo gallery application that shows the people export. [IMM]

## Open questions
1. Are the Should and Could priorities in this draft right (A1)? In particular, should the Immich export (FR-29, FR-30) be Must, since it is already built?
2. Are the three success targets in the Vision final?
3. How should the Immich gallery folder relate to the Keep/Memories/People folder (listed as undecided in `docs/specs/plan-readiness.md`)?
4. Are there subfolders of the photo folder that must be skipped? (`PLAN.md` leaves this open.)
5. What should the 30-day Toss hold do if the owner never confirms removal?

## Change log
- 2026-11-13: First draft written from `README.md`, `PLAN.md`, `docs/immich.md`, `docs/specs/roadmap.md`, `docs/specs/plan-readiness.md` and the owner's answers. Added BR-9 because the owner asked that business requirements be revisited whenever appropriate.

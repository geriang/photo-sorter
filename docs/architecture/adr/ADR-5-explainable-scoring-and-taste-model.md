# ADR-5: Explainable scoring with a small learned taste model

Status: accepted

## Context
Every decision needs a readable reason (FR-3). The owner will label only about 100 photos. The system must be safe when unsure (FR-5) and must report how well it matches the owner's labels (FR-24, FR-34).

## Options considered
1. **Hand-weighted score first, then logistic regression or a small decision tree on about 100 labels, with the reason built from the features that mattered.**
   - Pros: works with little data; every weight and feature is nameable in a reason; fast; repeatable.
   - Cons: limited accuracy ceiling; features must be designed by hand.
2. **Ask the VLM for a keep/toss verdict directly.**
   - Pros: no feature work.
   - Cons: not explainable in a checkable way; not learnable from labels; slower to change.
3. **Large or gradient-boosted model.**
   - Pros: possibly more accurate.
   - Cons: needs far more labels; weak explanations.

## Decision
Option 1.
- Layer 1: signals (EXIF, blur, duplicates, events, faces, VLM fields) are stored as columns.
- Layer 2: until at least a minimum number of labels exists (set in config), hand weights are used. After that, the model trains on labels, about 20 labels are held out, and the agreement rate is stored with each training run.
- Value zones come from config: above 0.7 Keep, below 0.3 Toss, otherwise Maybe. Low VLM confidence, a failed VLM call or missing signals push a photo to Maybe.
- Each decision stores a reason string made from the top contributing signals, for example "toss: blurry + duplicate of IMG_0412".
- Training is deterministic (fixed seed) so results can be repeated.

## Consequences
- Success measures (NFR-7) can be computed from labels and stored predictions.
- New signals only need a feature and a reason template.
- Photos the owner labelled are never overridden by the model.

## Related
FR-2 to FR-5, FR-14 to FR-18, FR-22 to FR-25, FR-28, FR-34, FR-35; BR-4, BR-6; NFR-7.

# WRRA Custodian Scorecard — Applicant Selection (V1)

> Model: SA Guide-Dogs–style applicant selection.
> Purpose: choose custodians **on merit**, transparently, before any dog is placed.
> Companion: `standards-v1.md` (ownership & custody model), `dog-ledger.csv` (`custodian`).

A **custodian** is an approved home that cares for an association dog (typically a dam, a
raising puppy, or a retired dog) under supervision. Custodians get **feed / vet / training /
cost support** — **never puppies**. This scorecard is filled during a **home visit +
interview** and reviewed by the board.

---

## 1. How scoring works

- Each criterion is scored **0 / 1 / 2**:
  - **0** = absent / fails
  - **1** = partial / developing
  - **2** = fully meets standard
- **Maximum score: 24** (12 criteria × 2).
- **Pass threshold: ≥ 18 / 24** AND **zero red flags** (§3).
- Borderline (15–17): *provisional* with a remediation plan and re-visit; <15 = decline.
- Every score needs a **one-line evidence note** (what the visitor observed).

## 2. Criteria (0–2 each)

| # | Criterion | What "2" looks like | Field evidence |
|---|---|---|---|
| 1 | **Secure, escape-proof property** | Fully fenced, locked gates, no gaps; verified on foot | Photos + measurements |
| 2 | **Appropriate shelter & space** | Weatherproof kennel/indoor access, shade, clean, size-appropriate | Photos |
| 3 | **Time & adult supervision** | A responsible adult home most of the day; no long unstaffed gaps | Interview |
| 4 | **Experience with large/working dogs** | Documented history with Rottweilers / large breeds | References |
| 5 | **Feeding plan & budget** | Written plan; confirms association support understood | Interview |
| 6 | **Vet access & emergency plan** | Registered local vet; transport plan; emergency fund | Vet name + distance |
| 7 | **Temperament fit of household** | Calm home; children/other pets assessed safe | Observation |
| 8 | **Training approach (reward-based)** | Understands/agrees **no punishment training** | Demonstration |
| 9 | **Willingness to accept monthly checks** | Agrees to supervisor + vet visits, unannounced OK | Signed |
| 10 | **No-breeding contract acceptance** | Signs no-breeding / sterilisation-delayed plan | Signed |
| 11 | **Transport availability** | Can move dog to vet/assessment/handover | Confirmed |
| 12 | **Alignment with mission (paper-first, quiet)** | Understands SAPS boundary, no public claims, low hype | Interview |

## 3. Automatic red-flag disqualifiers (any one = decline, regardless of score)

- Prior animal cruelty / neglect conviction or active complaint.
- Property not secure / no control of dog (dangerous escape risk).
- Intends to breed, sell, or use the dog commercially.
- Refuses home visit, monthly checks, or vet access.
- Cannot provide **evidence** of vet access or emergency plan.
- Any punishment-based training stance (choke/prong/shock as default).
- Requests puppies as "payment" or implies SAPS partnership/branding.
- Unwilling to sign the no-breeding / sterilisation-delayed contract.

## 4. Process

1. **Application** (short form: household, property, experience, motivation).
2. **Research file** (as per sponsor protocol discipline — verify, don't assume).
3. **Home visit + interview** — score live, take photos/notes, collect references.
4. **Board review** — pass / provisional / decline, minuted.
5. **Onboarding** — sign custody + no-breeding + monthly-check agreements; assign `dog_id`
   in `dog-ledger.csv` with `custodian` = applicant ID.
6. **Probation** — first 90 days with extra checks; then routine monthly.

## 5. Recordkeeping

- Each custodian gets a **CUST-#### ID**.
- Scoresheet (this card + evidence notes) is filed and dated.
- Re-score on **any** placement change or complaint, and **annually** for active custodians.
- Custodian performance feeds back into `dog-ledger.csv` via `custodian` + `notes`.

---

*V1 draft. Red-flag list is non-exhaustive; board may add with a dated resolution.*

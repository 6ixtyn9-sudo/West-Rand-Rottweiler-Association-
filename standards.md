# WRRA Standards

> Status: **DRAFT for adoption by the NPC board.**
> Scope: **Rottweilers only.** West Rand Rottweiler Association.
> Companion docs: `custodian-scorecard.md`, `dog-ledger.csv`, `litter-log.csv`, `cost-model.md`.
> This pilot standard applies only to WRRA-controlled breeding, custodian homes, rearing and pre-handover supply.

These standards are the operational backbone. They are written to be **auditable**: every
rule maps to a field in `dog-ledger.csv` or `litter-log.csv` so compliance is a query, not
a promise.

---

## 0. Ownership & custody model

1. **The association owns the breeding stock and all puppies** until an *assessed handover*.
2. Approved **custodians** care for dogs in their homes under a
   **scorecard + home visit**, with **monthly** supervisor and vet checks.
3. Custodians receive **feed / vet / training / cost support**. They are **never** paid in
   puppies. **Puppies are not currency.**
4. Every dog has exactly one `custodian` and one `location` recorded at all times in
   `dog-ledger.csv`.

## 1. Lifecycle gates (the accounting spine)

A dog moves through stages. Each gate has an **explicit exit criterion** and is logged.

| Stage | Meaning | Gate / exit criterion | Ledger field |
|---|---|---|---|
| `FOUNDATION` | Breeding stock owned by association | Health panel complete + board acceptance | `stage` |
| `PREGNANT` | Dam confirmed in whelp | Vet confirmation | `stage` |
| `NEONATE` | 0–8 weeks with dam | Survives to 8-week assessment | `stage` |
| `ASSESSED_8WK` | 8-week temperament/health screen | Pass/fail recorded in `litter-log.csv` | `temperament_last` |
| `RAISING` | 8 weeks – 6 months | Monthly supervisor/vet checks | `last_vet_check` |
| `ASSESSED_6MO` | 6-month assessment | Pass/fail + notes | `temperament_last` |
| `PRE_HANDOVER` | 9 months – 3 years receiving-unit intake window | Final vet + temperament + health panel | `stage` |
| `HANDOVER` | Assessed handover to intake pipeline | Signed handover + chip transfer | `status` |
| `FAILED` | Did not meet prospect standard | Recorded reason; enters rehoming pathway | `status` |
| `RETIRED` | Retired from programme | Association first-refusal then SPCA pathway | `retirement_plan` |

**Hard minimums**
- Puppies stay with the **dam a minimum of 10 weeks** before any placement.
- Assessments occur at **8 weeks, 6 months, and pre-handover**.
- Our supply targets the receiving-unit intake window of 9 months – 3 years; we do not push younger.

## 2. Welfare non-negotiables

These are **red lines**. Breach = immediate removal + record.

- **NO docking.** Tails are not docked. (Compliant with current SA animal-welfare
  direction; recorded as policy.)
- **NO punishment-based training.** Only reward/relationship-based methods.
- **Five Freedoms** applied to every dog, every day (see SPCA pathway §6).
- **Monthly** supervisor **and** vet checks for all association-held and custodian-held dogs.
- **Workload red lines** (housing, feeding, health, rest) as captured from Tobie's advisory
  welfare wishlist — recorded in the K9-adviser interview sheet and summarised here once
  signed off.
- **Optional CCTV/livestream** applies **only** to association-housed dogs, and **only** if
  offered and accepted. **Never** imposed inside receiving stations or custodian homes.

## 3. Genetics & breeding rules

- **Health panel for every breeding animal** before first litter:
  hips + elbows (radiograph scored), eyes (clear), breed-relevant DNA health tests.
  Recorded in `health_results`; `next_health_due` scheduled.
- **Pedigree + sire rotation.** No sire used back-to-back on the same dam line without
  board review.
- **Offspring caps per sire** to protect diversity (e.g. a per-year cap, set by the board;
  default proposal: ≤ 3 litters / sire / year pending vet genetics advice).
- **DNA diversity tracked** — sire/dam IDs mandatory in `dog-ledger.csv` and `litter-log.csv`;
  coefficient-of-diversity noted where known.
- **Temperament assessment** required before any dog is used as breeding stock
  (`temperament_last`).

## 4. Sterilisation protocol (evidence-based, NOT the 8-week default)

- **Pet placements** carry a **no-breeding contract** and sterilisation is **delayed to
  skeletal maturity on a vet protocol**.
- For Rottweilers (large breed), sterilisation is **not** performed at 8 weeks as a default.
  Large-breed orthopaedic evidence supports delaying to **>12 months** where clinically
  appropriate, per the attending vet's written protocol.
- Working/prospect placements remain intact until either retired or placed on a no-breeding
  contract, per veterinary and board decision.
- Every dog's `sterilisation_plan` is explicit in `dog-ledger.csv` and signed by the vet.

## 5. Lifetime accounting (one row per dog, forever)

- `dog-ledger.csv` is the **system of record**. One row per dog, from birth/foundation to
  handover, failure, or retirement.
- Mandatory fields: `dog_id, name, breed, sex, DOB, chip_no, litter_id, sire_id, dam_id,
  custodian, location, status, stage, last_vet_check, next_health_due, health_results,
  temperament_last, sterilisation_plan, retirement_plan, notes`.
- Once a dog leaves (handover/failure/retirement), the row is **closed, not deleted** —
  audit trail preserved.
- **Cost accounting** is separate but linked by `litter_id` / `dog_id` (see `cost-model.md`):
  we track cost per **puppy born**, per **assessed**, and per **accepted** prospect.

## 6. SPCA pathway (welfare auditor, not endorser)

- The SPCA is approached as a **welfare AUDITOR**: Five Freedoms alignment, **inspection
  rights**, and **removal rights** for any dog in our care.
- We **never claim SPCA endorsement** unless and until it is **explicitly granted in writing**.
- **Failed / retired dogs** pathway:
  1. **Association rescue first-refusal** — we take the dog back.
  2. Then an **SPCA-aligned rehoming** pathway (shelter transfer or approved adopter under
     our no-breeding contract).
- All welfare findings are logged; the SPCA's audit notes are attached to the relevant
  dog/litter records.

## 7. Adviser boundary

- **Tobie (K9 adviser) is ADVISORY ONLY.** His welfare wishlist informs §2 and the interview
  sheet but does **not** constitute operational authority.
- Final standards adoption and any change sit with the **NPC board**, recorded and dated.

## 8. Change control

- Material changes (welfare red lines, genetics caps, sterilisation
  protocol) require board resolution and a dated changelog note at the top of this file.
- This file references only what WRRA controls. **Receiving-unit internal processes are out of scope
  and out of this document.**

---

*Draft — changes adopted by dated board resolution.*

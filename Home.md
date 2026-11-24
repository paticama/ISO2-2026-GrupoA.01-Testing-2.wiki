# ISO2-2026-GrupoA.01-Testing-2 — Scholarship Calculation (ET.02.03)

Repository for **Problem 2 (Second Problem: Scholarship Calculation)** of the Software Engineering 2 testing assignment.

## Work Assignment by Pairs

| Stage | Description | Responsible Pair | Status |
| :--- | :--- | :--- | :--- |
| **Step 1** | Implement the program using Maven | Pair 2: *Åsta & Victoria* | Done |
| **Step 2** | Design test cases (Theoretical Exercise) | *(Pair / names)* | Pending |
| **Step 3** | Implement JUnit tests & Surefire/JaCoCo reports | *(Pair / names)* | Pending |

---

## Step 1 — Program Implementation

- **Base package**: `es.universidad.scholarship`
- **Implemented classes**:
  - `StudentProfile`: immutable domain model (`gpa`, `familyIncome`, `distanceFromCampus`, `disabilityDegree`, `numberOfSiblings`) with getters.
  - `ScholarshipType`: enum (`EXCELLENCE`, `RESIDENCE`, `LARGE_FAMILY`, `INCLUSION`, `NONE`).
  - `ScholarshipService`: validation (`isValidProfile`) and eligibility evaluation (`determineScholarship`, `meetsExcellenceRequirements`, `meetsResidenceRequirements`, `meetsLargeFamilyRequirements`, `meetsInclusionRequirements`).

### Design Assumptions & Ambiguity Resolution

1. **Overlapping Scholarship Eligibility**: When a student profile meets the criteria of more than one scholarship simultaneously, `determineScholarship(StudentProfile)` evaluates all rules and applies a deterministic priority order:
   1. `EXCELLENCE` (GPA ≥ 8.5 and family income < €30,000)
   2. `INCLUSION` (disability degree ≥ 33% and GPA ≥ 5.0)
   3. `RESIDENCE` (6.5 ≤ GPA ≤ 8.4, family income < €20,000, and distance > 50 km)
   4. `LARGE_FAMILY` (GPA ≥ 5.0, family income < €15,000, and ≥ 3 siblings)
   5. `NONE` (when none apply)
2. **GPA Gap (`8.4 < GPA < 8.5`)**: Not eligible for `RESIDENCE` (max 8.4) or `EXCELLENCE` (min 8.5), though still eligible for `INCLUSION` or `LARGE_FAMILY` if their conditions are met.
3. **Validation**: `isValidProfile(StudentProfile)` throws `IllegalArgumentException` if the profile is `null` or any attribute is out of bounds (`gpa` not in `[0.0, 10.0]` or `NaN`, `familyIncome < 0` or non-finite, `distanceFromCampus < 0` or non-finite, `disabilityDegree` not in `[0, 100]`, `numberOfSiblings < 0`). `StudentProfile` does not throw in its constructor so invalid profiles can be passed directly to `isValidProfile` during testing.

---

## Step 2 — Test Case Design (Theoretical Exercise)

- **Branch**: `develop` *(update if different)*
- **Test Case Design PDF**: *[Link to `ISO2-2026-GrupoA01-Testing-P2.pdf`]*

---

## Step 3 — JUnit Implementation & Coverage Report

- **Branch**: `hotfix` (from `develop`)
- **Minimum required coverage**: 80% (including critical business logic methods)

### Surefire Test Results

| Tests Run | Failures | Errors | Skipped |
| :---: | :---: | :---: | :---: |
| *TBD* | *TBD* | *TBD* | *TBD* |

### JaCoCo Coverage Results

| Element | Instruction Coverage | Branch Coverage | Line Coverage | Method Coverage |
| :--- | :---: | :---: | :---: | :---: |
| `es.universidad.scholarship` | *TBD* | *TBD* | *TBD* | *TBD* |

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>

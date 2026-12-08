# ISO2-2026-GrupoA01-Testing-P2 — Testing Report

## Work Distribution by Pairs

| Step | Task | Responsible Pair |
|---|---|---|
| **Step 1** | Program implementation (Maven) | Pair 2 — Åsta Emilie Bergym & Victoria Rodríguez Álamo |
| **Step 2** | Test case design (theoretical exercise) | Pair 3 — Alba de la Mata Domínguez & Rafael Camilo Rubio Quintero |
| **Step 3** | JUnit 5 implementation, Surefire & JaCoCo | Pair 1 — Antonio Natán Fechete Carpea & Patricia Camacho Rivallo |

- **Step 2 document (PDF):** `[ISO2-2026-GrupoA01-Testing-P2.pdf]` *(https://github.com/paticama/ISO2-2026-GrupoA.01-Testing-2/blob/main/ISO2-2026-GrupoA01-Testing-P2.pdf)*
- **Branching workflow:** implementation on `main` and `develop`; Step 3 JUnit tests to be placed on a dedicated `hotfix` branch created from `develop`.

---

## Step 1 — Implemented Structure (`es.universidad.scholarship`)

| Class | Role |
|---|---|
| `StudentProfile` | Immutable domain model (`gpa`, `familyIncome`, `distanceFromCampus`, `disabilityDegree`, `numberOfSiblings`) and getters. |
| `ScholarshipType` | Enum with the possible categories: `EXCELLENCE`, `RESIDENCE`, `LARGE_FAMILY`, `INCLUSION`, `NONE`. |
| `ScholarshipService` *(critical)* | Profile validation (`isValidProfile`) and scholarship evaluation (`determineScholarship`, `meetsExcellenceRequirements`, `meetsResidenceRequirements`, `meetsLargeFamilyRequirements`, `meetsInclusionRequirements`), including deterministic priority order (`EXCELLENCE > INCLUSION > RESIDENCE > LARGE_FAMILY > NONE`) and Earth-circumference distance limit. |
| `ScholarshipApplication` *(entry point, excluded)* | Console entry point (`main`). |

---

## Step 3 — Test Suite Implemented (`src/test/java/es/universidad/scholarship`)

*(To be completed by Pair 1 once JUnit 5 tests are pushed on the `hotfix` branch.)*

| Test Class | Target Units | Tests | Techniques Covered |
|---|---|---:|---|
| *Pending (Pair 1)* | `ScholarshipService`, `StudentProfile`, `ScholarshipType` | — | Each-Use, Pairwise, Decision Coverage, MC/DC |

---

## Execution Results (Maven Surefire)

Command to execute:

```bash
mvn clean test
```

| Metric | Value |
|---|---:|
| **Tests run** | *(Pending — Pair 1)* |
| **Failures** | *(Pending — Pair 1)* |
| **Errors** | *(Pending — Pair 1)* |
| **Skipped** | *(Pending — Pair 1)* |
| **Build status** | *(Pending — Pair 1)* |

---

## Code Coverage Report (JaCoCo)

Generated at `target/site/jacoco/index.html` (`jacoco-maven-plugin 0.8.12`).

| Class | Instructions | Branches | Lines | Methods |
|---|---:|---:|---:|---:|
| `es.universidad.scholarship.ScholarshipService` *(critical)* | *(Pending)* | *(Pending)* | *(Pending)* | *(Pending)* |
| `es.universidad.scholarship.StudentProfile` | *(Pending)* | *(Pending)* | *(Pending)* | *(Pending)* |
| `es.universidad.scholarship.ScholarshipType` | *(Pending)* | *(Pending)* | *(Pending)* | *(Pending)* |
| `es.universidad.scholarship.ScholarshipApplication` *(entry point, excluded)* | 0% | — | 0% | 0% |
| **Total Project** | *(Target ≥ 80%)* | *(Pending)* | *(Pending)* | *(Pending)* |

---

## Conclusions

- *(To be completed by Pair 1 after running `mvn clean test` and verifying that total coverage exceeds 80% with 100% coverage on `ScholarshipService`.)*
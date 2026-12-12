# ISO2-2026-GrupoA.01-Testing-2 — Problem 2: University Scholarship Classifier

**Course:** Software Engineering II (`ISO2`) — Academic Year 2026/2027  
**Group:** `A1.01` — Superior School of Informatics (ESI), UCLM  
**Main Project Wiki:** [ISO26-ISO2-A1.01](https://github.com/paticama/ISO26-ISO2-A1.01/wiki)

---

## 1. Problem Overview
Determines a university student's scholarship category (*Excellence, Residence, Large Family, Inclusion*, or *Not Eligible*) based on GPA, family income, distance to campus, disability degree, and number of siblings, following a decoupled `SOLID` Maven design.

---

## 2. Task Division (Three-Pair Rotation)

| Step | Activity | Pair | Members & GitHub Usernames |
| :---: | :--- | :---: | :--- |
| **Step 1** | Program Implementation (Maven + SOLID) | Pair 2 | Åsta Emilie Bergum (`@Aasta-EB`) · Victoria Rodríguez Álamo (`@victoriarodriguez5`) |
| **Step 2** | Test Case Design (EC, BVA, Error Guessing, Each-Use, Pairwise/PICT, Decision, MC/DC) | Pair 3 | Alba de la Mata Domínguez (`@AlbaDeLaMata`) · Rafael Camilo Rubio Quintero (`@Rafbot5098`) |
| **Step 3** | JUnit 5 Test Implementation, Surefire & JaCoCo Execution | Pair 1 | Patricia Camacho Rivallo (`@paticama`) · Antonio Natán Fechete Carpea (`@antoni0C0des`) |

---

## 3. Test Design Summary (8 Test Units: `U1`–`U8`)

| Criterion | Total Test Cases | Reduction vs. Combinatorial | Target Achieved |
| :--- | :---: | :---: | :---: |
| **Combinatorial (Cartesian max)** | 4,042 | Baseline | — |
| **Each-Use** | 57 | −98.6% | 100% partitions |
| **Pairwise (PICT)** | 157 | −96.1% | 100% 2-way pairs |
| **Decision Coverage** | 12 | — | 100% (14/14 decisions `D1`–`D14`) |
| **MC/DC Coverage** | 22 compound / 32 project-wide | — | 100% independent conditions |

---

## 4. Build & Coverage Verification

```bash
mvn clean verify
```
- **Surefire report:** `target/surefire-reports/`
- **JaCoCo coverage report:** `target/site/jacoco/index.html`
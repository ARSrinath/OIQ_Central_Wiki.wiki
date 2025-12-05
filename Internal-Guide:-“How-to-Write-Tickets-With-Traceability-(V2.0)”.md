# How to Write Tickets With Traceability (V2.0)
UNIO Move – Edge Device V2.0 Program  
*Last updated: 2025-12-05*

---

## Why traceability matters

V2.0 uses an **automotive-style requirement structure** so we can:

- prove feature coverage  
- prove verification coverage  
- align UNIO & Verification Partner (VP)  
- pass future audits (ASPICE-style)  
- support multi-repository development  

This means every feature ticket **must trace to upstream requirements**.

A ticket is *not valid* unless it links:

`RDD → SRS → Work Package → Verification`

This is enforced via:

- mandatory GitHub issue template fields  
- CI action (`traceability-check.yml`)  
- anchored IDs in RDD/SRS  
- the traceability matrix (`traceability-matrix.csv`)

---

## Required IDs for every ticket

### 1. RDD Requirement IDs

Located in:  
`docs/specs/edge/v2.0/requirements-definition.md`

Anchors look like:

`<a id="fr-c-005"></a>`

Your ticket must reference:

`FR-C-005`

---

### 2. SRS Software Requirement IDs

Located in:  
`docs/specs/edge/edge-srs-v2.0.md`

Anchors look like:

`<a id="edge-srs-2-0-004"></a>`

Your ticket must reference:

`EDGE-SRS-2.0-004`

---

### 3. Work Package IDs

Located in:  
`docs/program/v2.0/workpackages.yaml`

Examples:

`WP-10`, `WP-11`, `WP-9.1`

---

### 4. Verification IDs

Located in:  
`docs/program/v2.0/test-catalog.yaml`

Examples:

`VER-010`, `VER-021`, `VER-030`

---

## Example of a correct, traceable ticket

**Title:** Implement IPv6 routing (WP-11)

**Traceability fields:**

- **RDD:** `FR-C-005`  
- **SRS:** `EDGE-SRS-2.0-004`  
- **Work Package:** `WP-11`  
- **Verification:** `VER-030`  

This fully satisfies `RDD → SRS → WP → VER` linkage.

---

## ✅ What good traceability looks like

A complete ticket includes:

- a summary of the feature  
- deep links to the exact requirement anchors  
- acceptance criteria  
- implementation tasks  
- verification references (VER IDs)  
- risks / impact notes  

---

## ❌ Common mistakes to avoid

| Mistake                                      | Why it’s bad                               |
|---------------------------------------------|--------------------------------------------|
| Missing RDD or SRS IDs                      | No upstream requirement coverage           |
| Using wrong ID format                       | CI will fail the PR                        |
| Linking only to top of document             | Reviewers must manually find the requirement |
| No VER ID                                   | Cannot prove feature is testable           |
| No WP ID                                    | Feature detached from program plan         |

---

## What happens on the CI side

Your PR will be **blocked** if:

- an SRS ID in the matrix is not found in the SRS document  
- an RDD ID in the matrix is not found in the RDD  
- a WP ID from the matrix is not in `workpackages.yaml`  
- a VER ID from the matrix is not in `test-catalog.yaml`  
- a matrix row is inconsistent or broken  

This ensures disciplined, auditable traceability.

---

## 💡 Pro tips

- Use **search** (`/`) in GitHub to jump to anchors quickly.  
- Keep RDD + SRS tabs open while writing tickets.  
- If a feature doesn’t map to any requirement:
  - ask in the architecture channel → maybe a new requirement is needed.  
- If a ticket changes an existing requirement:
  - you **must** update RDD/SRS + traceability matrix in the **same PR**.

---

## Conclusion

With this template and process:

- every feature ticket is backed by clear purpose and scope  
- there are no orphan features or unverified work  
- UNIO and VP stay aligned on expectations  
- we get an **audit-friendly**, **automotive-style** process end-to-end  

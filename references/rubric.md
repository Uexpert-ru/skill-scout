# Skill Scout scoring rubric

Scores are evidence-based judgments at a stated date, not safety probabilities. Apply them to a specific repository, skill path, and version. For every scale provide an integer 0–5 or `null`, a reason, primary link, and material limitation. Zero means an observed failure; null means insufficient evidence. General anchors: 1 = serious demonstrated deficiencies, 2 = partial fulfillment, 3 = adequate with material caveats, 4 = well supported with minor limits, 5 = strongest support within the criterion. Explain intermediate choices briefly.

| Scale | 0: observed failure | 3: adequate with caveats | 5: strong support |
|---|---|---|---|
| 1. Task fit | Wrong outcome or incompatible mandatory environment/budget | Main outcome covered with feasible adaptation; gaps named | Outcome, environment, constraints, budget, and setup path covered |
| 2. Provenance | Demonstrated impersonation or false attribution | Author and primary repository traceable; some history unclear | Verifiable chain between author, repository, version, and component origins |
| 3. Transparency | Material behavior hidden or code unavailable | Main instructions and calls read; limitations recorded | Relevant instructions, calls, dependencies, and effects traced |
| 4. Permissions/data | Disproportionate permissions or data transfer confirmed | Access justified for the scenario; data flows and limits known | Minimum necessary access with transparent data flow and storage |
| 5. Maintenance | Confirmed incompatibility or irreproducibility; material breakage unresolved | Version fixed, scenario documentation current, caveats manageable | Reproducible version, current compatibility, clear updates and issue response |
| 6. Usage/feedback | Confirmed serious negative experience without adequate response | Concrete usage reports or scenarios found and assessed | Multiple independent substantive relevant accounts and clear issue response |

No issues, a recent commit, stars, or official authorship alone do not justify 5. No reviews means null, not 0. An old commit alone does not prove abandonment of a stable solution. An external audit is one dated, versioned, scoped signal, not a substitute for review.

## Two results

**Task fit:** scale 1, or not checked. Keep the key scenario and success criterion beside it.

**Reliability:** equally weighted summary of scales 2–6. This is a transparent comparison convention, not an empirically calibrated metric. Let `S` be the sum of known scores and `n` the number known out of five.

- `n = 5`: `S / 5`, rounded to one decimal, coverage `5/5`.
- `0 < n < 5`: report the **unknown-value interval** `[S/5, (S + 5*(5-n))/5]`, coverage `n/5`, and unknown scales. These are possible mean bounds when missing scores range from 0 to 5, not a confidence interval. Never substitute the mean of only known scores. Overlapping intervals or sparse evidence do not justify a strict reliability ranking.
- `n = 0`: not checked, coverage `0/5`; the possible range 0–5 is not a score.
- Veto: excluded for critical risk; a numerical result cannot admit the candidate into the shortlist.

Example: reliability scales `[4, 5, 4, null, null]` give `S=13`, `n=3`: **2.6–4.6/5, coverage 3/5**. Maintenance and usage are unknown. Missing evidence does not establish low quality.

## Review status

Keep eligibility status separate from scoring coverage. Even five scored scales do not replace mandatory code reading.

- **Preliminary:** a required source, code path, or material dependency has not been reviewed; do not recommend as reviewed.
- **Static review complete within stated scope:** SKILL.md and scenario-relevant instructions/code/dependencies read; permissions, network behavior, compatibility, and material risk signals assessed; no veto found. Record non-applicable items and limits. Unknown usage evidence may remain null. This proves neither safety nor successful execution.
- **Installed / execution verified:** only with separate authorization and actual evidence identifying version, environment, and scenario. Static scouting does not create this status.

A compact report may use one candidate row with two results and six cells containing score, reason, and source, followed by coverage and unknowns. Compare the same task criteria across candidates. Do not hide uncertainty in an average.

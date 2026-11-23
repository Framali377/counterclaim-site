# Red Sea Claims Ledger: data dictionary

One row per **attributed statement**: who said what, which document reports it, and what other
parties confirmed, denied or left unanswered. The ledger records claims; it never decides which
party is right. Files: `red-sea-claims-ledger.csv` and `red-sea-claims-ledger.json` (same rows;
the JSON adds a `meta` block). Coverage: Red Sea and Gulf of Aden, from 20 July 2026.

## Verification level (`verification_level`)

| Value | Meaning |
|---|---|
| `machine_verified` | Passed the autonomous verification: every factual field is backed by a sentence copied from the source and checked by code; an independent AI reviewer rebuilt the statement from the source; two AI arbiters (different models) agreed. Accuracy is measured on a random sample reviewed by a person and published with the sample size. |
| `draft` | Not resolved: the checks or the two arbiters did not agree. Delivered so the record is complete; treat as unconfirmed data entry. |
| `verified` | Reviewed by a person. |

Accuracy of `machine_verified` rows: see `meta.accuracy` in the JSON. It reads "not yet measured"
until at least 30 sampled rows have been reviewed.

## Fields

| Field | Content |
|---|---|
| `claim_id` | Stable id of the statement (`RS-0001`) |
| `episode_id` | Episode the statement refers to (`EP-001`); statuses are computed per episode |
| `date_event` | Date of the fact stated (for a claim: the date of the claimed attack, not of the claim). `YYYY-MM` for a range of days in one month; `unknown` if the source does not date the fact |
| `date_published` | Date of the document |
| `speaker`, `speaker_actor`, `speaker_bloc` | Who makes the statement (name as given, actor id, group of the actor) |
| `statement_type` | `attack_claim`, `interception_claim`, `incident_report`, `casualty_report`, `damage_report`, `denial`, `threat_or_warning`, `agreement_or_commitment`, `diplomatic_position`, `effect_claim`, `territorial_control_claim` |
| `modality` | `asserted`, `claimed_responsibility`, `denied`, `attributed` (unnamed but qualified sources), `anonymous` (the document itself), `retracted` |
| `summary_en` | One-sentence summary of the statement, in English |
| `target_category` | `merchant_vessel`, `naval_vessel`, `port`, `oil_facility`, `pipeline`, `coastal_position`, `island`, `airport`, `shipping_in_general`, `unknown` |
| `vessel`, `vessel_link` | Vessel as named; `explicit` if the source names it in the statement, `inferred` if the link to the vessel or episode is ours |
| `sea_area` | `southern_red_sea`, `northern_red_sea`, `bab_el_mandeb`, `gulf_of_aden`, `arabian_sea`, `saudi_port_area`, `yemen_red_sea_coast`, `red_sea_islands`, `saudi_inland`, `other`, `unknown` |
| `means` | `ballistic_missile`, `cruise_missile`, `aerial_drone`, `surface_drone`, `small_boat`, `boarding`, `mine`, `unknown` (some rows keep the source's wording) |
| `quote`, `quote_lang`, `quote_en` | Short quote (at most 200 characters), its language, English translation |
| `source_url`, `source_kind`, `reported_by` | Link to the document, kind of source (original, wire republication, secondary), who reports it |
| `links_to`, `link_type` | Statement this one confirms, corroborates or denies |
| `occurrence_status` | Did it happen, per the statements: `confirmed_by_target`, `corroborated`, `partially_corroborated`, `unconfirmed` (no response after 72 hours), `single_source`, `pending`, `denied`, `contradicted`, `retracted`, `not_applicable` |
| `attribution_status` | Who did it, per the statements: `claimed`, `confirmed_by_target`, `corroborated`, `unconfirmed`, `unattributed`, `contradicted`, `denied`, `not_applicable` |
| `outcome_status` | Stated effects: `confirmed`, `corroborated`, `unconfirmed`, `contradicted`, `not_stated` |

## Rules

- Corroboration counts only if it comes from a party independent of the claimant.
- Statements of designated groups are recorded as short attributed statements with a link; no
  propaganda is republished.
- No personal data of private individuals, no real-time positions of military units.
- Corrections never delete: every change is a revision record.

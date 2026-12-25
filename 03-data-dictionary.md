# Data Dictionary

Version [x.y], [month year]

## 1. Purpose

This dictionary defines the fields that the dashboards and map scripts read. Look up a field here before writing a new filter, layer or report, so its meaning is not guessed from the code.

## 2. Household assessment layer (`assessment_points.geojson`)

One point per assessed household with usable GPS. Built by `prepare_data.py` from the cleaned assessment dataset. Points with missing coordinates, accuracy worse than [200] metres, or coordinates outside the country bounding box are dropped, and the counts are written to the summary file.

| Field | Type | Meaning |
| --- | --- | --- |
| id | string | Short record reference that cannot be traced back to the source record without access to the source system |
| site | string | Site code |
| site_label | string | Site name for display |
| zone | string | Zone or cluster within the site |
| head_sex | string | Sex of household head |
| hh_size | integer | Household size |
| score | integer | Composite vulnerability score |
| vuln | string | Vulnerability category (Low, Medium, High, Severe) |
| fcs | string | Food consumption group |
| coping | string | Highest livelihood coping level used |
| psn | boolean | Household includes a person with specific needs |
| pwd | boolean | Household includes a person with a disability |
| eligible_cash | boolean | Meets cash assistance criteria |
| eligible_shelter | boolean | Meets shelter support criteria |
| urgent_referral | boolean | Flagged for urgent referral |
| dq_flag | boolean | Data quality flag raised during cleaning |
| gps_accuracy_m | number | GPS accuracy in metres at capture |

## 3. Post-distribution monitoring layer (`pdm_points.geojson`)

One point per interview. Names, phone numbers and full-precision coordinates are removed before the file is built.

| Field | Type | Meaning |
| --- | --- | --- |
| date | ISO date | Interview date |
| site | string | Site name |
| zone | string | Zone or cluster |
| cash_received | string | Yes or No |
| amount_status | string | Amount matched, lower than expected, or unknown |
| needs_change | string | Self-reported change in meeting basic needs |
| feedback_awareness | string | Knows the feedback and complaints channel |
| gps_status | string | GPS accuracy group, for example 5 m or better |
| duration_min | number | Interview length in minutes |

## 4. Facilities layer (`facilities.geojson`)

| Field | Type | Meaning |
| --- | --- | --- |
| id | string | Facility reference |
| type | string | Facility type, for example protection desk, safe space, health post |
| area | string | Administrative area |
| verified_date | ISO date | Date the location was last checked |

## 5. Summary files

Each dashboard reads a small JSON file of totals for its indicator cards.

| Field | Meaning |
| --- | --- |
| total, mapped | Records received and records mapped |
| skipped_no_gps, skipped_bad_accuracy | Records dropped and why |
| by_site, by_category | Counts used in cards and charts |
| date_min, date_max | Data collection period |
| indicator percentages | Shares shown on the cards, for example cash received or feedback awareness |

## 6. Naming conventions

Keep one naming style across layers (short lower-case keys with underscores, as above), and document any field whose meaning differs between datasets. If a category is derived again at map time, for example a vulnerability class from a score, the thresholds must match those used in the analysis and be stated here.

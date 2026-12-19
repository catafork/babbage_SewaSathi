# Sewa Sathi | Nepal service routing data

Research snapshot · 19 December 2026 • UTF-8 • Independent research, partial directory

## How to answer a citizen

1. Filter Sewa-Sathi-17.jsonl by ID. Ask only missing questions. The prepare field is a starting list, and refs support the extra price, time or route examples. Check procedure_refs and load the matching procedures.jsonl record for conditional requirements, loss, correction and special cases. Read the Markdown guide for the cross-service rules. No service promises approval.
2. Establish the correct issuing district, permanent and event address, ward number, existing provider or booked office as appropriate. Match Nepalese names by province + district + local government. Municipality IDs are internal. Never route on ward number alone. A ward secretary can identify the local registrar or recommendation officer. The municipality contact may be an employee rather than a reception line.
3. Filter offices.jsonl using the table below. One line is a directory entry, not necessarily a unique branch or public service counter. A contact field preserves a mixed office block and may include multiple desks. Name, district, area and address can be approximate. Do not interpret them as map coordinates. For Kathmandu use type ward with m=M63. Else join municipality id to m in ward_leads.jsonl and local_links.jsonl. An empty ward_leads array means no extracted lead.
4. Ward leads are machine-read from government pages. Match domain means the page host matched the municipal email domain. Title means a weaker name match. Neither proves the right ward or current assignment. Shared or conflict means a repeated number or competing numbers. Open the cited page and verify jurisdiction, ward and role before using any lead. Never publish a staff mobile as a general hotline. Exclude historical, unmatched and unconfirmed contacts from automatic directions.
5. Before travel, verify the exact building, ward, room, designated officer, weekday, holiday closure, token deadline, cashier cutoff, appointment and service availability. Website hours are published general hours only. Contact the office if any step is unclear. All local times use Asia/Kathmandu. BS dates are retained as published.
6. Use only fees for the confirmed case, place, tariff year, age and channel. Currency NPR unless specified. Amount zero applies only to the named item. Null or missing means unknown. Never sum deposits, optional charges and mandatory fees as a joining charge. Older tariffs illustrate how charges are structured. Recheck live rates before quoting. Never request documents, credentials or full identifiers through chat.

## Office lookup

| Service | Directory types and fallback |
|---|---|
| S01–03 | DAO district or AAO area administration. Check which desks operate there. S02 and combined S03 S07 S08 S09 entries are central inquiries. |
| S04 | EC election offices. Confirm registration dates separately. |
| S05 | TMO published directory. TMOlead general transport inquiry only. Confirm the licence site in the booking portal. |
| S06, S15 | IRD directory plus overlapping IRDcontact records. Confirm tax jurisdiction. |
| S07–09 | Ward local registrar via municipalities, ward leads and local links. Court decisions come from the court. |
| S10–11 | S10 NRN desk or relevant mission. S11 online through police OPCR. |
| S12 | SSF branches or central contacts in procedures. |
| S13 | NBL Nepal Bank, bank other providers, bankLocator provider links. Some regional or specialist listings may not open retail accounts. |
| S14 | DP by CDSC participant ID. Multiple IDs can belong to one institution. |
| S16 | NEA distribution centres and NEAregional support. Check the bill first. |
| S17 | S17 KUKL contact. NWSC2021 and NWSC2079 are archival. Ask the actual supplier or local user committee. |

## Coverage and gaps

See coverage.json for row counts, field availability and the official national denominator. All 753 local government records include a source. Ward numbers are extracted leads, not a complete ward roster. The directory does not establish every ward, branch, court, mission, trial site, enrolment centre, cooperative or water committee. Exact addresses, live schedules and fiscal-year fee tables are incomplete. URLs identify published evidence or directory pages. Phone numbers have not been called. Do not treat the snapshot date as the date each office updated its record.

Suggested call in Nepali

“मलाई [सेवा] को [नयाँ/प्रतिलिपि/सच्याउने] काम गर्नुपर्छ। मेरो वडा [वडा] हो र पुरानो अभिलेख [जिल्ला] मा छ। कुन कार्यालय, कुन ठाउँ र कुन कोठामा जानुपर्छ? कुन दिन कति बजेसम्म टोकन र राजस्व लिइन्छ? के के सक्कल, प्रतिलिपि, फोटो वा सिफारिस चाहिन्छ? सनाखतका लागि को आउनुपर्छ? कुन शीर्षकमा कति शुल्क लाग्छ र कति दिनमा पाइन्छ?”

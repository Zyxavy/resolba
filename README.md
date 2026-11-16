# Resolba

**An open-source citizen reporting service for Philippine public works: every report is tied to a real project, followed in public until the problem is fixed, and backed by verified locations and evidence.**

---

## The challenge

We are responding to the challenge set by the Department of Public Works and Highways (DPWH) and Bisto Proyekto:

> Improve citizen reporting of public works projects from submission to resolution, building on the DPWH Citizen Feedback Management Center, so they can be interconnected to the DBM COMPASS and be made publicly accessible to citizen monitors and the general public.

## Why it matters

**Reports are collected in many places, but the public can't follow them.**
- Sumbong sa Pangulo received more than 20,000 reports in its first three months ([Inquirer](https://newsinfo.inquirer.net/2145508/marcos-launches-dpwh-transparency-portal-to-curb-corruption)).
- The DPWH Transparency Portal covers 247,172 projects since 2016 and accepts anonymous reports that the DPWH Office of the Secretary reviews ([PCO](https://pco.gov.ph/news_releases/pbbm-launches-dpwh-transparency-portal-to-fight-corruption-regain-peoples-trust/); [Rappler](https://www.rappler.com/philippines/marcos-jr-launches-dpwh-transparency-portal/)).
- Volunteers inspect projects through Bisto.ph ([Daily Guardian](https://www.dailyguardian.com.ph/blog/bisto-ph-lets-filipinos-monitor-flood-control-projects)).
- BetterGov's forkable [transparency portal](https://github.com/bettergovph/transparency-portal) plans to send citizen reports from every portal to one central service, which has not been built yet ([Gadget Pilipinas](https://www.gadgetpilipinas.net/2026/11/bettergovph-transparency-portal/)).

**Location data is the bottleneck to verification.**
- Of 421 flood control projects initially flagged as ghost projects out of about 8,000 inspected ([GMA](https://www.gmanetwork.com/news/topstories/nation/961812/dpwh-421-ghosts-in-8-000-initially-inspected-flood-control-projects/story/)), the DOJ had confirmed only 14 by January 2026. Validation was slowed by the need to tell whether a project was missing or only misplaced on maps ([PNA](https://www.pna.gov.ph/articles/1267277); [GMA](https://www.gmanetwork.com/news/topstories/nation/973360/doj-14-out-of-421-ghost-flood-control-projects-confirmed-non-existent/story/)).
- 7,107 of 11,395 locally funded projects in the proposed 2027 DPWH budget had at least one major red flag, with missing coordinates among the categories ([Philstar](https://www.philstar.com/headlines/2026/09/26/2558957/senate-flags-over-7000-projects-due-data-anomalies)). Budget watchdogs found project coordinates pointing to other countries ([Daily Tribune](https://tribune.net.ph/2026/10/25/dpwh-budget-seen-oozing-p455b-in-pork-lard)).

**Photo evidence can be recycled.**
- Billing photos for a Taguig project carried coordinates in Tacloban City, Leyte ([Manila Times](https://www.manilatimes.net/2026/09/28/news/lacson-presses-dizon-over-taguig-project/2433686)).
- A DPWH AI analysis of Taguig billing photos flagged 1,079 pairs out of 15,523 images for high visual similarity ([GMA](https://www.gmanetwork.com/news/topstories/nation/1003793/lacson-dizon-contradicted-dpwh-engineers-on-taguig-projects/story/)).

**Citizen monitoring works best when it reaches people who must act.**
- In a randomized study of over 600 Indonesian road projects, guaranteed government audits reduced missing expenditures, while grassroots monitoring alone had little average effect ([J-PAL](https://www.povertyactionlab.org/evaluation/combating-corruption-community-development-indonesia); [Olken 2007](https://econpapers.repec.org/RePEc:ucp:jpolec:v:115:y:2007:p:200-249)).
- In Peru, telling district governments that a civil society group, backed by the national comptroller, was monitoring their projects lowered project costs without causing delays ([EGAP](https://egap.org/resource/the-oversight-of-corruption-and-inefficiency-in-local-public-works-in-peru/)).

---

## What we will build

### Core: a shared reporting service
One open API that any BetterGov portal, Bisto.ph, or an on-site QR code can submit into.
- Each report is keyed to the **DPWH contract ID**, so it attaches to the official project record.
- Reports are routed to the responsible **district engineering office**.
- Every report has a **public status**: received, routed, in progress, resolved.
- A report closes only when the **reporter or community confirms the fix** with a photo. A disputed closure reopens publicly.

### Differentiator: project location ground-truthing
- Citizens and volunteers confirm where a project actually is with a GPS-stamped photo, building a **verified location layer**.
- Automatic checks flag coordinate problems: a location at sea or outside the country, outside the stated municipality, or far from the stated road station.

### Photo reuse detection
- Perceptual hashing flags images reused across different contracts.
- Each photo's embedded location is compared with the project's verified location.
- Flags are shown as **candidates for review, not findings**, following the practice in BetterGov's portal.

### "Being watched" notices
- When a project receives reports or followers, the district office is notified through the partner channel.
- The system publicly logs whether and when the office responded.

### Stretch goals (only after the core is stable)
- **Satellite timeline:** imagery from before and after contract dates, in partnership with Bisto's satellite work. The Commission on Audit has used historical imagery this way ([Daily Tribune](https://tribune.net.ph/2026/01/20/coa-uncovers-more-questionable-bulacan-projects)).
- **Automated red-flag checker:** open checks for missing station numbers, missing coordinates and duplicate entries, the kind of review Senate staff and student interns have done by hand ([Manila Bulletin](https://mb.com.ph/2025/10/20/gatchalian-questions-red-flags-in-dpwhs-2026-projects-worth-p271b)).

## Who it is for

| User | What they do |
|---|---|
| Citizens and Bisto Proyekto volunteers | Report problems, follow projects, confirm locations and fixes |
| DPWH district offices and the Citizen Feedback Management Center | Receive, route and resolve reports |
| Journalists, auditors and COMPASS users | View the public record and download open data |

## How it fits the ecosystem

Resolba is meant to **connect existing systems, not replace them**.

- **DPWH Transparency Portal and BetterGov data.** Reports use the same DPWH contract IDs, so they attach to existing records, including data from the [BetterGov Budget API](https://budget.bettergov.ph/docs).
- **DBM COMPASS.** Reports and verified locations are published as structured open data that COMPASS can consume. We will align our schema with standards set by the COMPASS Council.
- **OC4IDS.** Project and report data will follow the [Open Contracting for Infrastructure Data Standard](https://standard.open-contracting.org/infrastructure/latest/en/projects/), developed by CoST and the Open Contracting Partnership, and will be validated with its [data review tool](https://review-oc4ids.standard.open-contracting.org).
- **Integrity Chain.** DPWH already keeps blockchain records of projects for accredited validators ([Manila Bulletin](https://mb.com.ph/2026/02/11/dpwh-puts-foreign-assisted-projects-on-blockchain-for-public-scrutiny)), so Resolba does not build its own ledger.

### Interfaces
- REST API documented with an OpenAPI spec
- Bulk CSV and JSON exports
- An MCP-compatible server so COMPASS, researchers and AI tools can query report and location data
- The verified location layer released as open data

## Architecture (planned, may change)

| Layer | Technology |
|---|---|
| Back end | FastAPI (Python) |
| Database | PostgreSQL with PostGIS for geospatial checks |
| Front end | React with TypeScript, matching BetterGov's portal stack |
| Photo checks | Perceptual hashing and EXIF location comparison |
| Quality | CI with automated tests, public issues and documented decisions |

## Privacy and safeguards

- Anonymous reporting is supported.
- Personal metadata is stripped from photos before publishing; location checks run on the server.
- Minimal personal data is collected, in line with the Data Privacy Act of 2012.
- Automated flags are labeled as candidates for review, never as conclusions about any person or contractor.

## Roadmap

| Month | Milestone |
|---|---|
| December 2026 | Confirm scope with BetterGov and DPWH mentors; data model around DPWH contract IDs; report intake API |
| January 2027 | Status workflow, district office dashboard, citizen-confirmed closure, first version of location ground-truthing |
| February 2027 | Automatic coordinate checks, photo reuse detection, "being watched" notices, OC4IDS-aligned exports, MCP server |
| March 2027 | Field test with volunteers in Leyte, documentation, Demo Day |

## Team

- **Kent Andrew Parejas**: back end and API, location and photo verification, security and privacy, partner coordination. [Portfolio](https://zyxavy.github.io/Portfolio/) · [GitHub](https://github.com/Zyxavy)
- **Mayne Russel Marasigan**: front end, BetterGov portal integration, reporting and ground-truthing interfaces, district office dashboard, testing. [Github](https://github.com/STR4T-coder)

Related work: [BetterPalo](https://github.com/BetterPalo/BetterPalo), an unofficial community portal for public services in Palo, Leyte, listed in the BetterLGU directory.

## License

MIT

## Supporting documents

**Fellowship**
- [BetterGovPH Fellowship call for builders](https://bit.ly/fellowsbgovph)

**Existing systems**
- [DPWH Transparency Portal launch (PCO)](https://pco.gov.ph/news_releases/pbbm-launches-dpwh-transparency-portal-to-fight-corruption-regain-peoples-trust/)
- [DPWH Transparency Portal features (Rappler)](https://www.rappler.com/philippines/marcos-jr-launches-dpwh-transparency-portal/)
- [Sumbong sa Pangulo report volume (Inquirer)](https://newsinfo.inquirer.net/2145508/marcos-launches-dpwh-transparency-portal-to-curb-corruption)
- [Bisto.ph volunteer monitoring (Daily Guardian)](https://www.dailyguardian.com.ph/blog/bisto-ph-lets-filipinos-monitor-flood-control-projects)
- [BetterGov transparency portal and planned reporting service (Gadget Pilipinas)](https://www.gadgetpilipinas.net/2026/11/bettergovph-transparency-portal/)
- [BetterGov transparency portal repository](https://github.com/bettergovph/transparency-portal)
- [BetterGov Budget API documentation](https://budget.bettergov.ph/docs)
- [DPWH Integrity Chain (Manila Bulletin)](https://mb.com.ph/2026/02/11/dpwh-puts-foreign-assisted-projects-on-blockchain-for-public-scrutiny)

**Data problems**
- [421 flagged ghost flood control projects (GMA)](https://www.gmanetwork.com/news/topstories/nation/961812/dpwh-421-ghosts-in-8-000-initially-inspected-flood-control-projects/story/)
- [DOJ confirms 14 ghost projects; map validation issues (PNA)](https://www.pna.gov.ph/articles/1267277)
- [7,107 red-flagged projects in the 2027 budget (Philstar)](https://www.philstar.com/headlines/2026/09/26/2558957/senate-flags-over-7000-projects-due-data-anomalies)
- [Coordinates pointing to other countries (Daily Tribune)](https://tribune.net.ph/2026/10/25/dpwh-budget-seen-oozing-p455b-in-pork-lard)
- [Taguig billing photos geotagged in Tacloban (Manila Times)](https://www.manilatimes.net/2026/09/28/news/lacson-presses-dizon-over-taguig-project/2433686)
- [DPWH AI analysis of similar billing photos (GMA)](https://www.gmanetwork.com/news/topstories/nation/1003793/lacson-dizon-contradicted-dpwh-engineers-on-taguig-projects/story/)
- [COA use of satellite imagery (Daily Tribune)](https://tribune.net.ph/2026/01/20/coa-uncovers-more-questionable-bulacan-projects)

**Research evidence**
- [Olken, Monitoring Corruption: Evidence from a Field Experiment in Indonesia (J-PAL summary)](https://www.povertyactionlab.org/evaluation/combating-corruption-community-development-indonesia)
- [Lagunes, civil society oversight of local public works in Peru (EGAP)](https://egap.org/resource/the-oversight-of-corruption-and-inefficiency-in-local-public-works-in-peru/)

**Standards**
- [OC4IDS documentation](https://standard.open-contracting.org/infrastructure/latest/en/projects/)
- [OC4IDS data review tool](https://review-oc4ids.standard.open-contracting.org)

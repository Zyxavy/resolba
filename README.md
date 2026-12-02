# Resolba

**An open-source citizen reporting service for Philippine public works: every report is tied to a real project, followed in public until the problem is fixed, and backed by verified locations and evidence.**

---

## The challenge

We are responding to the challenge set by the Department of Public Works and Highways (DPWH) and Bisto Proyekto:

> Improve citizen reporting of public works projects from submission to resolution, building on the DPWH Citizen Feedback Management Center, so they can be interconnected to the DBM COMPASS and be made publicly accessible to citizen monitors and the general public.

## Why it matters

**Reports are collected in many places, but the public can't follow them.**
- Sumbong sa Pangulo received about 20,000 reports within its first few months. BusinessWorld counted 19,729 about two months after its August 11, 2025 launch, and the Inquirer later reported more than 20,000 in three months ([BusinessWorld](https://www.bworldonline.com/the-nation/2025/10/09/704334/marcos-online-platform-gets-20000-reports); [Inquirer](https://plus.inquirer.net/news/marcos-touts-new-dpwh-transparency-portal/)).
- The DPWH Transparency Portal covers 247,172 projects since 2016 ([GMA](https://www.gmanetwork.com/news/topstories/nation/967226/marcos-launches-transparency-portal-on-infra-projects/story)). Citizens can report anonymously and tag a project as defective, duplicate, unfinished or ghost. The DPWH Office of the Secretary reviews these reports ([Inquirer](https://plus.inquirer.net/news/marcos-touts-new-dpwh-transparency-portal/)).
- Bisto Proyekto volunteers inspect projects through Bisto.ph ([Daily Guardian](https://www.dailyguardian.com.ph/blog/bisto-ph-lets-filipinos-monitor-flood-control-projects)). In its first month, 300 volunteers in 12 regions monitored more than 80 projects ([Inquirer Opinion](https://opinion.inquirer.net/192150/when-senators-listen-the-people-win)).
- BetterGov's forkable [transparency portal](https://github.com/bettergovph/transparency-portal) plans to send citizen reports from every portal to one central service, which had not been built as of November 2026 ([Gadget Pilipinas](https://www.gadgetpilipinas.net/2026/11/bettergovph-transparency-portal/)).

**Wrong coordinates slow down verification.**
- In October 2025, DPWH flagged 421 flood control projects as ghost projects out of about 8,000 inspected ([Inquirer](https://newsinfo.inquirer.net/2122028/dizon-421-of-8000-flood-control-works-are-ghost-projects)). By January 2026, the Department of Justice had confirmed only 14 ([GMA](https://www.gmanetwork.com/news/topstories/nation/973360/doj-14-out-of-421-ghost-flood-control-projects-confirmed-non-existent/story)).
- A DPWH undersecretary said coordinate errors sent inspectors to the wrong locations and forced re-inspections, slowing a review of about 30,000 flood control projects ([Manila Bulletin](https://mb.com.ph/2026/01/19/flood-control-inspections-must-restart-amid-coordinate-errors-dpwh-exec-says)).
- 7,107 of 11,395 locally funded projects in the proposed 2027 DPWH budget had at least one major red flag, with missing coordinates among the categories ([Philstar](https://www.philstar.com/headlines/2026/09/26/2558957/senate-flags-over-7000-projects-due-data-anomalies)). Budget watchdogs found project coordinates pointing to other countries ([Daily Tribune](https://tribune.net.ph/2026/10/25/dpwh-budget-seen-oozing-p455b-in-pork-lard)).

**Photo evidence can be recycled or misplaced.**
- Sen. Panfilo Lacson cited a DPWH finding that photos attached to the 15% advance payment for the Slope Protection along Taguig River project, contract 220B0106, carried coordinates in Leyte. His office said the coordinates pointed to Tacloban City ([Ping Lacson](https://pinglacson.net/2026/09/27/lacson-to-dpwh-chief-explain-how-taguig-project-has-dpwh-geotagged-photos-in-leyte/); [Manila Bulletin](https://mb.com.ph/2026/09/27/lacson-quizzes-dizon-why-did-taguig-project-had-dpwh-geotagged-photos-in-leyte)). DPWH leadership disputed that Taguig had ghost projects.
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
- Flags that Bisto volunteers and other monitors already raise can be recorded in the same structured, open format.

### Photo reuse detection
- Perceptual hashing flags images reused across different contracts. DPWH ran a similar analysis for Taguig. Resolba makes the check open and applies it to every region.
- Each photo's embedded location is compared with the project's verified location.
- Flags are shown as **candidates for review, not findings**, following the practice in BetterGov's portal.

### "Being watched" notices
- When a project receives reports or followers, the district office is notified through DPWH's own channel or a partner such as Bisto Proyekto. The Peru study worked because an authority backed the notices, so Resolba sends them through partners, not on its own.
- The system publicly logs whether and when the office responded.

### Stretch goals (only after the core is stable)
- **Satellite timeline:** imagery from before and after contract dates. The Commission on Audit used historical satellite imagery this way in Bulacan ([Daily Tribune](https://tribune.net.ph/2026/01/20/coa-uncovers-more-questionable-bulacan-projects)), and the Philippine Space Agency supplies imagery to the Ombudsman's flood control investigation ([Daily Guardian](https://www.dailyguardian.com.ph/blog/eyes-in-the-sky-satellites-now-hunt-flood-control-anomalies)).
- **Automated red-flag checker:** open checks for missing station numbers, missing coordinates and duplicate entries. Senate staff found these problems with help from accounting interns ([Manila Bulletin](https://mb.com.ph/2025/10/20/gatchalian-questions-red-flags-in-dpwhs-2026-projects-worth-p271b)).

## Who it is for

| User | What they do |
|---|---|
| Citizens and Bisto Proyekto volunteers | Report problems, follow projects, confirm locations and fixes |
| DPWH district offices and the Citizen Feedback Management Center | Receive, route and resolve reports |
| Journalists, auditors and COMPASS users | View the public record and download open data |

## How it fits the ecosystem

Resolba is meant to **connect existing systems, not replace them**.

- **DPWH Transparency Portal and BetterGov data.** Reports use the same DPWH contract IDs, so they attach to existing records, including data from the [BetterGov Budget API](https://budget.bettergov.ph/docs).
- **DBM COMPASS.** Reports and verified locations are published as structured open data that COMPASS can consume. We will align our schema with standards set by the COMPASS Council ([DBM](https://www.dbm.gov.ph/index.php/management-2/4275-follow-every-peso-pbbm-orders-gov-t-wide-disclosure-of-budget-procurement-project-data-through-dbm-compass)).
- **OC4IDS.** Project and report data will follow the [Open Contracting for Infrastructure Data Standard](https://standard.open-contracting.org/infrastructure/latest/en/projects/), developed by CoST and the Open Contracting Partnership, and will be validated with its [data review tool](https://review-oc4ids.standard.open-contracting.org).
- **Integrity Chain.** DPWH already keeps blockchain records of foreign-assisted projects for accredited validators ([Manila Bulletin](https://mb.com.ph/2026/02/11/dpwh-puts-foreign-assisted-projects-on-blockchain-for-public-scrutiny)), so Resolba does not build its own ledger.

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

The start date depends on the fellowship schedule. We will adjust the December milestone once the orientation date is set.

| Month | Milestone |
|---|---|
| December 2026 | Confirm scope with BetterGov and DPWH mentors; data model around DPWH contract IDs; report intake API |
| January 2027 | Status workflow, district office dashboard, citizen-confirmed closure, first version of location ground-truthing |
| February 2027 | Automatic coordinate checks, photo reuse detection, "being watched" notices, OC4IDS-aligned exports, MCP server |
| March 2027 | Field test with volunteers in Leyte, documentation, Demo Day |

## Team

| Person | Role | Responsibilities |
|---|---|---|
| Kent Andrew Parejas | Team lead | Back end and API, location and photo verification, BetterGov portal integration, district office dashboard |
| Mayne Russel Marasigan | Full-stack developer | React and TypeScript front end, security and privacy, reporting and ground-truthing screens, testing |

- Kent Andrew Parejas: [Portfolio](https://zyxavy.github.io/Portfolio/) · [GitHub](https://github.com/Zyxavy)
- Mayne Russel Marasigan: [GitHub](https://github.com/STR4T-coder). Second place in a regional capture-the-flag cybersecurity competition.

Related work: [BetterPalo](https://github.com/BetterPalo/BetterPalo), an unofficial community portal for public services in Palo, Leyte, listed in the BetterLGU directory.

## License

MIT

## Supporting documents

**Fellowship**
- [BetterGovPH Fellowship call for builders](https://bit.ly/fellowsbgovph)

**Existing systems**
- [DPWH Transparency Portal launch and project count (GMA)](https://www.gmanetwork.com/news/topstories/nation/967226/marcos-launches-transparency-portal-on-infra-projects/story)
- [DPWH Transparency Portal reporting features and Sumbong sa Pangulo volume (Inquirer)](https://plus.inquirer.net/news/marcos-touts-new-dpwh-transparency-portal/)
- [Sumbong sa Pangulo report count (BusinessWorld)](https://www.bworldonline.com/the-nation/2025/10/09/704334/marcos-online-platform-gets-20000-reports)
- [Bisto.ph volunteer monitoring (Daily Guardian)](https://www.dailyguardian.com.ph/blog/bisto-ph-lets-filipinos-monitor-flood-control-projects)
- [Bisto Proyekto first-month results (Inquirer Opinion)](https://opinion.inquirer.net/192150/when-senators-listen-the-people-win)
- [BetterGov transparency portal and planned reporting service (Gadget Pilipinas)](https://www.gadgetpilipinas.net/2026/11/bettergovph-transparency-portal/)
- [BetterGov transparency portal repository](https://github.com/bettergovph/transparency-portal)
- [BetterGov Budget API documentation](https://budget.bettergov.ph/docs)
- [DPWH Integrity Chain (Manila Bulletin)](https://mb.com.ph/2026/02/11/dpwh-puts-foreign-assisted-projects-on-blockchain-for-public-scrutiny)
- [DBM COMPASS and Executive Order No. 126 (DBM)](https://www.dbm.gov.ph/index.php/management-2/4275-follow-every-peso-pbbm-orders-gov-t-wide-disclosure-of-budget-procurement-project-data-through-dbm-compass)

**Data problems**
- [421 flagged ghost flood control projects (Inquirer)](https://newsinfo.inquirer.net/2122028/dizon-421-of-8000-flood-control-works-are-ghost-projects)
- [DOJ confirms 14 of 421 (GMA)](https://www.gmanetwork.com/news/topstories/nation/973360/doj-14-out-of-421-ghost-flood-control-projects-confirmed-non-existent/story)
- [Coordinate errors force re-inspections (Manila Bulletin)](https://mb.com.ph/2026/01/19/flood-control-inspections-must-restart-amid-coordinate-errors-dpwh-exec-says)
- [7,107 red-flagged projects in the 2027 budget (Philstar)](https://www.philstar.com/headlines/2026/09/26/2558957/senate-flags-over-7000-projects-due-data-anomalies)
- [Coordinates pointing to other countries (Daily Tribune)](https://tribune.net.ph/2026/10/25/dpwh-budget-seen-oozing-p455b-in-pork-lard)
- [Taguig project photos geotagged in Leyte (Ping Lacson)](https://pinglacson.net/2026/09/27/lacson-to-dpwh-chief-explain-how-taguig-project-has-dpwh-geotagged-photos-in-leyte/)
- [Taguig project photos geotagged in Leyte (Manila Bulletin)](https://mb.com.ph/2026/09/27/lacson-quizzes-dizon-why-did-taguig-project-had-dpwh-geotagged-photos-in-leyte)
- [DPWH AI analysis of similar billing photos (GMA)](https://www.gmanetwork.com/news/topstories/nation/1003793/lacson-dizon-contradicted-dpwh-engineers-on-taguig-projects/story/)
- [Red flags in the 2026 DPWH budget (Manila Bulletin)](https://mb.com.ph/2025/10/20/gatchalian-questions-red-flags-in-dpwhs-2026-projects-worth-p271b)
- [COA use of satellite imagery (Daily Tribune)](https://tribune.net.ph/2026/01/20/coa-uncovers-more-questionable-bulacan-projects)
- [PhilSA satellite imagery for the Ombudsman (Daily Guardian)](https://www.dailyguardian.com.ph/blog/eyes-in-the-sky-satellites-now-hunt-flood-control-anomalies)

**Research evidence**
- [Olken, Monitoring Corruption: Evidence from a Field Experiment in Indonesia (J-PAL summary)](https://www.povertyactionlab.org/evaluation/combating-corruption-community-development-indonesia)
- [Olken 2007, Journal of Political Economy (EconPapers)](https://econpapers.repec.org/RePEc:ucp:jpolec:v:115:y:2007:p:200-249)
- [Lagunes, civil society oversight of local public works in Peru (EGAP)](https://egap.org/resource/the-oversight-of-corruption-and-inefficiency-in-local-public-works-in-peru/)

**Standards**
- [OC4IDS documentation](https://standard.open-contracting.org/infrastructure/latest/en/projects/)
- [OC4IDS data review tool](https://review-oc4ids.standard.open-contracting.org)

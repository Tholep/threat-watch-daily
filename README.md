# threat-watch-daily

Daily cyber threat intelligence watch, generated automatically at 10:00 (UTC+7).

Each report (`daily/YYYY-MM-DD.md`) covers:

- **Must know**: the few items that matter most, with what to do now, how to detect it and how to harden.
- **Watch out**: likely / possible developments.
- **Tradecraft**: agentic offensive frameworks (AOF watch), attacker tools, techniques grouped by MITRE ATT&CK, vulnerabilities exploited in the wild.
- **Incidents**: compromises affecting government, finance and a watchlist of widely used vendors and platforms, plus ransomware leak-site claims.

Every entry links its public source. Reports are drafted by an AI pipeline from public news, vendor research, ransomware.live and GitHub; ATT&CK mappings are analyst-assigned. Ransomware leak-site entries are *claims*, not confirmed breaches. Verify before acting.

<!-- latest:start -->

## 🔴 Must know: 2026-12-28

### Tradecraft
Nothing this period.

### Incidents
**I1. Rajasthan takes about 120 government websites offline over a possible cyberattack**
Government websites in the Indian state were severely disrupted for a third day in a row, and the report describes a major breakdown in government functions. The sites were taken down as a precaution; the available summary does not confirm an intrusion. [DataBreaches](https://databreaches.net/2026/12/27/rajasthan-more-than-120-government-websites-shut-over-cyber-attack-threat) · → [details](daily/2026-12-28.md#i-rajasthan)

## 👀 Watch out: 2026-12-28

- **Likely:** fraudsters will pose as Vodafone UK, using the exposed account, bank and partial card details to sound genuine. → [BleepingComputer](https://www.bleepingcomputer.com/news/security/vodafone-data-breach-exposes-banking-details-of-some-uk-customers)
- **Likely:** Rogers customers will get phishing messages and calls that quote their real account numbers. Rogers itself warns about impersonation. → [BleepingComputer](https://www.bleepingcomputer.com/news/security/rogers-warns-of-data-breach-impacting-internet-and-tv-customers)
- **Possible:** attackers will try FreakHosting customers' passwords on other services. The company told customers to change them, but the summary does not say in what form passwords were stored. → [DataBreaches](https://databreaches.net/2026/12/27/freakhosting-ltd-security-breach-entire-customer-database-copied)
- **Possible:** Rajasthan will confirm an actual intrusion, or the outage will last longer. → [Rajasthan](daily/2026-12-28.md#i-rajasthan)

➡️ Full report: [daily/2026-12-28.md](daily/2026-12-28.md)

## Daily reports

- [2026-12-28](daily/2026-12-28.md): Rajasthan takes about 120 government websites offline over a possible cyberattack
- [2026-12-27](daily/2026-12-27.md): Orlando Health confirms ARTEX was behind the attack that put its hospitals back on paper · AI-driven attacks hit more than 50 Chinese payment firms and issued fraudulent transfers · WebRTC card skimmers: Supré and five Electrolux Australia stores are new victims · Lazarus's rewritten BLINDINGCAN does reconnaissance that process logs cannot see · Two vendor breaches reached their customers: Coinbase through AU10TIX, a US school district through Apptegy
- [2026-12-26](daily/2026-12-26.md): AI attack frameworks are being used against US policy groups, Microsoft 365 accounts and WordPress sites · Eclipse Adoptium: leaked CI secrets were used to sign an altered Temurin 17 download listing · Yodeck's cloud was breached and used to push malware to customers' digital signage devices · A hidden root backdoor sat in Debian's anacron package for a year and shipped in Ubuntu 26.10 and Kali · US State Department took some systems offline while it investigates a possible incident · Erie Indemnity: insurance policy and claims data stolen · Two payment providers breached, exposing their clients' customers
- [2026-12-25](daily/2026-12-25.md): ARTEX agents attacked or probed 51 US government organizations and broke into defense suppliers · PaperCut NG/MF zero-days are being exploited with AI-generated attack chains; no patch until 2026-12-28 · Card skimmers on 300+ payment pages, including tax and social security portals, use WebRTC to get past CSP · ScyllaDB Cloud: one SSRF in a build monitor led to customer databases · Singapore's NHG Health: data of about 1.1 million people accessed through a survey application
- [2026-12-24](daily/2026-12-24.md): An AOF attack on a vendor's customers through stored integration credentials (Ivanti ITSM) · AOF operators expose their own workspaces, and the leaked files show how they work · Temporary Access Pass (TAP) used to bypass MFA, then a cloud partner's delegated admin used to reach customers (Dicker Data) · CI release pipeline hijacked to ship a credential stealer in an official SDK (PyMilvus 3.0.6) · US government under pressure · Finance: payment links and bank operations are being hit

<!-- latest:end -->

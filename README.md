# threat-watch-daily

Daily cyber threat intelligence watch, generated automatically at 10:00 (UTC+7).

Each report (`daily/YYYY-MM-DD.md`) covers:

- **Must know**: the few items that matter most, with what to do now, how to detect it and how to harden.
- **Watch out**: likely / possible developments.
- **Tradecraft**: agentic offensive frameworks (AOF watch), attacker tools, techniques grouped by MITRE ATT&CK, vulnerabilities exploited in the wild.
- **Incidents**: compromises affecting government, finance and a watchlist of widely used vendors and platforms, plus ransomware leak-site claims.

Every entry links its public source. Reports are drafted by an AI pipeline from public news, vendor research, ransomware.live and GitHub; ATT&CK mappings are analyst-assigned. Ransomware leak-site entries are *claims*, not confirmed breaches. Verify before acting.

<!-- latest:start -->

## 🔴 Must know: 2027-01-02

### Tradecraft
**T1. A second iOS 27 exploit kit, QuietFrame, is live on hacked websites alongside d0wnp0ur**
Both kits attack Safari when a user simply opens a compromised site, and both try to steal data such as the iCloud Keychain. Neither fully works yet: d0wnp0ur's attack does not quite succeed, and flaws in QuietFrame stop its data theft. iVerify expects d0wnp0ur's operators to move to hundreds of sites once it is finished. [THN](https://thehackernews.com/2027/01/new-d0wnp0ur-exploit-kit-targets-ios-27.html) · → [details](daily/2027-01-02.md#t-quietframe)
- **Now:** If you use an iPhone or iPad on iOS/iPadOS 27.0 to 27.2.1 → update to the latest version. 27.3 is the first iOS 27 release that fixes the flaws listed for both kits. If you manage devices → list those on 27.0 to 27.2.1 and restrict their access until they update.
- **Detect (T1189):** a vulnerable device loading a kit from a hacked site. Data: mobile device management inventory, and DNS or web proxy logs. Look for: devices on iOS 27.0 to 27.2.1, and requests to contextworld[.]net (QuietFrame). Clean: no managed device on those versions and no requests to that domain.
- **Harden:** if you run a website, enforce a Content Security Policy, review third-party scripts and check for scripts or iframes you do not recognize.

### Incidents
Nothing this period.

## 👀 Watch out: 2027-01-02

- **Likely:** d0wnp0ur will appear on many more sites once it is reliable. iVerify sees only a handful now and believes the attackers are still testing. → [d0wnp0ur](daily/2027-01-02.md#t-downpour)
- **Likely:** more attacks on self-hosted HaloPSA servers. NHS England's security team also assesses further exploitation as likely. → [HaloPSA](daily/2027-01-02.md#t-halo)
- **Likely:** fake Zoho invoices and renewal notices that quote real details. Zoho itself warns customers about this. → [Zoho](daily/2027-01-02.md#i-zoho)
- **Possible:** Linux/VC2 will survive a takedown of its two control domains, because it can also find its servers through a blockchain lookup. → [Linux/VC2](daily/2027-01-02.md#t-vc2)

➡️ Full report: [daily/2027-01-02.md](daily/2027-01-02.md)

## Daily reports

- [2027-01-02](daily/2027-01-02.md): A second iOS 27 exploit kit, QuietFrame, is live on hacked websites alongside d0wnp0ur
- [2027-01-01](daily/2027-01-01.md): ProjectDiscovery's own AI red-team agents pushed credential-stealing code into a Nuclei templates release · HaloPSA: exploitation of Halo2Shell is now confirmed, and ARTEX-type agents are scanning the platform widely · Foxit breach: stolen app secrets were used to sign in to customers' Microsoft Entra tenants · Zapier breach: credentials typed directly into Zap steps should be treated as stolen · At least 18 banks in six European countries have restricted online services in two weeks · France takes its tax website offline until 2027-01-05 and suspends driver's license applications · Virginia becomes at least the fifth US state to declare a cyber emergency this month
- [2026-12-31](daily/2026-12-31.md): A new AI agent harness, Numa, probed HaloPSA 24 days before the Halo2Shell exploit was published · Attacker takes sessions from 94 Citrix NetScaler gateways in eight seconds; an AI agent was possibly involved · The P7 stealer has infected thousands of iPhones and hides its server list inside brand logos · Phishing emails from Princess Cruises' own domain pass every sender check and quote real bookings · Rhode Island courts suspend hearings until 2027-01-06 after a cyberattack · Slovakia's Government Office is hit, the latest of several attacks on European public bodies this month · Health insurer Oscar Health: three breaches affect 8.1 million people
- [2026-12-30](daily/2026-12-30.md): Wyoming declares a state of emergency after AI-assisted attacks; personal data was stolen · Ansible Galaxy was breached on 2026-12-07 and is still offline; GitHub tokens leaked into public logs · PaperCut releases the fix for its AI-assisted zero-day attacks; patching does not remove an intruder · A malicious browser extension captures one-time passwords and session cookies for financial sites · Citrix's device-management cloud was breached; every customer is told to replace stored credentials · Three Dutch banks restrict online services; an Indian bank reports an incident on the same day
- [2026-12-29](daily/2026-12-29.md): AI agents swept all of Uzbekistan's internet space and logged access to 37 systems in 16 hours · Servers tied to an AI-run AWS intrusion hosted three attack frameworks side by side · Nine backdoored AdalFlow releases on PyPI stole AI, cloud and SSH credentials · Fake downloads install a validly signed ScreenConnect client that obeys the attacker · Japan suspends passport, pension, tax and other online services after the Mynaportal breach · Four banks report cyber incidents in December; three suspended online services
- [2026-12-28](daily/2026-12-28.md): Rajasthan takes about 120 government websites offline over a possible cyberattack
- [2026-12-27](daily/2026-12-27.md): Orlando Health confirms ARTEX was behind the attack that put its hospitals back on paper · AI-driven attacks hit more than 50 Chinese payment firms and issued fraudulent transfers · WebRTC card skimmers: Supré and five Electrolux Australia stores are new victims · Lazarus's rewritten BLINDINGCAN does reconnaissance that process logs cannot see · Two vendor breaches reached their customers: Coinbase through AU10TIX, a US school district through Apptegy
- [2026-12-26](daily/2026-12-26.md): AI attack frameworks are being used against US policy groups, Microsoft 365 accounts and WordPress sites · Eclipse Adoptium: leaked CI secrets were used to sign an altered Temurin 17 download listing · Yodeck's cloud was breached and used to push malware to customers' digital signage devices · A hidden root backdoor sat in Debian's anacron package for a year and shipped in Ubuntu 26.10 and Kali · US State Department took some systems offline while it investigates a possible incident · Erie Indemnity: insurance policy and claims data stolen · Two payment providers breached, exposing their clients' customers
- [2026-12-25](daily/2026-12-25.md): ARTEX agents attacked or probed 51 US government organizations and broke into defense suppliers · PaperCut NG/MF zero-days are being exploited with AI-generated attack chains; no patch until 2026-12-28 · Card skimmers on 300+ payment pages, including tax and social security portals, use WebRTC to get past CSP · ScyllaDB Cloud: one SSRF in a build monitor led to customer databases · Singapore's NHG Health: data of about 1.1 million people accessed through a survey application
- [2026-12-24](daily/2026-12-24.md): An AOF attack on a vendor's customers through stored integration credentials (Ivanti ITSM) · AOF operators expose their own workspaces, and the leaked files show how they work · Temporary Access Pass (TAP) used to bypass MFA, then a cloud partner's delegated admin used to reach customers (Dicker Data) · CI release pipeline hijacked to ship a credential stealer in an official SDK (PyMilvus 3.0.6) · US government under pressure · Finance: payment links and bank operations are being hit

<!-- latest:end -->

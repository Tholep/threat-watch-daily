# threat-watch-daily

Daily cyber threat intelligence watch, generated automatically at 10:00 (UTC+7).

Each report (`daily/YYYY-MM-DD.md`) covers:

- **Must know**: the few items that matter most, with what to do now, how to detect it and how to harden.
- **Watch out**: likely / possible developments.
- **Tradecraft**: agentic offensive frameworks (AOF watch), attacker tools, techniques grouped by MITRE ATT&CK, vulnerabilities exploited in the wild.
- **Incidents**: compromises affecting government, finance and a watchlist of widely used vendors and platforms, plus ransomware leak-site claims.

Every entry links its public source. Reports are drafted by an AI pipeline from public news, vendor research, ransomware.live and GitHub; ATT&CK mappings are analyst-assigned. Ransomware leak-site entries are *claims*, not confirmed breaches. Verify before acting.

<!-- latest:start -->

## 🔴 Must know: 2026-12-29

### Tradecraft
**T1. AI agents swept all of Uzbekistan's internet space and logged access to 37 systems in 16 hours**
An operator Group-IB calls CaravanCrawler pointed a framework matching the open-source PentestCode at all 224 IPv4 prefixes announced for the country. The agents recorded access at government, financial, telecom, hosting and enterprise organizations; one of the 37 systems was later identified as a honeypot. The campaign ran on 2026-10-12 and 2026-10-13, and came to light because the operator left the working files on an open web server. [Group-IB](https://www.group-ib.com/blog/caravancrawler-ai-agents-uzbekistan) · → [details](daily/2026-12-29.md#t-caravan)
- **Now:** If you run internet-facing Microsoft Exchange → confirm it is fully patched, then check every other exposed system for flaws published in the last six months. The operator told the agents to focus on those.
- **Detect (T1190):** code execution through Exchange. Data: IIS logs and process-creation events on the Exchange server. Look for: the IIS worker process `w3wp.exe` starting a command shell or PowerShell. Clean: such child processes are rare and tied to known administration.

**T2. Servers tied to an AI-run AWS intrusion hosted three attack frameworks side by side**
Elastic traced an IP address reported for reading EC2 user data to an apparent three-host cluster in Hong Kong. Two of the hosts ran CyberStrikeAI, ARTEX and PentAGI. Elastic cannot confirm which console sent the AWS requests, or how many accounts were affected. [Elastic](https://www.elastic.co/security-labs/threat-command/cyberstrikeai-aws-intrusion-infrastructure) · → [details](daily/2026-12-29.md#t-elastic)
- **Now:** If you use EC2 → search instance user data for passwords, keys and tokens, move them to a secrets manager, and rotate any you find.
- **Detect (T1580):** bulk reading of EC2 user data. Data: AWS CloudTrail, `DescribeInstanceAttribute` events. Look for: one identity querying many instances within seconds, from an address you have not seen before. Clean: deployment and inventory tools running from known roles and networks.
- **Harden:** do not block or attribute on default certificates alone. `CN=CyberStrikeAI` and `CN=PentAGI CA` appear on hundreds of unrelated servers.

**T3. Nine backdoored AdalFlow releases on PyPI stole AI, cloud and SSH credentials**
On 2026-12-24 attackers uploaded versions 1.1.5 to 1.1.13 of the Python library for building LLM applications, all within two hours. Importing the library runs a stealer that can survive removal of the package. How the attackers got publishing access is unknown, and PyPI has quarantined the project. [THN/StepSecurity](https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html) · → [details](daily/2026-12-29.md#t-adalflow)
- **Now:** If you imported adalflow 1.1.5 to 1.1.13 → isolate the host, remove the persistence, and rotate every credential it could reach, from a clean machine. The last clean version is 1.1.4.
- **Detect (T1546.018):** Python startup persistence. Data: file-creation events on developer and build machines. Look for: `zzzz_adlrt.pth` in `site-packages`; on Linux also a `dbus-session-helper` service or cron file, and `/usr/lib/adl/`. Clean: new `.pth` files match a package you installed on purpose.
- **Harden:** pin dependency versions and hashes, and delay adoption of brand-new releases.

**T4. Fake downloads install a validly signed ScreenConnect client that obeys the attacker**
The group CL-CRI-1313 has infected hundreds of victims worldwide since January 2026 through more than 100 look-alike domains. It hides its own server settings inside the signature block of the ScreenConnect client, so the vendor's signature stays valid and signature checks pass. The client then delivers Digger, a new remote access trojan (RAT) that manages cryptominers and steals credentials. [Unit 42](https://unit42.paloaltonetworks.com/rmm-abuse-threat-hunting) · → [details](daily/2026-12-29.md#t-digger)
- **Now:** If you use ScreenConnect → list your approved relay addresses and block clients that connect anywhere else. If you do not use it → block it.
- **Detect (T1219):** a hidden remote-access client. Data: service-installation events (Windows System log, event 7045) and process paths. Look for: ScreenConnect running from a folder such as `C:\Program Files (x86)\Microsoft Visual C++ 2017\`, or a service named like a version number (`14.16.27012.6`). Clean: ScreenConnect in its normal folder, under its own name, using your relay.
- **Harden:** allow remote-management tools by approved relay and install source, not by signature alone.

### Incidents
**I1. Japan suspends passport, pension, tax and other online services after the Mynaportal breach**
New since the 2026-12-27 report: services across many ministries are offline, with restoration targeted for January 2027 but no date given. Of about 300,000 people whose data may have leaked, about 9,000 had national ID numbers exposed and 11,000 had bank account numbers exposed. The agency has found no misuse so far. [BleepingComputer](https://www.bleepingcomputer.com/news/security/japan-suspends-some-online-services-after-my-number-portal-breach) · [Check Point](https://research.checkpoint.com/2026/28th-december-threat-intelligence-report-2) · → [details](daily/2026-12-29.md#i-mynaportal)
- **Now:** If you filed an application through the portal → treat unexpected calls and messages about it as suspicious, and do not open their links or attachments.

**I2. Four banks report cyber incidents in December; three suspended online services**
Bank of Cyprus, Portugal's Caixa Geral de Depósitos and Maybank in Singapore each took some digital services offline, while Axis Bank in India reported no operational impact. Maybank is the only one of the four reported to have lost money to fraud: 138 customers had unauthorized transfers totalling 227,000 Singapore dollars. No source links the attacks to each other. [Security Affairs](https://securityaffairs.com/206713/cyber-crime/cyberattacks-put-banks-on-alert-as-ai-accelerates-threats-against-financial-institutions.html) · → [details](daily/2026-12-29.md#i-cyprus)

## 👀 Watch out: 2026-12-29

- **Likely:** attacks on self-hosted HaloPSA servers will spread to more IT service providers, and through stored credentials to their clients. The exploit is public and the first attacks came about 12 hours after release. → [HaloPSA](daily/2026-12-29.md#t-halo)
- **Likely:** PaperCut attacks will widen now that the fix is due. It was scheduled for 2026-12-28 at 23:00 UTC, and PaperCut warns that attackers use AI to turn patches into exploits. → [PaperCut](daily/2026-12-29.md#t-papercut)
- **Likely:** credentials stolen through AdalFlow will be used against AI, cloud and code-hosting accounts. → [AdalFlow](daily/2026-12-29.md#t-adalflow)
- **Possible:** Anubis will publish files from the French law firm Darrois Villey Maillot Brochier. It set 2026-12-29 as the date. → [The Record](https://therecord.media/france-cyberattack-ransomware-anubis)
- **Possible:** the CryRaster attacker will release the missing launcher package, or repeat the split-package method under new names. → [CryRaster](daily/2026-12-29.md#t-cryraster)
- **Possible:** more break-ins over the New Year holiday. CERT-EU expects AI-driven attacks to increase while staffing is low. → [Malwarebytes](https://www.malwarebytes.com/blog/ai/2026/12/2026-the-year-cybercriminals-hired-an-ai-workforce)

➡️ Full report: [daily/2026-12-29.md](daily/2026-12-29.md)

## Daily reports

- [2026-12-29](daily/2026-12-29.md): AI agents swept all of Uzbekistan's internet space and logged access to 37 systems in 16 hours · Servers tied to an AI-run AWS intrusion hosted three attack frameworks side by side · Nine backdoored AdalFlow releases on PyPI stole AI, cloud and SSH credentials · Fake downloads install a validly signed ScreenConnect client that obeys the attacker · Japan suspends passport, pension, tax and other online services after the Mynaportal breach · Four banks report cyber incidents in December; three suspended online services
- [2026-12-28](daily/2026-12-28.md): Rajasthan takes about 120 government websites offline over a possible cyberattack
- [2026-12-27](daily/2026-12-27.md): Orlando Health confirms ARTEX was behind the attack that put its hospitals back on paper · AI-driven attacks hit more than 50 Chinese payment firms and issued fraudulent transfers · WebRTC card skimmers: Supré and five Electrolux Australia stores are new victims · Lazarus's rewritten BLINDINGCAN does reconnaissance that process logs cannot see · Two vendor breaches reached their customers: Coinbase through AU10TIX, a US school district through Apptegy
- [2026-12-26](daily/2026-12-26.md): AI attack frameworks are being used against US policy groups, Microsoft 365 accounts and WordPress sites · Eclipse Adoptium: leaked CI secrets were used to sign an altered Temurin 17 download listing · Yodeck's cloud was breached and used to push malware to customers' digital signage devices · A hidden root backdoor sat in Debian's anacron package for a year and shipped in Ubuntu 26.10 and Kali · US State Department took some systems offline while it investigates a possible incident · Erie Indemnity: insurance policy and claims data stolen · Two payment providers breached, exposing their clients' customers
- [2026-12-25](daily/2026-12-25.md): ARTEX agents attacked or probed 51 US government organizations and broke into defense suppliers · PaperCut NG/MF zero-days are being exploited with AI-generated attack chains; no patch until 2026-12-28 · Card skimmers on 300+ payment pages, including tax and social security portals, use WebRTC to get past CSP · ScyllaDB Cloud: one SSRF in a build monitor led to customer databases · Singapore's NHG Health: data of about 1.1 million people accessed through a survey application
- [2026-12-24](daily/2026-12-24.md): An AOF attack on a vendor's customers through stored integration credentials (Ivanti ITSM) · AOF operators expose their own workspaces, and the leaked files show how they work · Temporary Access Pass (TAP) used to bypass MFA, then a cloud partner's delegated admin used to reach customers (Dicker Data) · CI release pipeline hijacked to ship a credential stealer in an official SDK (PyMilvus 3.0.6) · US government under pressure · Finance: payment links and bank operations are being hit

<!-- latest:end -->

# threat-watch-daily

Daily cyber threat intelligence watch, generated automatically at 10:00 (UTC+7).

Each report (`daily/YYYY-MM-DD.md`) covers:

- **Must know**: the few items that matter most, with what to do now, how to detect it and how to harden.
- **Watch out**: likely / possible developments.
- **Tradecraft**: agentic offensive frameworks (AOF watch), attacker tools, techniques grouped by MITRE ATT&CK, vulnerabilities exploited in the wild.
- **Incidents**: compromises affecting government, finance and a watchlist of widely used vendors and platforms, plus ransomware leak-site claims.

Every entry links its public source. Reports are drafted by an AI pipeline from public news, vendor research, ransomware.live and GitHub; ATT&CK mappings are analyst-assigned. Ransomware leak-site entries are *claims*, not confirmed breaches. Verify before acting.

<!-- latest:start -->

## 🔴 Must know: 2026-12-31

### Tradecraft
**T1. A new AI agent harness, Numa, probed HaloPSA 24 days before the Halo2Shell exploit was published**
On 2026-12-03 an operator assessed as Russian-speaking used Numa to replay Halo's public API documentation against a company's hosted tenant. It sent 1,506 requests, found 48 endpoints that answered without a login, and created tickets anonymously. Lupovis has no evidence that the operator knew of the Halo2Shell flaw, but the same ticket endpoint is where that exploit starts. [THN/Lupovis](https://thehackernews.com/2026/12/ai-assisted-hackers-abused-halopsa.html) · → [details](daily/2026-12-31.md#t-numa)
- **Now:** If you run HaloPSA → install the latest version, keep unauthenticated features disabled as Halo advises, and block 85.193.68[.]77. If you find suspicious tickets → also check email templates and workflow stages for unexpected changes.
- **Detect (T1190):** anonymous ticket creation. Data: HaloPSA tickets and web server logs since 2026-12-01. Look for: "numa" or "authorized assessment" in ticket summaries or details, and bursts of `POST /api/Tickets` without a login. Clean: anonymous tickets come only from forms you chose to publish.

**T2. Attacker takes sessions from 94 Citrix NetScaler gateways in eight seconds; an AI agent was possibly involved**
On 2026-12-24 one operator tested 9,337 endpoints in 69 countries for CVE-2026-19490, an authentication bypass that Citrix fixed in August 2026. Of the 98 that tested as vulnerable, 94 returned a valid session cookie. Attempts to gain root on six of them failed. SOCRadar says the pace, report wording and code traces indicate possible AI agent involvement. [THN/SOCRadar](https://thehackernews.com/2026/12/hacker-exploits-critical-citrix.html) · → [details](daily/2026-12-31.md#t-netscaler)
- **Now:** If you run NetScaler → confirm that both the August fix and the late-September fixes (CVE-2026-88771, -88772, -88773) are installed. If you were unpatched on 2026-12-24 → end all active sessions and check the device for compromise.
- **Detect (T1190):** sessions created without a login. Data: NetScaler gateway and authentication logs. Look for: a valid session with no matching successful sign-in, especially on 2026-12-24 from 06:45 UTC, or unexplained restarts. Clean: every session follows a recorded sign-in.

**T3. The P7 stealer has infected thousands of iPhones and hides its server list inside brand logos**
Fake video and book sites run an iOS exploit kit derived from DarkSword. The stealer takes saved passwords, crypto wallets and WeChat messages, with infections in more than 90 countries and territories. It reads its servers from the pixels of Nike, Facebook and Telegram logos in public cloud storage, so blocking known servers does not stop it. [THN/iVerify](https://thehackernews.com/2026/12/thousands-of-iphones-infected-with.html) · [Security Affairs](https://securityaffairs.com/206879/malware/p7-iphone-stealer-hides-c2-servers-inside-nike-facebook-and-telegram-logos.html) · → [details](daily/2026-12-31.md#t-p7)
- **Now:** If you use or manage iPhones → update to iOS 27.3.1, or 18.7.13 on devices that cannot run iOS 27. Older hardware needs 16.7.16 or 15.8.8.
- **Detect (T1102.001):** an iPhone fetching its server list. Data: DNS logs back to June 2026 and mobile network logs. Look for: the 25 bucket hostnames that iVerify tracks, or iPhones connecting on ports 20110 or 20120. Clean: cloud storage traffic alone is normal, so match exact hostnames, not whole provider domains.

**T4. Phishing emails from Princess Cruises' own domain pass every sender check and quote real bookings**
Since 2026-12-27 customers have received payment demands with their correct name, cabin, sailing dates and price. The emails passed SPF, DKIM and DMARC, which may mean that attackers can use mail infrastructure authorized for the company. Princess Cruises confirms the campaign but has not explained the source of the data or the email access. [BleepingComputer](https://www.bleepingcomputer.com/news/security/princess-cruises-phishing-emails-use-real-customer-booking-data) · → [details](daily/2026-12-31.md#t-princess)
- **Now:** If you have a booking → do not pay through an emailed link; contact the company through its official website. If you entered card details → call your card issuer.
- **Detect (T1566.002):** misuse of your own mail service. Data: sending logs from every platform allowed to send for your domain. Look for: payment messages that link to a domain you do not own. Clean: customer mail links only to your own domains and known partners.
- **Harden:** remove unused third-party senders from your SPF and DKIM setup, and require MFA on the rest.

### Incidents
**I1. Rhode Island courts suspend hearings until 2027-01-06 after a cyberattack**
The incident began on 2026-12-27 and took down the judiciary's website, email and e-filing. The suspension covers the Supreme, Superior, Family, District and Workers' Compensation courts; emergency matters continue. Officials did not say whether ransomware is involved. [The Record](https://therecord.media/rhode-island-cancels-court-dates-after-incident) · → [details](daily/2026-12-31.md#i-rhode)

**I2. Slovakia's Government Office is hit, the latest of several attacks on European public bodies this month**
The office that supports the prime minister took services offline as a precaution, and its website was still unavailable at publication. Attacks also disrupted services in Krakow, in Belgium's French-speaking community and at the Czech Interior Ministry. The source does not link these cases. [The Record](https://therecord.media/slovakia-cyberattack-government-office) · → [details](daily/2026-12-31.md#i-slovakia)

**I3. Health insurer Oscar Health: three breaches affect 8.1 million people**
An employee account was used to copy member data on 2026-11-22 and 2026-11-23. Fake provider accounts were registered on its portal, and credentials stolen elsewhere were used to log in as real providers, brokers and members. Social Security numbers and clinical information are among the data. [SecurityWeek](https://www.securityweek.com/oscar-health-data-breach-impacts-8-1-million-people) · → [details](daily/2026-12-31.md#i-oscar)
- **Now:** If you have an Oscar account and used its password elsewhere → change it everywhere. If you are a member → check your claims history for treatment you did not receive.
- **Detect (T1078):** valid credentials used by the wrong person. Data: customer and partner portal sign-in and download logs. Look for: one address signing in to many accounts, or a new provider account that looks up many members. Clean: providers look up their own patients from familiar addresses.
- **Harden:** require MFA on partner portals, and verify new provider registrations before granting access to member data.

## 👀 Watch out: 2026-12-31

- **Likely:** other attackers will use the NetScaler results. The operator's directory was open to the internet and lists vulnerable devices, so nobody needs to scan for them again. → [NetScaler](daily/2026-12-31.md#t-netscaler)
- **Likely:** more attacks on US state web applications. Wyoming's technology chief expects further attempts, and says more than 25 states have faced similar attacks. → [Wyoming](daily/2026-12-31.md#t-wyoming)
- **Likely:** fake invoices and renewal notices sent to Zoho customers. The stolen records may include real invoices and contract dates, and Zoho warns about changed payment details. → [Zoho](daily/2026-12-31.md#i-zoho)
- **Likely:** other mobile stealers will copy the hidden-logo method. iVerify expects it, because it needs only public cloud storage. → [P7](daily/2026-12-31.md#t-p7)
- **Possible:** tax-refund fraud early in 2027 using the ezTaxReturn data, which includes Social Security numbers and W-2 income details. → [ezTaxReturn](daily/2026-12-31.md#i-eztax)
- **Possible:** a ransomware group will claim the Rhode Island court attack. No group had done so by 2026-12-30, but other US court systems were recently hit by ransomware. → [Rhode Island](daily/2026-12-31.md#i-rhode)

➡️ Full report: [daily/2026-12-31.md](daily/2026-12-31.md)

## Daily reports

- [2026-12-31](daily/2026-12-31.md): A new AI agent harness, Numa, probed HaloPSA 24 days before the Halo2Shell exploit was published · Attacker takes sessions from 94 Citrix NetScaler gateways in eight seconds; an AI agent was possibly involved · The P7 stealer has infected thousands of iPhones and hides its server list inside brand logos · Phishing emails from Princess Cruises' own domain pass every sender check and quote real bookings · Rhode Island courts suspend hearings until 2027-01-06 after a cyberattack · Slovakia's Government Office is hit, the latest of several attacks on European public bodies this month · Health insurer Oscar Health: three breaches affect 8.1 million people
- [2026-12-30](daily/2026-12-30.md): Wyoming declares a state of emergency after AI-assisted attacks; personal data was stolen · Ansible Galaxy was breached on 2026-12-07 and is still offline; GitHub tokens leaked into public logs · PaperCut releases the fix for its AI-assisted zero-day attacks; patching does not remove an intruder · A malicious browser extension captures one-time passwords and session cookies for financial sites · Citrix's device-management cloud was breached; every customer is told to replace stored credentials · Three Dutch banks restrict online services; an Indian bank reports an incident on the same day
- [2026-12-29](daily/2026-12-29.md): AI agents swept all of Uzbekistan's internet space and logged access to 37 systems in 16 hours · Servers tied to an AI-run AWS intrusion hosted three attack frameworks side by side · Nine backdoored AdalFlow releases on PyPI stole AI, cloud and SSH credentials · Fake downloads install a validly signed ScreenConnect client that obeys the attacker · Japan suspends passport, pension, tax and other online services after the Mynaportal breach · Four banks report cyber incidents in December; three suspended online services
- [2026-12-28](daily/2026-12-28.md): Rajasthan takes about 120 government websites offline over a possible cyberattack
- [2026-12-27](daily/2026-12-27.md): Orlando Health confirms ARTEX was behind the attack that put its hospitals back on paper · AI-driven attacks hit more than 50 Chinese payment firms and issued fraudulent transfers · WebRTC card skimmers: Supré and five Electrolux Australia stores are new victims · Lazarus's rewritten BLINDINGCAN does reconnaissance that process logs cannot see · Two vendor breaches reached their customers: Coinbase through AU10TIX, a US school district through Apptegy
- [2026-12-26](daily/2026-12-26.md): AI attack frameworks are being used against US policy groups, Microsoft 365 accounts and WordPress sites · Eclipse Adoptium: leaked CI secrets were used to sign an altered Temurin 17 download listing · Yodeck's cloud was breached and used to push malware to customers' digital signage devices · A hidden root backdoor sat in Debian's anacron package for a year and shipped in Ubuntu 26.10 and Kali · US State Department took some systems offline while it investigates a possible incident · Erie Indemnity: insurance policy and claims data stolen · Two payment providers breached, exposing their clients' customers
- [2026-12-25](daily/2026-12-25.md): ARTEX agents attacked or probed 51 US government organizations and broke into defense suppliers · PaperCut NG/MF zero-days are being exploited with AI-generated attack chains; no patch until 2026-12-28 · Card skimmers on 300+ payment pages, including tax and social security portals, use WebRTC to get past CSP · ScyllaDB Cloud: one SSRF in a build monitor led to customer databases · Singapore's NHG Health: data of about 1.1 million people accessed through a survey application
- [2026-12-24](daily/2026-12-24.md): An AOF attack on a vendor's customers through stored integration credentials (Ivanti ITSM) · AOF operators expose their own workspaces, and the leaked files show how they work · Temporary Access Pass (TAP) used to bypass MFA, then a cloud partner's delegated admin used to reach customers (Dicker Data) · CI release pipeline hijacked to ship a credential stealer in an official SDK (PyMilvus 3.0.6) · US government under pressure · Finance: payment links and bank operations are being hit

<!-- latest:end -->

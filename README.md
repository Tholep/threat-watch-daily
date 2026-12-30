# threat-watch-daily

Daily cyber threat intelligence watch, generated automatically at 10:00 (UTC+7).

Each report (`daily/YYYY-MM-DD.md`) covers:

- **Must know**: the few items that matter most, with what to do now, how to detect it and how to harden.
- **Watch out**: likely / possible developments.
- **Tradecraft**: agentic offensive frameworks (AOF watch), attacker tools, techniques grouped by MITRE ATT&CK, vulnerabilities exploited in the wild.
- **Incidents**: compromises affecting government, finance and a watchlist of widely used vendors and platforms, plus ransomware leak-site claims.

Every entry links its public source. Reports are drafted by an AI pipeline from public news, vendor research, ransomware.live and GitHub; ATT&CK mappings are analyst-assigned. Ransomware leak-site entries are *claims*, not confirmed breaches. Verify before acting.

<!-- latest:start -->

## 🔴 Must know: 2026-12-30

### Tradecraft
**T1. Wyoming declares a state of emergency after AI-assisted attacks; personal data was stolen**
Attacks on 2026-12-20 and 2026-12-25 exploited flaws in web servers and applications, and the state's technology director says AI tools assisted them. More than 30 state agencies, departments, boards and services are listed as under security evaluation or repair. Wyoming is the fourth state to declare an emergency in this month's wave, after Maryland, Missouri and Kansas. [BleepingComputer](https://www.bleepingcomputer.com/news/security/wyoming-declares-state-of-emergency-after-flood-of-cyberattacks) · [The Record](https://therecord.media/wyoming-state-government-cyberattacks) · → [details](daily/2026-12-30.md#t-wyoming)
- **Now:** If you run public web portals → patch the web servers and applications behind them, and take offline any you cannot patch. If one was breached → rebuild it on clean infrastructure and reset its credentials and machine keys; the director said the attackers were after those keys.
- **Detect (T1190):** code execution through a web application. Data: process-creation events on web servers. Look for: the web server process starting a command shell or script interpreter. Clean: such child processes are rare and tied to known administration.

**T2. Ansible Galaxy was breached on 2026-12-07 and is still offline; GitHub tokens leaked into public logs**
Attackers used a zero-day in the way the registry imports uploaded collections, and obtained administrator credentials. Lava found 31 Galaxy API tokens and 62 GitHub user tokens in the logs, and sees a high likelihood that AI tools were used. No tampered collection has been found, but the checks cover only what public mirrors kept. [THN/StepSecurity](https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html) · [BleepingComputer/Lava](https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach) · → [details](daily/2026-12-30.md#t-ansible)
- **Now:** If you ever signed in to Galaxy with GitHub → revoke the "Ansible Galaxy" app in your GitHub settings. If you publish collections → replace your Galaxy API tokens. If you run galaxy_ng or Private Automation Hub → set `run_ansible_doc = False` in `/etc/galaxy-importer/galaxy-importer.cfg` and rotate the import worker's credentials.
- **Detect (T1195.002):** a collection changed after release. Data: CI caches and internal mirrors, which you should preserve, not purge. Look for: collections downloaded since 2026-12-07 whose files differ from their git tag or GitHub release. Clean: files match; a changed checksum alone can come from repackaging.

**T3. PaperCut releases the fix for its AI-assisted zero-day attacks; patching does not remove an intruder**
New since the 2026-12-29 report: versions 26.0.8 and 25.0.15 are out and fix seven flaws, two of them critical. Attackers chained up to four to run code on internet-facing servers. PaperCut does not yet know which combination they used, and wants every installation checked, including internal ones. [THN](https://thehackernews.com/2026/12/papercut-ships-urgent-patches-after.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/papercut-patches-seven-flaws-exploited-in-zero-day-attacks) · → [details](daily/2026-12-30.md#t-papercut)
- **Now:** If you run PaperCut NG/MF → install 26.0.8 or 25.0.15, then check for compromise. On Linux and macOS, choose 26.0.8. If you are on 24.x or earlier → move to 26.0.8, as there is no fix for your branch. If you find signs of compromise → wipe and rebuild the Application Server from a clean backup.
- **Detect (T1136):** rogue accounts and plugins. Data: PaperCut logs, files in `[install dir]/server/lib-ext/`, outbound connections. Look for: the log line `New internal user account created via card self-registration`, unexpected `.jar` files, a scan action named "Scan to Archive", traffic to 89.124.117[.]240, or a missing or shortened `server.log`. Clean: `lib-ext` usually holds no `.jar` files.

**T4. A malicious browser extension captures one-time passwords and session cookies for financial sites**
A Windows campaign with Portuguese-language lures installs the extension in Edge, Chrome, Opera, Brave, Arc and Firefox. It records PINs, one-time codes and cookies, which can defeat code-based multi-factor authentication (MFA). A second module appears to let the attacker control a hidden browser remotely. FortiGuard gives no victim count. [FortiGuard Labs](https://feeds.fortinet.com/~/978196715/0/fortinet/blog/threat-research~Portuguese-PopUp-Campaign-Uses-Browser-Extensions-to-Steal-Financial-Data) · → [details](daily/2026-12-30.md#t-popup)
- **Detect (T1574.001):** a sideloaded Windows library. Data: module-load, process-creation and scheduled-task events. Look for: `wtsapi32.dll` loaded from a `%TEMP%` folder that imitates a browser cache, or a scheduled task that starts `chromeupdate.exe`. Clean: `wtsapi32.dll` loads from the Windows system folders.
- **Harden:** allow only approved browser extensions through policy, and use phishing-resistant MFA with short sessions for finance systems.

### Incidents
**I1. Citrix's device-management cloud was breached; every customer is told to replace stored credentials**
On 2026-12-24 an attacker used a known Apache Axis flaw (CVE-2026-90436) to take over a Citrix Endpoint Management server, then reached customer databases and backups. Stored secrets can include Active Directory and Entra ID passwords, VPN and Wi-Fi passwords, and Apple device-management certificates. Citrix has not said how many customers are affected. [THN](https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html) · [The Record](https://therecord.media/citrix-cyberattack-breach-cloud) · → [details](daily/2026-12-30.md#i-citrix)
- **Now:** If you use the cloud service → replace every API key, token, certificate and password configured in it, even if Citrix has not contacted you. Renew the Apple push certificate under the same Apple ID, or devices must be re-enrolled. If you run XenMobile Server yourself → install the hotfix, because the same flaw is being exploited there.
- **Detect (T1078):** use of stolen directory credentials. Data: Active Directory and Entra ID sign-in logs, and the list of enrolled devices. Look for: the LDAP bind account signing in from a new address, or unknown enrolments, since 2026-12-24. Clean: the bind account is used only by the device-management service.

**I2. Three Dutch banks restrict online services; an Indian bank reports an incident on the same day**
On 2026-12-29 NIBC and Ayvens Bank, with about 300,000 savings customers each, closed access to savings accounts as a precaution. BNG, which serves municipalities, schools and hospitals, closed its platforms over a security issue. India's Bandhan Bank also reported an incident. No source links these cases. [Security Affairs](https://securityaffairs.com/206840/security/dutch-banks-face-cyber-threats-as-customers-lose-online-access.html) · → [details](daily/2026-12-30.md#i-dutch)

## 👀 Watch out: 2026-12-30

- **Likely:** more US states will report breaches or data theft from this wave. More than two dozen were affected in December, and Wyoming's investigation is still at the discovery stage. → [Wyoming](daily/2026-12-30.md#t-wyoming)
- **Likely:** more PaperCut attacks now that the fixes are public and can be studied, while holiday staffing is low. → [PaperCut](daily/2026-12-30.md#t-papercut)
- **Likely:** phishing that uses names, email addresses and phone numbers from the Citrix breach. Citrix itself warns of it. → [Citrix](daily/2026-12-30.md#i-citrix)
- **Likely:** attacks on SOGo mail servers outside mailcow. The fix is public in the source code, but SOGo has not released a version that contains it. → [SOGo](daily/2026-12-30.md#t-sogo)
- **Possible:** a tampered Ansible collection will still turn up. Nine same-version replacements could not be recovered for checking. → [Ansible Galaxy](daily/2026-12-30.md#t-ansible)
- **Possible:** a ransomware group will claim Phoenix Contact and publish stolen files. The company says the attack looked like preparation for ransomware. → [SecurityWeek](https://www.securityweek.com/industrial-automation-giant-phoenix-contact-hit-by-cyberattack)

➡️ Full report: [daily/2026-12-30.md](daily/2026-12-30.md)

## Daily reports

- [2026-12-30](daily/2026-12-30.md): Wyoming declares a state of emergency after AI-assisted attacks; personal data was stolen · Ansible Galaxy was breached on 2026-12-07 and is still offline; GitHub tokens leaked into public logs · PaperCut releases the fix for its AI-assisted zero-day attacks; patching does not remove an intruder · A malicious browser extension captures one-time passwords and session cookies for financial sites · Citrix's device-management cloud was breached; every customer is told to replace stored credentials · Three Dutch banks restrict online services; an Indian bank reports an incident on the same day
- [2026-12-29](daily/2026-12-29.md): AI agents swept all of Uzbekistan's internet space and logged access to 37 systems in 16 hours · Servers tied to an AI-run AWS intrusion hosted three attack frameworks side by side · Nine backdoored AdalFlow releases on PyPI stole AI, cloud and SSH credentials · Fake downloads install a validly signed ScreenConnect client that obeys the attacker · Japan suspends passport, pension, tax and other online services after the Mynaportal breach · Four banks report cyber incidents in December; three suspended online services
- [2026-12-28](daily/2026-12-28.md): Rajasthan takes about 120 government websites offline over a possible cyberattack
- [2026-12-27](daily/2026-12-27.md): Orlando Health confirms ARTEX was behind the attack that put its hospitals back on paper · AI-driven attacks hit more than 50 Chinese payment firms and issued fraudulent transfers · WebRTC card skimmers: Supré and five Electrolux Australia stores are new victims · Lazarus's rewritten BLINDINGCAN does reconnaissance that process logs cannot see · Two vendor breaches reached their customers: Coinbase through AU10TIX, a US school district through Apptegy
- [2026-12-26](daily/2026-12-26.md): AI attack frameworks are being used against US policy groups, Microsoft 365 accounts and WordPress sites · Eclipse Adoptium: leaked CI secrets were used to sign an altered Temurin 17 download listing · Yodeck's cloud was breached and used to push malware to customers' digital signage devices · A hidden root backdoor sat in Debian's anacron package for a year and shipped in Ubuntu 26.10 and Kali · US State Department took some systems offline while it investigates a possible incident · Erie Indemnity: insurance policy and claims data stolen · Two payment providers breached, exposing their clients' customers
- [2026-12-25](daily/2026-12-25.md): ARTEX agents attacked or probed 51 US government organizations and broke into defense suppliers · PaperCut NG/MF zero-days are being exploited with AI-generated attack chains; no patch until 2026-12-28 · Card skimmers on 300+ payment pages, including tax and social security portals, use WebRTC to get past CSP · ScyllaDB Cloud: one SSRF in a build monitor led to customer databases · Singapore's NHG Health: data of about 1.1 million people accessed through a survey application
- [2026-12-24](daily/2026-12-24.md): An AOF attack on a vendor's customers through stored integration credentials (Ivanti ITSM) · AOF operators expose their own workspaces, and the leaked files show how they work · Temporary Access Pass (TAP) used to bypass MFA, then a cloud partner's delegated admin used to reach customers (Dicker Data) · CI release pipeline hijacked to ship a credential stealer in an official SDK (PyMilvus 3.0.6) · US government under pressure · Finance: payment links and bank operations are being hit

<!-- latest:end -->

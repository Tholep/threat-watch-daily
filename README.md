# threat-watch-daily

Daily cyber threat intelligence watch, generated automatically at 10:00 (UTC+7).

Each report (`daily/YYYY-MM-DD.md`) covers:

- **Must know**: the few items that matter most, with what to do now, how to detect it and how to harden.
- **Watch out**: likely / possible developments.
- **Tradecraft**: agentic offensive frameworks (AOF watch), attacker tools, techniques grouped by MITRE ATT&CK, vulnerabilities exploited in the wild.
- **Incidents**: compromises affecting government, finance and a watchlist of widely used vendors and platforms, plus ransomware leak-site claims.

Every entry links its public source. Reports are drafted by an AI pipeline from public news, vendor research, ransomware.live and GitHub; ATT&CK mappings are analyst-assigned. Ransomware leak-site entries are *claims*, not confirmed breaches. Verify before acting.

<!-- latest:start -->

## 🔴 Must know: 2026-12-26

### Tradecraft
**T1. AI attack frameworks are being used against US policy groups, Microsoft 365 accounts and WordPress sites**
Three separate reports. Acronis found CyberStrikeAI and Xalgorix on the server of Cinnabar Starling, a campaign against US policy and defense-research organizations. Arctic Wolf saw AntiFox, an ARTEX fork, used to take over Microsoft 365 accounts and persist in Entra ID. Censys found an apparently AI-assisted operator who scanned more than 351,000 WordPress sites in one operation, but only six confirmed web shells. [THN](https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html) · → [details](daily/2026-12-26.md#t-cinnabar)
- **Now:** If you run WordPress with Drag and Drop Multiple File Upload for Contact Form 7, Drag and Drop File Upload for Elementor Forms, Forminator or File Manager → update the plugin, then look for unknown PHP and `.htaccess` files in the upload folders and in `/wp-content/`. The operator kept copies outside the folders that the plugins clean.
- **Detect (T1505.003):** an upload folder made executable. Data: web server logs and file-creation events. Look for: a new `.htaccess` in an upload folder, followed by requests to a PHP file there. Clean: upload folders hold only user files and never run PHP.
- **Detect (T1078.004):** a valid password used for fast collection. Data: Entra ID sign-in logs and Microsoft 365 audit logs. Look for: a sign-in from a new location, then access across Exchange, Planner and SharePoint with file downloads. Clean: the user's normal device, location and pace.

**T2. Eclipse Adoptium: leaked CI secrets were used to sign an altered Temurin 17 download listing**
On 2026-12-24, two bot accounts pushed workflows that printed CI secrets into public GitHub logs. The stolen signing key was then used on a marketplace listing that pointed to an outside host for about four minutes. No changed Temurin release has been found. Adoptium says it rotated all affected secrets; its API is offline and there is no all-clear yet. [THN](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html) · → [details](daily/2026-12-26.md#t-adoptium)
- **Now:** If you downloaded `OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz` through the marketplace on 2026-12-24 → check its SHA-256 and GPG signature against the official release. If you install from `packages.adoptium.net` with apt → pause installs and upgrades until the project confirms its repository review.
- **Detect (T1677):** CI workflows that leak secrets. Data: GitHub Actions logs, commit history, DNS and proxy logs. Look for: bot accounts pushing new workflows straight to protected branches, secrets printed as lists of decimal numbers, and lookups of `93ymtz.dnslog[.]cn`. Clean: workflow changes arrive through reviewed pull requests.
- **Harden:** require human review for changes made by bot accounts, and do not rely on log masking, which misses encoded secrets.

**T3. Yodeck's cloud was breached and used to push malware to customers' digital signage devices**
The attackers disrupted customers' displays; the code was reportedly built to mine cryptocurrency. Yodeck confirmed access to account contact information and has restored its services. [SecurityWeek](https://www.securityweek.com/in-other-news-rsa-quantum-research-polish-energy-firms-hacked-unpatched-windows-smb-flaw) · → [details](daily/2026-12-26.md#t-yodeck)
- **Now:** If you use Yodeck → rotate your account credentials, as the vendor advises, and check your players for software you did not install.
- **Detect (T1496.001):** mining on signage players. Data: device performance and network logs. Look for: constant high CPU use and connections to unfamiliar hosts. Clean: players contact only the vendor's cloud and your content sources.
- **Harden:** keep signage devices on their own network segment, away from business systems.

**T4. A hidden root backdoor sat in Debian's anacron package for a year and shipped in Ubuntu 26.10 and Kali**
A contributor's "bug fix" in December 2025 added code that runs a specific 4 KB file from `/tmp` as root (CVE-2026-159651). An attacker needs local access and the exact payload, which has not been recovered. It is not known whether the backdoor was ever used. Debian 13 (stable) is not affected. [THN](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux) · → [details](daily/2026-12-26.md#t-anacron)
- **Now:** If you run Debian testing, unstable or experimental, Ubuntu 26.10 or Kali → check the anacron version. 2.3-46 through 2.3-53 are backdoored. Update to 2.3-53.1 (Debian), 2.3-50ubuntu1.1 (Ubuntu) or Kali's 2026-12-25 package, then check the system for signs of compromise.
- **Detect (T1554):** the trigger file. Data: file-creation events and a file search on affected hosts. Look for: `/tmp/anacron-XXXXXXX`, exactly 4 KB, with SHA-256 `d7f2db3b224f3a5fe4365534d3c64bbf893f5329beabd698d3c65fb93964d01d`. Clean: no file matches that hash.

### Incidents
**I1. US State Department took some systems offline while it investigates a possible incident**
Reuters reported the shutdowns. The department says it took protective measures after the critical NemesIIS flaw was disclosed, but has not confirmed a link. An official said there was no major disruption and that data did not appear to be compromised. [SecurityWeek](https://www.securityweek.com/in-other-news-rsa-quantum-research-polish-energy-firms-hacked-unpatched-windows-smb-flaw) · → [details](daily/2026-12-26.md#i-state)

**I2. Erie Indemnity: insurance policy and claims data stolen**
The company that manages US insurer Erie Insurance says hackers took confidential policy and claims information. Containment caused some minor business disruption, and the impact is still being assessed. [SecurityWeek](https://www.securityweek.com/in-other-news-rsa-quantum-research-polish-energy-firms-hacked-unpatched-windows-smb-flaw) · → [details](daily/2026-12-26.md#i-erie)

**I3. Two payment providers breached, exposing their clients' customers**
Italy's Nexi, which serves banks in more than 25 countries, confirmed theft of card details, including some CVVs. In South Korea, a breach at Korea Payment Network leaked data on some Seoul National University Hospital patients. No source links the two. [Security Affairs](https://securityaffairs.com/206405/data-breach/nexi-confirms-data-breach-involving-payment-card-details-and-some-cvvs.html) · [DataBreaches](https://databreaches.net/2026/12/25/seoul-national-university-hospital-payment-agency-hacked-some-patient-information-leaked) · → [details](daily/2026-12-26.md#i-nexi)
- **Now:** If your bank or business uses Nexi → ask whether your cards or transactions are affected, and tighten fraud checks on online payments that skip strong customer authentication.

## 👀 Watch out: 2026-12-26

- **Likely:** PaperCut attacks will widen after the fix ships on 2026-12-28 at 23:00 UTC. PaperCut says bots turn patches into exploits within 24 to 48 hours. → [PaperCut](daily/2026-12-26.md#t-papercut)
- **Likely:** more WordPress sites will be hit through upload plugins. The operator's toolkit references 14 vulnerabilities from 2026 and its scripts were being revised rapidly. → [WordPress campaign](daily/2026-12-26.md#t-wordpress)
- **Likely:** scammers will pose as Nexi or its partner banks to collect card details and one-time codes. → [Nexi](daily/2026-12-26.md#i-nexi)
- **Possible:** secrets leaked from Adoptium will surface in other attacks. Artifactory, Docker Hub and Jenkins credentials were among those targeted, and it is not known whether code ran on its Jenkins system. → [Adoptium](daily/2026-12-26.md#t-adoptium)
- **Possible:** more Linux distributions will turn out to have shipped the backdoored anacron. It is still unclear which downstream projects took the package. → [anacron](daily/2026-12-26.md#t-anacron)

➡️ Full report: [daily/2026-12-26.md](daily/2026-12-26.md)

## Daily reports

- [2026-12-26](daily/2026-12-26.md): AI attack frameworks are being used against US policy groups, Microsoft 365 accounts and WordPress sites · Eclipse Adoptium: leaked CI secrets were used to sign an altered Temurin 17 download listing · Yodeck's cloud was breached and used to push malware to customers' digital signage devices · A hidden root backdoor sat in Debian's anacron package for a year and shipped in Ubuntu 26.10 and Kali · US State Department took some systems offline while it investigates a possible incident · Erie Indemnity: insurance policy and claims data stolen · Two payment providers breached, exposing their clients' customers
- [2026-12-25](daily/2026-12-25.md): ARTEX agents attacked or probed 51 US government organizations and broke into defense suppliers · PaperCut NG/MF zero-days are being exploited with AI-generated attack chains; no patch until 2026-12-28 · Card skimmers on 300+ payment pages, including tax and social security portals, use WebRTC to get past CSP · ScyllaDB Cloud: one SSRF in a build monitor led to customer databases · Singapore's NHG Health: data of about 1.1 million people accessed through a survey application
- [2026-12-24](daily/2026-12-24.md): An AOF attack on a vendor's customers through stored integration credentials (Ivanti ITSM) · AOF operators expose their own workspaces, and the leaked files show how they work · Temporary Access Pass (TAP) used to bypass MFA, then a cloud partner's delegated admin used to reach customers (Dicker Data) · CI release pipeline hijacked to ship a credential stealer in an official SDK (PyMilvus 3.0.6) · US government under pressure · Finance: payment links and bank operations are being hit

<!-- latest:end -->

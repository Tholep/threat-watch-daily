# threat-watch-daily

Daily cyber threat intelligence watch, generated automatically at 10:00 (UTC+7).

Each report (`daily/YYYY-MM-DD.md`) covers:

- **Must know**: the few items that matter most, with what to do now, how to detect it and how to harden.
- **Watch out**: likely / possible developments.
- **Tradecraft**: agentic offensive frameworks (AOF watch), attacker tools, techniques grouped by MITRE ATT&CK, vulnerabilities exploited in the wild.
- **Incidents**: compromises affecting government, finance and a watchlist of widely used vendors and platforms, plus ransomware leak-site claims.

Every entry links its public source. Reports are drafted by an AI pipeline from public news, vendor research, ransomware.live and GitHub; ATT&CK mappings are analyst-assigned. Ransomware leak-site entries are *claims*, not confirmed breaches. Verify before acting.

<!-- latest:start -->

## 🔴 Must know: 2026-12-27

### Tradecraft
**T1. Orlando Health confirms ARTEX was behind the attack that put its hospitals back on paper**
The Florida health system took IT systems offline on the evening of 2026-12-20. On 2026-12-26 it said it believes the attack is contained, but electronic health records are still down and recovery could take days to several weeks. The entry point is not disclosed, nor whether data was taken. [BleepingComputer](https://www.bleepingcomputer.com/news/security/orlando-health-confirms-ai-powered-artex-cyberattack) · [Security Affairs](https://securityaffairs.com/206556/ai/orlando-health-confirms-artex-ai-cyberattack-behind-hospital-it-outage.html) · → [details](daily/2026-12-27.md#t-orlando)
- **Now:** If isolating a host or disabling an account needs manual approval → pre-authorize it for high-confidence alerts. The FBI has urged automated incident response because of the speed of these attacks.
- **Detect (T1190):** exploit attempts at machine speed. Data: web server, WAF and endpoint logs. Look for: thousands of varied exploit attempts within minutes, the pattern ThreatLocker describes in the current wave. Clean: approved scanners run from known addresses at planned times.
- **Harden:** restrict access to network ports, and rehearse working on paper for weeks, not hours.

**T2. AI-driven attacks hit more than 50 Chinese payment firms and issued fraudulent transfers**
Caixin, citing industry sources, says attackers broke in through flaws in ERP and office automation systems. They then changed system code and abused direct bank connections to send transfer orders. One firm reportedly lost several million yuan; the latest wave was on the evening of 2026-12-24. [Security Affairs](https://securityaffairs.com/206545/hacking/ai-powered-cyberattacks-hit-more-than-50-chinese-payment-firms.html) · → [details](daily/2026-12-27.md#t-cnpay)
- **Now:** If your ERP sends payments straight to a bank → require a second approval outside the ERP, allow only listed beneficiaries and set transfer limits. ERP maker Kingdee reportedly recommends these steps, and suspending the direct connection if necessary.
- **Detect (T1657):** transfers that skipped the normal process. Data: ERP approval records, bank interface logs, bank statements. Look for: transfer orders with no matching approval, new beneficiaries, activity on evenings or holidays. Clean: every bank order matches an approved ERP payment.
- **Detect (T1565):** altered ERP or office automation code. Data: file-integrity and deployment records. Look for: application files changed outside a release. Clean: every change maps to a deployment.

**T3. WebRTC card skimmers: Supré and five Electrolux Australia stores are new victims**
Supré says more than 32,000 customers may have had card data stolen between 2026-11-10 and 2026-12-24. That skimmer is attributed to KghRtc (QuickFetch), which spreads by altering scripts from third-party vendors. A separate skimmer, RTCGnaw, ran on the Electrolux stores for about four months. New since the last report: these victims, a longer list of affected vendors, and a WebSocket fallback. [THN](https://thehackernews.com/2026/12/webrtc-skimmer-may-have-stolen-32000.html) · → [details](daily/2026-12-27.md#t-kghrtc)
- **Now:** If your site loads scripts from Clarip, OneLink, NextBee, Adora POS, ArrowPOS, SeatEngine, Queue-Fair, UserWay, SkyGlue, Preciso or NuCitrus → compare them with a known good copy and remove them from checkout pages.
- **Detect (T1056.003):** a checkout page that opens hidden channels. Data: a scripted test checkout with browser network capture. Look for: WebRTC connections, WebSocket paths ending in your own hostname, image requests such as `/media/cache/<date>/pixel.gif`, or a false "card was declined" message before the real payment form. Clean: a checkout page contacts only your site and the payment processor.
- **Harden:** keep third-party tags, including Google Tag Manager containers, off payment pages.

**T4. Lazarus's rewritten BLINDINGCAN does reconnaissance that process logs cannot see**
New detail on the intrusion in Japan covered on 2026-12-26: the backdoor has its own versions of 23 Windows tools, including `whoami`, `netstat` and `schtasks`. It starts no new processes for them, so process-creation logs show nothing. [Security Affairs](https://securityaffairs.com/206492/cyber-warfare-2/lazarus-rewrites-blindingcan-backdoor-after-intrusion-in-japan.html) · → [details](daily/2026-12-27.md#t-blindingcan)
- **Now:** If you hunt for Lazarus → search for `coolinfo[.]online` and `directormanage[.]site`, a service named `WmdmPmSp`, and files `C_27098.NLS` to `C_27102.NLS`.
- **Detect (T1574.001):** DLL sideloading. Data: image-load and file-creation events. Look for: a signed Microsoft executable running from a folder named OpenAI, DnsCache or LINE and loading a DLL from that folder. Clean: Windows executables run from System32 and load their DLLs there.
- **Harden:** do not rely on command-line logging alone; collect image-load, service-creation and network events too.

### Incidents
**I1. Two vendor breaches reached their customers: Coinbase through AU10TIX, a US school district through Apptegy**
A cyberattack at identity verification provider AU10TIX exposed Coinbase customers' names, government ID information and links to their verification images. Separately, an outsider got into the web forms of Charles County Public Schools through its website platform; the district found no personal data in the 16 submissions it reviewed. No source links the two. [BleepingComputer](https://www.bleepingcomputer.com/news/security/coinbase-confirms-christmas-day-exploit-after-80-million-in-crypto-withdrawals) · [DataBreaches](https://databreaches.net/2026/12/26/charles-county-schools-apptegy-hack-touched-web-forms-used-by-school) · → [details](daily/2026-12-27.md#i-au10tix)
- **Now:** If you use AU10TIX or Apptegy → ask whether your data was accessed, and which records or form submissions the vendor still holds.
- **Harden:** set short retention periods for ID images and form data held by vendors.

## 👀 Watch out: 2026-12-27

- **Likely:** more companies with direct ERP-to-bank connections will report fraudulent transfers. The full list of affected firms is not public, and the last wave was only three days ago. → [Chinese payment firms](daily/2026-12-27.md#t-cnpay)
- **Likely:** more shops will be found carrying WebRTC skimmers. One altered vendor script reaches many sites, and at least two groups are active. → [KghRtc](daily/2026-12-27.md#t-kghrtc)
- **Likely:** scammers will pose as Coinbase support, using leaked ID details and news of the theft. → [Coinbase and AU10TIX](daily/2026-12-27.md#i-au10tix)
- **Possible:** Orlando Health will later confirm data theft. It has not said whether patient or employee data was accessed. → [Orlando Health](daily/2026-12-27.md#t-orlando)
- **Possible:** attackers will adapt the public Linux TCP exploit to other kernels. The demo covers one old kernel and depends on winning a race, so this takes work. → [Linux TCP](daily/2026-12-27.md#t-tcp)

➡️ Full report: [daily/2026-12-27.md](daily/2026-12-27.md)

## Daily reports

- [2026-12-27](daily/2026-12-27.md): Orlando Health confirms ARTEX was behind the attack that put its hospitals back on paper · AI-driven attacks hit more than 50 Chinese payment firms and issued fraudulent transfers · WebRTC card skimmers: Supré and five Electrolux Australia stores are new victims · Lazarus's rewritten BLINDINGCAN does reconnaissance that process logs cannot see · Two vendor breaches reached their customers: Coinbase through AU10TIX, a US school district through Apptegy
- [2026-12-26](daily/2026-12-26.md): AI attack frameworks are being used against US policy groups, Microsoft 365 accounts and WordPress sites · Eclipse Adoptium: leaked CI secrets were used to sign an altered Temurin 17 download listing · Yodeck's cloud was breached and used to push malware to customers' digital signage devices · A hidden root backdoor sat in Debian's anacron package for a year and shipped in Ubuntu 26.10 and Kali · US State Department took some systems offline while it investigates a possible incident · Erie Indemnity: insurance policy and claims data stolen · Two payment providers breached, exposing their clients' customers
- [2026-12-25](daily/2026-12-25.md): ARTEX agents attacked or probed 51 US government organizations and broke into defense suppliers · PaperCut NG/MF zero-days are being exploited with AI-generated attack chains; no patch until 2026-12-28 · Card skimmers on 300+ payment pages, including tax and social security portals, use WebRTC to get past CSP · ScyllaDB Cloud: one SSRF in a build monitor led to customer databases · Singapore's NHG Health: data of about 1.1 million people accessed through a survey application
- [2026-12-24](daily/2026-12-24.md): An AOF attack on a vendor's customers through stored integration credentials (Ivanti ITSM) · AOF operators expose their own workspaces, and the leaked files show how they work · Temporary Access Pass (TAP) used to bypass MFA, then a cloud partner's delegated admin used to reach customers (Dicker Data) · CI release pipeline hijacked to ship a credential stealer in an official SDK (PyMilvus 3.0.6) · US government under pressure · Finance: payment links and bank operations are being hit

<!-- latest:end -->

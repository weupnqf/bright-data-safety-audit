# Is Bright Data Safe? Audits, Data Practices, KYC Friction, and What $8.40/GB Actually Buys (Full Plan Comparison)

Bright Data is a legitimate, audited proxy and web data provider. It holds ISO/IEC 27001:2022, 27017 and 27018 certificates valid into 2028, a SOC 2 Type II report audited by Deloitte covering June 2024 through May 2025, and it paid for an independent penetration test in May–June 2025 in which every Critical and High finding was fixed and retested. The harder question is whether it is safe for what you are about to do with it, because using Bright Data means handing over a business licence, a personal ID and a card before you can send a single request. Residential traffic lists at $8.40/GB pay-as-you-go; 10 dedicated datacenter IPs start at $22/month.

Below is what the certificates actually cover, how the network is built, what the company does with data about you, how long KYC takes, and where the bill gets uncomfortable.

> **Quick pick for most readers:** start on pay-as-you-go datacenter traffic at $0.60/GB, or 10 shared datacenter IPs at $14/month if you need fixed IPs. Move to residential only when a target blocks datacenter ranges, and then the smallest sensible commitment is $499/month for 141GB. 👉 [See Bright Data's current plans and pricing](https://get.brightdata.com/1i6720kvc3fm)

## All Bright Data plans side by side

List prices below, no promotions applied. Bright Data runs half-off deals regularly, especially on residential, so treat the numbers as the ceiling you should budget for rather than the best case.

| Plan | What you get | List price | Billing | Get it |
| --- | --- | --- | --- | --- |
| Datacenter, dedicated | 10 to 1,000+ dedicated IPs | $22/mo for 10; $1,300/mo for 1,000 | Monthly, 100GB per IP fair use | [Open dedicated datacenter](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter, shared | 10 to 1,000+ shared IPs | $14/mo for 10; $900/mo for 1,000 | Monthly, 100GB per IP fair use | [Open shared datacenter](https://get.brightdata.com/1i6720kvc3fm) |
| Pay-as-you-go datacenter | Rotating shared pool of roughly 40,000 IPs | $0.60/GB | Usage-based | [Open pay-as-you-go](https://get.brightdata.com/1i6720kvc3fm) |
| ISP (static residential) | 1.3M+ static IPs, country targeting, SOCKS5 | Quoted per IP at signup | Monthly | [Open ISP proxies](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, pay-as-you-go | Rotating pool, 195 countries, ASN/city/ZIP targeting | $8.40/GB | Usage-based | [Open residential](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, 141GB | 141GB per month | $499/mo (about $3.54/GB) | Monthly commitment | [Open the $499 tier](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, 332GB | 332GB per month | $999/mo (about $3.01/GB) | Monthly commitment | [Open the $999 tier](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, 798GB | 798GB per month | $1,999/mo (about $2.51/GB) | Monthly commitment | [Open the $1,999 tier](https://get.brightdata.com/1i6720kvc3fm) |

Three things the table does not show.

The word "unlimited" on the datacenter page is not unlimited. The fair use policy caps each IP at **100GB per month**, and that applies to dedicated and shared proxies alike. Overages are billed separately.

Mobile proxies are gone. Bright Data stopped offering them, and PCMag marked the service down a star partly for that reason. If your use case needs mobile IPs, this is the wrong vendor.

Residential pool size depends on who is counting. PCMag's review page lists 400M+ residential IPs across 195 countries; Bright Data's own answers and blog posts cite 150M+ across all proxy types combined. The two numbers are not on the same basis, so plan around the targeting options (country, state, city, ZIP, ASN) rather than a headline IP count.

## The certificates, and what they actually certify

Three ISO certificates are current, and the certificate numbers and expiry dates are published.

ISO/IEC 27001:2022, certification number 1126059 - SII–QCD (ANAB Accredited), valid until **11 August 2028**. ISO/IEC 27017:2015 for cloud security controls, number 1125290, valid until **13 July 2028**. ISO/IEC 27018:2019 for protection of personally identifiable information in public clouds, number 1125291, same expiry. The scope statement is unusually specific for a proxy company: it names "a public web data collection platform designed for high-scale collection, automation, and AI agent / RAG systems for web data access," which explicitly covers the MCP Server and Browser API.

SOC 2 Type II covers **1 June 2024 to 31 May 2025** and is audited by Deloitte Global Network, but you have to sign an NDA to read it. The SOC 3 report is public, issued by Brightman Almagor Zohar & Co. (a Deloitte member firm) for the same window, covering security, availability, confidentiality and privacy. The opinion language is the standard one: controls were "effective… to provide reasonable assurance that Bright Data's service commitments and system requirements were achieved." Bright Data is also listed in the CSA STAR registry.

The penetration test is the most concrete item. Skylight Cyber Security Pty Ltd tested and reviewed source code in **May–June 2025** across the control panel and public APIs, datacenter, residential and ISP proxies, SERP and Web Unlocker APIs, Web Scraper IDE and marketplace, Web Archive API, and the dataset marketplace. Three threat scenarios were modelled: an unauthenticated attacker taking down the platform, a malicious administrator attacking from inside, and an unauthorised account or proxy abuse. Bright Data says every Critical and High finding was remediated and retested. There is also a long-running private bug bounty plus a public vulnerability reward programme.

Underneath that: TLS 1.3 in transit (1.2 minimum), AES-256 at rest, salted password hashes, full backups every five minutes with daily AWS snapshots and copies in Azure, multi-AZ AWS hosting, a disaster recovery site in AWS EU, mandatory MFA for employees touching AWS, and least-privilege IAM with periodic access reviews. Compliance claims cover GDPR, CCPA, the UK Data Protection Act, Virginia's privacy law and Israel's 1981 Privacy Protection Law; PCI DSS is listed as in progress.

One asymmetry worth noticing. Employee access to production is heavily gated, but your own account security is a password of at least eight characters plus email verification. If you are the one holding scraped datasets, enable whatever you can on your side.

## Why the network is hard to repurpose for attacks

Bright Data published a technical rebuttal in August 2026, signed by CTO Efim Dimenstein, addressed to security researchers. Treat it as the vendor's own account. The mechanisms it describes are the kind of thing you can check in the SDK and documentation, and some of them explain why residential proxy networks attract abuse claims in the first place.

The architecture is **peer-server-peer, not peer-to-peer**. Every request terminates at Bright Data's infrastructure before being routed onward, so one peer device never connects directly to another and cannot see another participant's files, traffic or machine. That single design choice is what makes the rest enforceable: only whitelisted domains are reachable, only HTTP/HTTPS is permitted (every other port is blocked at the protocol level, which rules out arbitrary TCP, SSH tunnelling and raw sockets), and rate limiting blocks brute-force and credential-stuffing patterns.

Private-network access is blocked four times over. Plain IP requests are refused outright. Backend servers hold IPv4 and IPv6 blacklists covering 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 and equivalents, applied **after** DNS resolution so a public-looking hostname cannot resolve to an internal address and slip through. The SDK independently enforces the same blacklist, so bypassing one layer does not bypass the other. On Android, the OS itself blocks local and private IP targeting. A customer cannot use the network to reach someone's home router or printer.

User-Agent strings prove nothing either way. Malware can label its traffic as Hola or Bright Data exactly as easily as it can label it as Chrome, because UA strings are unauthenticated and trivially rewritten. Familiar names inside malicious traffic describe the attacker's tradecraft, not the impersonated product's design.

Bright Data also cites testing by Spur Intelligence Labs which, in the company's telling, found its proxy layer immune to lateral-network-access vulnerabilities that affected other providers, specifically because competitors do not implement this kind of layered blocking. That is a vendor's summary of someone else's research, not an independent conclusion you can read in full.

## Where the residential IPs come from, and what happens to data about you

These are two different questions and most reviews collapse them into one.

On sourcing, Bright Data's answer to PCMag was that residential IPs come through an SDK embedded in partner apps, activated only after the user gives "active and informed consent" via a clear consent screen, with a two-click exit and a reward for opting in. The company says it does not collect end-user data and that the programme complies with GDPR and CCPA.

On you, the customer, there is a genuine conflict between the company's documents and a recent independent review, and it is worth reading both before you upload a business licence.

PCMag's November 2026 review found the privacy policy readable and the GDPR/CCPA compliance claims solid, then flagged that a section on "sold data identifiers" contradicts Bright Data's earlier position that it does not sell personal information. The review also noted that the company gathers information about customers from open web sources, including employment history, and called that collection excessive for a service that does not need it to function. PCMag docked a star and gave its enterprise Editors' Choice to Oxylabs instead, citing stronger privacy protection and better value. The reviewer declined to test parts of the service because KYC would mean handing extensive personal data to a company whose policy describes collecting customer data from the open web.

Bright Data's security documentation states plainly that it "does not sell or license customer data to any third party." When PCMag raised the contradiction, a representative said the sold-identifiers section refers to personal information that is publicly available on the web, that anyone whose email is associated with a collected name gets a message and can have the record removed, and that the company complies with GDPR and CCPA.

Both statements can be true at once because they are about different objects: your account and billing data, which the company says it does not sell, and publicly available personal information about people in general, which its policy describes handling in ways that include sale. If the distinction matters to your legal team, read the policy yourself and read the service-specific terms, because two independent reviews of those terms flag a clause letting Bright Data retain data clients collect and use it for its own purposes.

What you can act on: fill in only the fields KYC actually requires, use the company's check-your-data page to see what it holds about you, and send a deletion request by email. The policy is reviewed annually and deletion requests are accepted at any time.

## KYC is the part that actually slows you down

Verification is mandatory and there are no exceptions, including for product testing. PCMag hit a certificate error on a test account and was told to complete KYC first. Expect **one to two business days**, which has to go into your project schedule rather than being discovered on launch day.

The process is not a checkbox. PCMag was asked for a copy of its parent company's business licence plus personal identity information. Bright Data's network documentation lists per-customer KYC as a difference between its "virtual ISP" and a normal ISP, and adds that if a customer starts targeting domains not declared during KYC, it triggers a compliance alert. Residential access is tied to the use case you were approved for; requests to search engines get routed to the SERP API instead of a residential peer, government sites are blocked on every network, and only ports 80 and 443 plus a short list are open by default, with anything else requiring compliance review.

If you are buying for a registered company and can produce the paperwork, this is a delay rather than an obstacle. If you are an individual developer experimenting on a side project, plan for the residential side to be closed to you.

👉 [Start a Bright Data account and begin the KYC step](https://get.brightdata.com/1i6720kvc3fm)

## The real cost, and who should not buy this

The gap between pay-as-you-go and commitment pricing is large enough to change your architecture. Residential lists at $8.40/GB on demand. The three monthly tiers work out to roughly $3.54, $3.01 and $2.51 per GB if you divide list price by included volume, so the largest commitment costs about 30% of the on-demand rate per gigabyte.

That discount only pays if you actually burn the volume. Unused commitment does not roll over: a $499 plan used for 50GB still costs $499. Break-even against $8.40/GB sits near 60GB of monthly residential traffic on the entry tier, and near 100GB on the top tier. Below that, pay-as-you-go is cheaper even at the higher unit price. Promotions complicate the maths further. Half-off residential deals are common, but when one expires the list price applies and the gigabytes included in each plan effectively halve, so build the budget on list price and treat the discount as a bonus month.

Payment methods: Alipay, credit cards, Google Pay, PayPal, Payoneer and wire transfer. No cryptocurrency and no anonymous payment of any kind, which rules Bright Data out for anyone whose requirement is untraceable billing. One review of the terms also notes a $150 handling fee for unjustified chargebacks, so dispute a charge only if you are sure.

There is a free trial, and the API products come with 5,000 free credits a month without a card (proxies excluded). What does not exist publicly is a refund window. Subscription fees are described in the master service agreement, as quoted by two separate third-party reviews, as non-cancelable and non-refundable, and refund policy is the single most consistent theme in the negative reviews PCMag summarised. Test on the trial and on small pay-as-you-go volume before you sign a monthly commitment.

Skip Bright Data entirely if you need a few hundred page loads, have a budget in the tens of dollars, need mobile IPs, or require anonymous payment. A shared datacenter plan at $14/month or a $0.60/GB pool is the sensible entry point for everything else.

## How it compares on price

PCMag gave its enterprise Editors' Choice to Oxylabs, citing stronger privacy protections and better value, so the comparison is worth two minutes. On datacenter proxies, Oxylabs lists 3 dedicated IPs at $6.75/month and 1,000 at $1,200/month against Bright Data's $22 and $1,300. On shared datacenter, Oxylabs offers up to five IPs free and charges $12/month, with 1,000 at $750/month against Bright Data's $14 and $900. Bright Data's case rests on the size and targeting of its residential pool, its audit trail, and the breadth of its scraping APIs rather than on being the cheapest per IP.

## Picking a plan

Match the plan to the blocking behaviour you actually hit, not to the biggest pool on the marketing page.

Scraping public pages, product listings or SERPs at moderate volume: pay-as-you-go datacenter at $0.60/GB. You will not notice the difference until a target starts rejecting datacenter ranges.

Needing stable IPs for logins, price checks or QA: ISP static residential, priced per IP at signup.

Targets already blocking datacenter traffic: residential, but start on $8.40/GB pay-as-you-go until you can measure monthly consumption, then move to the $499 tier only if you are clearing roughly 60GB or more.

Regulated industry or a procurement team that needs vendor due diligence: request the SOC 2 Type II under NDA and read the ISO scope statement, both of which name the specific products covered.

Two things to settle before you pay. Have the business licence and personal ID ready, and assume two working days of waiting. And check that your target domains and use case will survive KYC review, since undeclared domains trigger a compliance alert and residential access stays limited to the use case you were approved for.

👉 [Open Bright Data's pricing page and pick the smallest tier that covers your monthly gigabytes](https://get.brightdata.com/1i6720kvc3fm)

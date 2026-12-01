# Awesome Cybersecurity Datasets [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Evaluating threat detection, intrusion analysis, and security defenses using empirical network, host, malware, and vulnerability data.

## Contents

- [Network Traffic](#network-traffic)
- [Malware](#malware)
- [Software and Supply Chain Vulnerabilities](#software-and-supply-chain-vulnerabilities)
- [Web Applications](#web-applications)
- [URLs and Domains](#urls-and-domains)
- [Host and Cloud Telemetry](#host-and-cloud-telemetry)
- [Email, Phishing, and Credentials](#email-phishing-and-credentials)
- [Generative AI and LLM Security](#generative-ai-and-llm-security)
- [IoT and ICS Security](#iot-and-ics-security)
- [Threat Intelligence and Incident Data](#threat-intelligence-and-incident-data)
- [Deepfake and Synthetic Media](#deepfake-and-synthetic-media)

## Network Traffic

- [AWID](https://icsdweb.aegean.gr/awid/) - Labeled 802.11 Wi-Fi MAC-layer frame captures covering WEP/WPA attacks and rogue access points.
- [LANL Multi-Source Cyber-Security Events](https://csr.lanl.gov/data/cyber1/) - Fifty-eight consecutive days of de-identified authentication, process, flow, and DNS events from Los Alamos National Laboratory.
- [LANL Authentication Associations](https://csr.lanl.gov/data/auth/) - Nine continuous months encompassing over 708 million enterprise user-to-computer authentication events.
- [Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/index.html) - Network intrusion, DDoS, botnet, and encrypted traffic captures for intrusion detection evaluation.
- [KDD Cup 1999](https://archive.ics.uci.edu/dataset/130/kdd+cup+1999+data) - Network intrusion detection records simulating attacks inside a military network environment.
- [NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html) - Deduplicated refinement of KDD Cup 1999 records for balanced intrusion classifier evaluation.
- [CTU-13](https://www.stratosphereips.org/datasets-ctu13/) - Thirteen labeled packet captures combining real botnet command-and-control, normal user, and background traffic.
- [NETRESEC Public PCAP Files](https://www.netresec.com/index.ashx?page=PcapFiles) - Packet captures spanning network forensics, ICS/SCADA protocols, and packet injection attacks.
- [UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset) - Hybrid network intrusion traffic with 49 extracted flow features across nine attack categories.

## Malware

- [EMBER2024](https://github.com/FutureComputing4AI/EMBER2024) - Static feature vectors, metadata, and labels for over 3.2 million files across six executable formats.
- [SOREL-20M](https://github.com/sophos/SOREL-20M) - Nearly 20 million Windows PE feature vectors, disarmed samples, and detection metadata.
- [BODMAS](https://whyisyoung.github.io/BODMAS/) - Timestamped Windows PE malware feature vectors curated for concept drift and temporal analysis.
- [Malware Families Catalog](https://malware-families-catalog.systemhelpdesk.com/) - Structured records for 2,982 malware families and detection labels with MITRE ATT&CK mappings in JSONL, CSV, and Parquet.
- [MalwareBazaar](https://bazaar.abuse.ch/) - Daily malware binary samples, cryptographic hash telemetry, and family classifications.
- [MalShare](https://malshare.com/) - Open archive providing API access to live malicious binaries and daily hash feeds.
- [theZoo](https://github.com/ytisf/theZoo) - Categorized malware binaries and source code preserved for reverse engineering analysis.
- [Stratosphere IPS Captures](https://www.stratosphereips.org/datasets-overview/) - Longitudinal network behavioral captures of real malware execution alongside benign baseline traffic.
- [Microsoft Malware Classification](https://www.kaggle.com/c/malware-classification/data) - Disassembled hexadecimal byte representations and assembly call traces across nine Windows malware families.

## Software and Supply Chain Vulnerabilities

- [National Vulnerability Database Feeds](https://nvd.nist.gov/vuln/data-feeds) - Structured JSON feeds of published CVE records with CVSS scores, CWE classifications, and CPE configurations.
- [Juliet Test Suite](https://samate.nist.gov/SARD/test-suites/112) - Over 60,000 synthetic C/C++ and Java test cases spanning 118 CWE categories from NIST.
- [OSV](https://osv.dev/) - Distributed vulnerability records mapping affected version ranges across open-source package ecosystems.
- [OpenSSF Malicious Packages](https://github.com/ossf/malicious-packages) - OSV-formatted reports of verified malicious packages and typosquatting campaigns across npm, PyPI, crates.io, and RubyGems.

## Web Applications

- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) - Web application exploitation payloads and bypass strings across SQL injection, XSS, SSRF, and path traversal.
- [Web Attack Payloads](https://github.com/foospidy/payloads) - Aggregated web exploitation payload files compiled from fuzzing and security testing collections.
- [FWAF HTTP Queries](https://github.com/faizann24/Fwaf-Machine-Learning-driven-Web-Application-Firewall) - Labeled benign and malicious HTTP request strings for training web application firewall classifiers.
- [Stanford Internet Research Data Repository](https://scans.io/) - Internet-wide IPv4 host scans, TLS certificate censuses, and protocol handshake snapshots.
- [AZSecure Data Portal](https://www.azsecure-data.org/get-data.html) - Academic collections covering underground security forums, phishing pages, and dark web artifacts.

## URLs and Domains

- [UCSD Malicious URLs](https://www.sysnet.ucsd.edu/projects/url/) - Lexical and host-based feature vectors across 2.4 million benign and malicious URLs.
- [Feodo Tracker](https://feodotracker.abuse.ch/) - Blocklists and network indicators tracking active botnet command-and-control servers.
- [URLhaus](https://urlhaus.abuse.ch/api/) - Downloadable CSV and JSON feeds of URLs actively distributing malware.
- [Tranco List](https://tranco-list.eu/) - Manipulation-resistant domain popularity rankings aggregating telemetry across global DNS resolvers.
- [OpenDNS Public Domain Lists](https://github.com/opendns/public-domain-lists) - Sampled top-10,000 and random domain name lists derived from global recursive DNS queries.
- [StopForumSpam](https://www.stopforumspam.com/downloads) - Downloadable archives of IP addresses, domains, and email patterns linked to automated web abuse.

## Host and Cloud Telemetry

- [OTRF Security Datasets](https://github.com/OTRF/Security-Datasets) - Pre-recorded Windows, Linux, AWS, and Azure security event logs generated from simulated adversary techniques.
- [Splunk Attack Data](https://github.com/splunk/attack_data) - Endpoint, cloud, and network log captures recorded from atomic adversary simulations.
- [Public Security Log Sharing](https://log-sharing.dreamhosters.com/) - Unsanitized system, firewall, web server, and intrusion detection log samples from compromised and production hosts.
- [Aktaion2 Data](https://github.com/jzadeh/aktaion2) - Multi-signal host and network behavioral traces for intrusion detection modeling.
- [DDS Honeypot Collection](https://datadrivensecurity.info/blog/pages/dds-dataset-collection.html) - Multi-region AWS honeypot connection logs and domain generation algorithm classification tables.
- [SecRepo](https://www.secrepo.com/) - Curated archive of network logs, malware indicators, DNS captures, and system event samples.

## Email, Phishing, and Credentials

- [Enron Email Corpus](https://www.cs.cmu.edu/~enron/) - Half a million corporate emails from Enron senior management used for digital forensics and insider-threat analysis.
- [SpamAssassin Public Corpus](https://spamassassin.apache.org/old/publiccorpus/) - Labeled spam and benign email messages with full SMTP headers for filter evaluation.
- [UCI Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing+websites) - Feature matrix of 11,055 labeled phishing and legitimate websites across 30 structural attributes.
- [PhishTank](https://phishtank.org/) - Community-verified feed of active phishing URLs with target brand metadata and verification timestamps.
- [OpenPhish](https://openphish.com/) - Automated phishing intelligence feed tracking zero-day credential harvesting infrastructure.
- [Credit Card Fraud Transactions](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) - Anonymized PCA-transformed European credit card transactions containing 492 labeled frauds out of 284,807 records.
- [SecLists](https://github.com/danielmiessler/SecLists) - Breached password frequency lists, usernames, fuzzing payloads, and web discovery wordlists.
- [Pwned Passwords](https://haveibeenpwned.com/Passwords) - Cryptographically hashed corpus of hundreds of millions of compromised passwords exposed in data breaches.

## Generative AI and LLM Security

- [JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) - Standardized adversarial prompt and artifact repository for evaluating LLM jailbreak attacks and defenses.
- [HarmBench](https://github.com/centerforaisafety/HarmBench) - Adversarial behavior prompts and evaluation cases for measuring frontier model refusal robustness.
- [In-the-Wild Jailbreak Prompts](https://github.com/verazuo/jailbreak_llms) - Empirical collection of 15,140 real-world user prompts including 1,405 categorized jailbreak attempts.

## IoT and ICS Security

- [IoT-23](https://www.stratosphereips.org/datasets-iot23) - Twenty malicious and three benign packet captures of real IoT malware executing on smart-home hardware.
- [CICIoT2023](https://www.unb.ca/cic/datasets/iotdataset-2023.html) - Real-time IoT attack traffic featuring 33 attack types executed across a topology of 105 IoT devices.
- [HAI Security](https://github.com/icsdataset/hai) - Industrial control system time-series telemetry from a hardware-in-the-loop turbine, boiler, and water-treatment testbed.
- [WUSTL-IIOT](https://www.cse.wustl.edu/~jain/iiot/) - Industrial IoT testbed network telemetry capturing reconnaissance, command injection, and backdoor attacks.

## Threat Intelligence and Incident Data

- [MITRE ATT&CK STIX Data](https://github.com/mitre-attack/attack-stix-data) - Machine-readable STIX 2.1 bundles mapping enterprise, mobile, and ICS adversary tactics, techniques, and software.
- [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - Machine-readable JSON and CSV feed of CVEs confirmed to be actively exploited in the wild.
- [EPSS](https://www.first.org/epss/) - Daily probability scores estimating the likelihood of wild exploitation for published software vulnerabilities.
- [ThreatFox](https://threatfox.abuse.ch/) - Indicators of compromise linking command-and-control endpoints and payload hashes to malware families.
- [VERIS Community Database](https://github.com/vz-risk/VCDB) - Structured JSON records of thousands of publicly disclosed security incidents encoded in the VERIS schema.
- [CERT Insider Threat Test Data](https://www.sei.cmu.edu/library/insider-threat-test-dataset/) - Synthetic enterprise activity logs modeling data exfiltration, sabotage, and masquerading insider scenarios.

## Deepfake and Synthetic Media

- [DeepfakeBench](https://github.com/SCLBD/DeepfakeBench) - Unified training and evaluation facial manipulation images and videos across standardized detection tasks.
- [FaceForensics++](https://github.com/ondyari/FaceForensics) - One thousand source video sequences manipulated via Deepfakes, Face2Face, FaceSwap, and NeuralTextures.
- [Celeb-DF](https://github.com/yuezunli/celeb-deepfakeforensics) - High-resolution synthetic video forensics sequences containing 590 real celebrity videos and 5,639 deepfakes.

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

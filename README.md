# Awesome Cybersecurity Datasets [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Empirical network captures, malware corpora, security telemetry logs, and vulnerability benchmarks for threat research.

## Contents

- [Network Traffic](#network-traffic)
- [Malware](#malware)
- [Software Vulnerabilities](#software-vulnerabilities)
- [Web Applications](#web-applications)
- [URLs and Domains](#urls-and-domains)
- [Host and Detection Telemetry](#host-and-detection-telemetry)
- [Email, Phishing, and Fraud](#email-phishing-and-fraud)
- [Passwords and Credentials](#passwords-and-credentials)
- [Generative AI and LLM Security](#generative-ai-and-llm-security)
- [Cloud and Container Security](#cloud-and-container-security)
- [Software Supply Chain](#software-supply-chain)
- [Governance and Insider Threat](#governance-and-insider-threat)
- [IoT and ICS Security](#iot-and-ics-security)
- [Threat Intelligence](#threat-intelligence)
- [Deepfake and Synthetic Media](#deepfake-and-synthetic-media)

## Network Traffic

- [AWID](https://icsdweb.aegean.gr/awid/) - Labeled 802.11 wireless MAC-layer frame captures covering WEP/WPA attacks and rogue access points.
- [LANL Multi-Source Cyber-Security Events](https://csr.lanl.gov/data/cyber1/) - Fifty-eight consecutive days of de-identified authentication, process, flow, and DNS events from Los Alamos National Laboratory.
- [LANL Authentication Associations](https://csr.lanl.gov/data/auth/) - Nine continuous months encompassing over 708 million enterprise user-to-computer authentication events.
- [Canadian Institute for Cybersecurity Datasets](https://www.unb.ca/cic/datasets/index.html) - Benchmark network intrusion, DDoS, botnet, and encrypted traffic captures for intrusion detection research.
- [KDD Cup 1999](https://archive.ics.uci.edu/dataset/130/kdd+cup+1999+data) - Foundational network intrusion detection benchmark simulating attacks inside a military network environment.
- [NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html) - Refined version of the KDD Cup 1999 dataset with duplicate records removed for balanced classifier evaluation.
- [2017-SUEE](https://github.com/vs-uulm/2017-SUEE-data-set) - Inbound and outbound HTTP web server traffic mixed with labeled attack traces from Ulm University.
- [CTU-13](https://www.stratosphereips.org/datasets-ctu13/) - Thirteen labeled packet captures combining real botnet command-and-control, normal user, and background traffic.
- [NETRESEC Public PCAP Files](https://www.netresec.com/index.ashx?page=PcapFiles) - Directory of packet captures spanning network forensics, ICS/SCADA protocols, and packet injection attacks.
- [Project Sonar](https://github.com/rapid7/sonar/wiki/UDP) - Internet-wide IPv4 protocol scan telemetry collected across recurring UDP service probes.
- [UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset) - Hybrid network intrusion dataset with 49 extracted flow features across nine attack categories.

## Malware

- [EMBER2024](https://github.com/FutureComputing4AI/EMBER2024) - Static feature vectors, metadata, and labels for over 3.2 million files across six executable formats.
- [SOREL-20M](https://github.com/sophos/SOREL-20M) - Large-scale benchmark of nearly 20 million Windows PE feature vectors, disarmed samples, and detection metadata.
- [BODMAS](https://whyisyoung.github.io/BODMAS/) - Timestamped Windows PE malware feature vectors curated for concept drift and temporal evaluation.
- [Malware Families Catalog](https://malware-families-catalog.systemhelpdesk.com/) - Structured dataset of 2,982 malware families and detection labels with MITRE ATT&CK mappings in JSONL, CSV, and Parquet.
- [MalwareBazaar](https://bazaar.abuse.ch/) - Community repository providing daily malware binary samples, hash telemetry, and family tags.
- [MalShare](https://malshare.com/) - Open malware archive offering researchers API access to live malicious binaries and daily hash feeds.
- [theZoo](https://github.com/ytisf/theZoo) - Repository of categorized malware binaries and source code preserved for reverse engineering analysis.
- [Stratosphere IPS Captures](https://www.stratosphereips.org/datasets-overview/) - Longitudinal network behavioral captures of real malware execution alongside benign baseline traffic.
- [Microsoft Malware Classification Challenge](https://www.kaggle.com/c/malware-classification/data) - Disassembled hexadecimal byte representations and assembly call traces across nine Windows malware families.

## Software Vulnerabilities

- [National Vulnerability Database Feeds](https://nvd.nist.gov/vuln/data-feeds) - Structured JSON feeds of published CVE records with CVSS scores, CWE classifications, and CPE configurations.
- [Juliet Test Suite](https://samate.nist.gov/SARD/test-suites/112) - NIST synthetic benchmark of over 60,000 C/C++ and Java test cases spanning 118 CWE categories.
- [OSV](https://osv.dev/) - Distributed vulnerability database mapping precise affected version ranges across open-source package ecosystems.

## Web Applications

- [PayloadsAllTheThings & Web Attack Payloads](https://github.com/foospidy/payloads) - Aggregated collection of XSS, SQL injection, path traversal, and web exploitation payload corpora.
- [FWAF Machine Learning Dataset](https://github.com/faizann24/Fwaf-Machine-Learning-driven-Web-Application-Firewall) - Labeled corpus of benign and malicious HTTP queries for training web application firewall classifiers.
- [Stanford Internet Research Data Repository](https://scans.io/) - Archive of internet-wide IPv4 host scans, TLS certificate censuses, and protocol handshake snapshots.
- [OpenAppSec WAF Evaluation Dataset](https://github.com/openappsec/openappsec) - HTTP request corpus combining benign web traffic and exploit payloads for benchmarking WAF detection accuracy.
- [Common Crawl](https://commoncrawl.org/get-started) - Petabyte-scale open repository of raw web page crawls, WARC archives, and extracted metadata.
- [AZSecure Data Portal](https://www.azsecure-data.org/get-data.html) - Academic security research collections covering underground forums, phishing pages, and dark web artifacts.

## URLs and Domains

- [UCSD Malicious URLs](https://www.sysnet.ucsd.edu/projects/url/) - Lexical and host-based feature vectors across 2.4 million benign and malicious URLs.
- [Feodo Tracker](https://feodotracker.abuse.ch/) - Continuously updated blocklists and indicators tracking active botnet command-and-control servers.
- [URLhaus](https://urlhaus.abuse.ch/api/) - Real-time feed and downloadable CSV/JSON dumps of URLs actively distributing malware.
- [Tranco List](https://tranco-list.eu/) - Manipulation-resistant domain popularity ranking aggregating telemetry across multiple global resolvers.
- [OpenDNS Public Domain Lists](https://github.com/opendns/public-domain-lists) - Sampled top-10,000 and random domain name lists derived from global recursive DNS resolver queries.
- [StopForumSpam](https://www.stopforumspam.com/downloads) - Downloadable archives of IP addresses, domains, and email patterns associated with automated web abuse.

## Host and Detection Telemetry

- [OTRF Security Datasets](https://github.com/OTRF/Security-Datasets) - Pre-recorded Windows, Linux, AWS, and Azure security event logs generated from simulated adversary techniques.
- [Splunk Attack Data](https://github.com/splunk/attack_data) - Curated datasets of endpoint, cloud, and network telemetry captured from atomic adversary simulations.
- [SigmaHQ Rules](https://github.com/SigmaHQ/sigma) - Open, vendor-agnostic detection rule repository for SIEM log correlation and threat hunting.
- [Public Security Log Sharing](https://log-sharing.dreamhosters.com/) - Unsanitized system, firewall, web server, and intrusion detection log samples from compromised and production hosts.
- [Aktaion2 Data](https://github.com/jzadeh/aktaion2) - Multi-signal host and network behavioral traces for intrusion detection modeling.
- [DDS Honeypot Collection](https://datadrivensecurity.info/blog/pages/dds-dataset-collection.html) - Multi-region AWS honeypot connection logs and domain generation algorithm (DGA) classification tables.
- [SecRepo](https://www.secrepo.com/) - Curated archive of network logs, malware indicators, DNS captures, and system event samples.

## Email, Phishing, and Fraud

- [Enron Email Corpus](https://www.cs.cmu.edu/~enron/) - Half a million corporate emails from Enron senior management used for digital forensics and insider-threat research.
- [SpamAssassin Public Corpus](https://spamassassin.apache.org/old/publiccorpus/) - Labeled collection of spam and benign email messages with full SMTP headers for NLP filter evaluation.
- [UCI Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing+websites) - Feature matrix of 11,055 labeled phishing and legitimate websites across 30 structural attributes.
- [PhishTank](https://phishtank.org/) - Community-verified feed of active phishing URLs with target brand metadata and verification timestamps.
- [OpenPhish](https://openphish.com/) - Automated phishing intelligence feed tracking zero-day credential harvesting infrastructure.
- [Credit Card Fraud Transactions](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) - Anonymized PCA-transformed European credit card transactions containing 492 labeled frauds out of 284,807 records.

## Passwords and Credentials

- [SecLists](https://github.com/danielmiessler/SecLists) - Comprehensive security assessment lists covering breached password frequencies, usernames, fuzzing payloads, and web paths.
- [Pwned Passwords](https://haveibeenpwned.com/Passwords) - Cryptographically hashed corpus of hundreds of millions of real-world compromised passwords exposed in data breaches.

## Generative AI and LLM Security

- [AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) - AI red-teaming framework including LLM jailbreak evaluation prompts and MCP/agent vulnerability fingerprints.
- [JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) - Standardized benchmark and adversarial artifact repository for evaluating LLM jailbreak attacks and defenses.
- [HarmBench](https://github.com/centerforaisafety/HarmBench) - Automated red-teaming evaluation framework and behavior dataset for measuring frontier model refusal robustness.
- [Garak](https://github.com/NVIDIA/garak) - LLM vulnerability scanner containing structured prompt-injection, data-leakage, and encoding attack probes.
- [In-the-Wild Jailbreak Prompts](https://github.com/verazuo/jailbreak_llms) - Empirical dataset of 15,140 real-world user prompts including 1,405 categorized jailbreak attempts.
- [LLM Jailbreak Taxonomy](https://github.com/zakky8/llm-jailbreak-taxonomy) - Categorized taxonomy and simulation prompts spanning 40 adversarial LLM attack patterns.

## Cloud and Container Security

- [Kubernetes Intrusion Dataset](https://github.com/yigitsever/kubernetes-dataset) - Host system calls and network flow captures of CVE exploits and container escapes inside Kubernetes clusters.
- [Stratus Red Team](https://github.com/DataDog/stratus-red-team) - Granular cloud adversary emulation scenarios generating reproducible CloudTrail, Azure, and GCP attack telemetry.

## Software Supply Chain

- [OpenSSF Malicious Packages](https://github.com/ossf/malicious-packages) - OSV-formatted reports of verified malicious packages and typosquatting campaigns across npm, PyPI, crates.io, and RubyGems.

## Governance and Insider Threat

- [VERIS Community Database](https://github.com/vz-risk/VCDB) - Structured JSON repository of thousands of publicly disclosed security incidents encoded in the VERIS schema.
- [CERT Insider Threat Test Dataset](https://www.sei.cmu.edu/library/insider-threat-test-dataset/) - Synthetic enterprise activity logs modeling data exfiltration, sabotage, and masquerading insider scenarios.

## IoT and ICS Security

- [IoT-23](https://www.stratosphereips.org/datasets-iot23) - Twenty malicious and three benign packet captures of real IoT malware executing on smart-home hardware.
- [CICIoT2023](https://www.unb.ca/cic/datasets/iotdataset-2023.html) - Real-time IoT attack benchmark featuring 33 attack types executed across a topology of 105 IoT devices.
- [HAI Security Dataset](https://github.com/icsdataset/hai) - Industrial control system time-series telemetry collected from a hardware-in-the-loop turbine, boiler, and water-treatment testbed.
- [WUSTL-IIOT](https://www.cse.wustl.edu/~jain/iiot/) - Industrial IoT testbed network telemetry capturing reconnaissance, command injection, and backdoor attacks.

## Threat Intelligence

- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - Machine-readable JSON/CSV feed of CVEs confirmed to be actively exploited in the wild.
- [EPSS](https://www.first.org/epss/) - Daily probability scores estimating the likelihood of wild exploitation for published software vulnerabilities.
- [ThreatFox](https://threatfox.abuse.ch/) - Structured database of indicators of compromise linking C2 endpoints and payload hashes to malware families.

## Deepfake and Synthetic Media

- [DeepfakeBench](https://github.com/SCLBD/DeepfakeBench) - Standardized training and evaluation benchmark unifying deepfake image and video manipulation datasets.
- [FaceForensics++](https://github.com/ondyari/FaceForensics) - Facial manipulation video benchmark comprising 1,000 source sequences altered via Deepfakes, Face2Face, FaceSwap, and NeuralTextures.
- [Celeb-DF](https://github.com/yuezunli/celeb-deepfakeforensics) - High-resolution synthetic video forensics benchmark containing 590 real celebrity videos and 5,639 deepfake sequences.

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

## Footnotes

- [Interactive Web Catalog](https://jordanricky1604-ship-it.github.io/awesome-cybersecurity-datasets/) - Searchable browser interface for filtering datasets by category.
- [Hugging Face Mirror](https://huggingface.co/datasets/Jordan123234/awesome-cybersecurity-datasets) - Machine-readable dataset index on Hugging Face.
- [Kaggle Mirror](https://www.kaggle.com/datasets/jordanricky1604shipit/awesome-cybersecurity-datasets) - Tabular JSON dataset mirror on Kaggle.

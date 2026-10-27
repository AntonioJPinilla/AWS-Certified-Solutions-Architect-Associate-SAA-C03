# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **`README.es.md`** - Spanish cover/index for the whole study guide: exam overview,
  14-module index with per-module study links, learning paths, study resources, 8-week
  plan, exam tips and official AWS resources. Includes a review note about the English
  README's outdated "five pillars" reference for the AWS Well-Architected Framework
  (it has six pillars since Sustainability was added). The module status table and index
  now link to the Module 13 and Module 14 Spanish translations.
- **`01-AWS-Fundamentals/README.es.md`** - Spanish translation of the AWS Fundamentals
  module, using the terminology of the official SAA-C03 exam guide.
- **`01-AWS-Fundamentals/FAST-LEARN.es.md`** - Spanish translation of the Fast-Learn
  summary for AWS Fundamentals: timed review, quick-reference tables, ASCII diagrams,
  Organizations/SCP/RAM notes and practice speedrun. The SCP JSON example is unchanged.
  Includes a review note on the orphan Multi-AZ/Multi-Region bullets and on the
  OSCRPS/CROPSS mnemonic difference between this file and the module README.
- **`01-AWS-Fundamentals/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the Ultra-Fast
  summary for AWS Fundamentals. Includes a review note flagging the source's "2-6 AZs /
  minimum 2" claim as inconsistent with the module README and its practice answer
  (minimum 3 AZs), plus a clarification that SCPs set the maximum rather than replace IAM.
- **`01-AWS-Fundamentals/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the AWS
  Fundamentals practice questions: 27 exam-standard questions with answers, explanations
  and references; the two SCP JSON examples are unchanged. Includes a review note on
  question 18, where "Stop guessing your capacity needs" is presented under the
  Performance Efficiency pillar although it is a Reliability pillar design principle in
  the AWS Well-Architected Framework.
- **`02-IAM/README.es.md`** - Spanish translation of the IAM module: users, groups, roles,
  policies, MFA, security best practices and identity federation. All JSON policies, CLI
  examples and code blocks are unchanged; ASCII diagram labels are translated. Includes a
  review note on question 5, which is ambiguously worded: in IAM, permissions are always
  granted through policies, never attached to an entity directly.
- **`02-IAM/FAST-LEARN.es.md`** - Spanish translation of the IAM Fast-Learn summary:
  mnemonics, quick-reference tables, policy examples, limits and rapid-fire facts.
  Includes a review note on the "IAM Trinity" listing four components and on the MIIR
  mnemonic covering five policy types (two managed variants).
- **`02-IAM/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the IAM Ultra-Fast
  summary. Includes review notes on the "explicit deny by default" statement (IAM
  defaults to implicit deny) and on the inline policy size limits (they vary by entity:
  users, groups and roles).
- **`02-IAM/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the 20 IAM practice
  questions with answers, explanations and references; all 14 JSON fragments and the CLI
  example are unchanged. Includes review notes on question 3 (the s3:ResourceAccount
  condition does not restrict access by bucket name), question 5 (fixed dates do not
  implement recurring business hours) and question 10 (DynamoDB does support
  resource-based policies for tables; the Lambda execution role remains the answer).
- **`03-Compute/README.es.md`** - Spanish translation of the Compute module: EC2 instance
  families and pricing models, placement groups, Auto Scaling, Elastic Load Balancing,
  Lambda, ECS/EKS/Fargate, Elastic Beanstalk, AWS Batch and Lightsail. The decision-tree
  diagram is translated. Includes a review note on the mismatch between the "CRAM FACTS"
  mnemonic and the families actually listed (C, R, M, T and I/D/H).
- **`03-Compute/FAST-LEARN.es.md`** - Spanish translation of the Compute Fast-Learn
  summary: service selector, quick-reference tables, Auto Scaling policies, placement
  groups, Lambda limits, scenarios and exam speedrun. All six ASCII diagrams are
  translated. Includes review notes on the CRAM-FACTS-PIG mnemonic (it omits A/ARM and
  F/FPGA and groups P/G and I/D/H) and on the gp3/gp2 EBS row (gp2 tops out at 250 MB/s,
  not 1,000 MB/s).
- **`03-Compute/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the Compute Ultra-Fast
  summary. Includes review notes on the "GLB" abbreviation (the official name is GWLB,
  Gateway Load Balancer) and on selling unused Reserved Instances (only Standard RIs can
  be sold in the Reserved Instance Marketplace; Convertible RIs cannot).
- **`03-Compute/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the 28 Compute
  practice questions with answers, explanations and references; the two bash examples and
  the JSON fragment are unchanged. Includes review notes on question 3 ("GLB" instead of
  GWLB), question 10 (Regional Reserved Instances do not reserve capacity; only zonal RIs
  do) and question 13 (the source's scale-out/scale-in inequalities are reversed).
- **`04-Storage/README.es.md`** - Spanish translation of the Storage module: S3 storage
  classes and features, EBS volume types and snapshots, EFS performance and throughput
  modes, Storage Gateway, the Snow Family and FSx. The decision-tree diagram is translated,
  and the three practice questions are included. Includes a review note on question 3:
  transferring 50 TB at 10 Mbps takes about 463 days, not 46 days (46 days would require
  100 Mbps).
- **`04-Storage/FAST-LEARN.es.md`** - Spanish translation of the Storage Fast-Learn
  summary: SEFI selector, quick-reference tables, feature matrix, encryption and
  consistency diagrams, scenarios, lifecycle rules and exam speedrun. All eight fenced
  examples and diagrams are translated. Includes review notes on the 30-day minimum
  duration shown for Intelligent-Tiering (there is no class-wide minimum; 30 days apply to
  the IA tier and 90 days to Archive Instant Access, as the README and Ultra-Fast summary
  indicate) and on detaching boot volumes (they can be detached while the instance is
  stopped).
- **`04-Storage/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the Storage Ultra-Fast
  summary. Includes a review note on the combined `io2/io1` row: io1 reaches 64,000 IOPS
  and 1,000 MB/s, io2 standard also reaches 64,000 IOPS and 1,000 MB/s, and only io2 Block
  Express reaches 256,000 IOPS and 4,000 MB/s.
- **`04-Storage/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the 20 Storage
  practice questions with answers, explanations and references; the two JSON fragments are
  unchanged and all 80 answer options retain their original labels. Includes review notes
  on question 6 (the Elastic throughput mode is omitted from the explanation), question 7
  (Archive Access is configurable from 90 to 730 days, not 90 to 270 days), question 16
  (Object Lock can now be enabled on an existing versioned bucket, not only at bucket
  creation) and question 19 (versioning enables recovery of previous versions but does not
  speed up restoration).
- **`05-Database/README.es.md`** - Spanish translation of the Database Services module:
  RDS, Aurora, DynamoDB, ElastiCache, Redshift, DocumentDB, Neptune, Keyspaces, QLDB and
  Timestream, including the comparison table and the four practice questions. Includes
  review notes on the Aurora Global Database read-replica count (16 per secondary cluster,
  not 16 total), the engine-specific RDS read-replica limit (15 for MySQL/MariaDB/
  PostgreSQL, 5 for Oracle/SQL Server), the Memcached "Multi-node (sharding)" row (sharding
  is not replication) and the DAX hot-key claim (DAX does not solve hot write partitions).
- **`05-Database/FAST-LEARN.es.md`** - Spanish translation of the Database Fast-Learn
  summary: RANDI-NERD selector, quick-reference tables, feature diagrams, scenarios,
  backup and encryption diagrams, migration table and exam speedrun. All eight fenced
  examples and diagrams are translated. Includes review notes on the RDS "up to 5" read
  replicas (engine-dependent; up to 15 for MySQL/MariaDB/PostgreSQL), the "Single-AZ (not
  Multi-AZ)" Redshift claim (Redshift supports Multi-AZ with RA3 clusters) and the Aurora
  Global Database read-replica count.
- **`05-Database/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the Database
  Ultra-Fast summary. Includes a review note on the "15 read replicas (MySQL has max 5)"
  statement: RDS for MySQL supports up to 15 read replicas; the limit of 5 applies to
  RDS for Oracle and SQL Server.
- **`05-Database/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the 22 Database
  practice questions with answers, explanations and references; all 88 answer options and
  22 answer blocks retain their original structure. Includes review notes on question 2
  (DynamoDB provides single-digit millisecond latency, not sub-millisecond; DAX provides
  microseconds), question 5 (DocumentDB now supports later MongoDB versions and larger
  storage volumes), question 12 (RDS does not apply lifecycle policies to snapshots),
  question 18 (DynamoDB Streams is at-least-once, not exactly-once) and question 19 (the
  reader endpoint does not perform failover; the Aurora cluster does).
- **`06-Networking/README.es.md`** - Spanish translation of the Networking & Content
  Delivery module: VPC components, security groups and NACLs, VPC peering and endpoints,
  PrivateLink, Transit Gateway, hybrid connectivity, Route 53, CloudFront and Global
  Accelerator. All fenced examples and ASCII diagrams are translated while CIDR blocks,
  route targets and service names are preserved. Includes review notes on the NAT Gateway
  bandwidth (the source says 5-45 Gbps; AWS now documents automatic scaling up to 100
  Gbps), the AWS Client VPN "uses AWS PrivateLink" claim, and the CloudFront "read-only"
  row that contradicts the module's own S3 ingress statement.
- **`06-Networking/FAST-LEARN.es.md`** - Spanish translation of the Networking Fast-Learn
  summary: VPC-SING mnemonic, quick-reference tables, CIDR and subnet rules, connectivity
  options, Route 53 policies, exam scenarios, VPC Flow Logs, CloudFront concepts and the
  final speedrun. All seven fenced diagrams are translated. Includes review notes on the
  NAT Gateway 45 Gbps figure (current maximum is 100 Gbps) and on OAI being the legacy
  mechanism versus the recommended OAC.
- **`06-Networking/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the Networking
  Ultra-Fast summary. Includes review notes on the Direct Connect speeds (AWS also offers
  100 Gbps dedicated and 50 Mbps-10 Gbps hosted connections, not only 1 or 10 Gbps) and on
  OAI versus OAC.
- **`06-Networking/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the 21 Networking
  practice questions with answers, explanations and references; all 85 answer options and
  21 answer blocks retain their original structure. Includes review notes on question 2
  (NAT Gateway now scales to 100 Gbps, not 45 Gbps) and question 12 (both a NACL and AWS
  WAF can block IPs depending on the network or application layer, so the question has two
  valid answers).
- **`07-Security/README.es.md`** - Spanish translation of the Security & Compliance
  module: KMS, CloudHSM, Secrets Manager, Parameter Store, ACM, WAF, Shield, Firewall
  Manager, GuardDuty, Inspector, Macie, Security Hub, Detective, Audit Manager, Config,
  Systems Manager and Trusted Advisor. Includes review notes on Trusted Advisor's current
  six categories (the source lists five and calls the category "Service Limits") and on
  CloudHSM's FIPS and non-FIPS cluster modes (FIPS-mode clusters use FIPS 140-3 Level 3
  validated HSMs; KMS is also FIPS 140-3 Level 3 validated, so single-tenancy and full
  key control are the real CloudHSM differentiators).
- **`07-Security/FAST-LEARN.es.md`** - Spanish translation of the Security Fast-Learn
  summary: service-selector mnemonic, quick-reference tables, KMS key types, encryption
  states, WAF/Shield scenarios, the shared responsibility model and the final speedrun.
  All eight fenced diagrams are translated. Includes review notes on Session Manager
  (CloudTrail logs API calls such as `StartSession`, not session contents) and on the KMS
  rotation period (365 days is the default, not the only possible value).
- **`07-Security/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the Security
  Ultra-Fast summary. Includes review notes on the Secrets Manager maximum secret size
  (65,536 bytes, i.e. 64 KiB, not 65 KB) and on CloudHSM's FIPS and non-FIPS cluster
  modes (FIPS-mode clusters use FIPS 140-3 Level 3 validated HSMs).
- **`07-Security/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the 25 Security
  practice questions with answers, explanations and references; all 102 answer options
  and 25 answer blocks retain their original structure. Includes review notes on question
  2 (the rotation list repeats Redshift), question 3 (CloudTrail data events must be
  enabled and are billed separately), question 12 (the SCP examples are illustrative and
  do not by themselves block every way of making an S3 bucket public), question 13
  (Object Lock can be enabled on an existing versioned bucket), question 16 (Firewall
  Manager does not manage third-party firewall appliances), question 17 (option B says to
  delete the keys immediately, while the explanation recommends deactivating them first
  and deleting them after review), question 19 (SCPs do not apply to the organization's
  management account), question 20 (`Groups` expects security group IDs, not names) and
  question 25 (AWS SSO is now AWS IAM Identity Center).
- **`08-Application-Integration/README.es.md`** - Spanish translation of the Application
  Integration module: SQS, SNS, EventBridge, Step Functions, Amazon MQ, Kinesis and AppSync,
  including the integration-pattern summary and the four practice questions. All JSON
  examples are unchanged and the ASCII diagrams are translated. Includes review notes on
  the SQS maximum message size (the current quota is 1 MiB, not 256 KB) and on renamed
  services (Kinesis Data Firehose is now Amazon Data Firehose; Elasticsearch Service is now
  Amazon OpenSearch Service).
- **`08-Application-Integration/FAST-LEARN.es.md`** - Spanish translation of the Application
  Integration Fast-Learn summary: service-selector mnemonic, quick-reference tables, SQS and
  SNS diagrams, API Gateway/Step Functions/EventBridge facts, scenarios, common mistakes and
  the exam speedrun. All 13 fenced diagrams are translated. Includes review notes on the SQS
  maximum message size (1 MiB, not 256 KB) and on the renamed Firehose and Elasticsearch
  services.
- **`08-Application-Integration/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the
  Application Integration Ultra-Fast summary. Includes review notes on the SQS maximum
  message size (the current quota is 1 MiB, not 256 KB) and on the Kinesis Data Firehose
  rename to Amazon Data Firehose.
- **`08-Application-Integration/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the
  Application Integration practice questions currently present in the source: 16 questions,
  64 answer options and 16 answer blocks; all JSON, Python, bash and Java examples are
  unchanged. Includes review notes on the FIFO high-throughput figures (they vary by Region
  and are not a universal 9,000 TPS per group), on the renamed Firehose and Elasticsearch
  services, and on the source's claim of 46 questions and its Q10→Q41 numbering gap: only
  questions 1–10 and 41–46 are present, and the missing questions were not reconstructed.
- **`09-Monitoring/README.es.md`** - Spanish translation of the Monitoring & Management
  module: CloudWatch metrics, alarms, logs and dashboards; CloudTrail; AWS Config;
  Systems Manager; Trusted Advisor; and AWS Health. Includes review notes on Trusted
  Advisor's current six categories (the source lists five and calls the last one "Service
  Limits", now "Service Quotas") and on AWS Personal Health Dashboard now being part of
  AWS Health Dashboard.
- **`09-Monitoring/FAST-LEARN.es.md`** - Spanish translation of the Monitoring &
  Management Fast-Learn summary: service selector, comparison tables, CloudWatch and
  CloudTrail diagrams, Config rules, scenarios, retention facts, exam tips and speedrun.
  The 13 explanatory diagrams are translated and the CloudWatch Logs Insights query block
  is unchanged. Includes a review note on the AWS Personal Health Dashboard naming.
- **`09-Monitoring/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the Monitoring &
  Management Ultra-Fast summary. Includes review notes on Trusted Advisor's six current
  categories and on the AWS Personal Health Dashboard naming.
- **`09-Monitoring/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the 20 Monitoring
  & Management practice questions, with 80 answer options and 20 answer blocks. Includes a
  review note on question 13: both Parameter Store and Secrets Manager support encryption
  and version history, and the source answer does not mention automatic rotation or cost
  as deciding factors.
- **`10-Migration/README.es.md`** - Spanish translation of the Migration & Transfer
  module: the 6 R's, AWS DataSync, AWS DMS, AWS Migration Hub, Application Discovery
  Service, MGN, AWS Transfer Family, the Snow Family, AWS Backup and disaster recovery
  strategies. All JSON policies and bash examples are unchanged and the ASCII diagrams
  are translated. Includes review notes on the duplicated section numbering in the
  source and on the Warm Standby diagram's cross-Region "synchronous replication" claim
  (RDS and Aurora cross-Region replicas are asynchronous; RDS Multi-AZ synchronous
  replication is within a Region).
- **`10-Migration/FAST-LEARN.es.md`** - Spanish translation of the Migration & Transfer
  Fast-Learn summary: service selector, Snow Family tables, DMS and Storage Gateway
  diagrams, scenarios, decision trees, best practices and speedrun. All 15 diagrams are
  translated. Includes a review note on the source's "zero downtime" DMS claim (DMS
  provides minimal downtime, not zero downtime).
- **`10-Migration/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the Migration &
  Transfer Ultra-Fast summary. Includes a review note that the source presents its
  sections in reverse order and lists the 6 R's from 6 down to 1 and the DR strategies
  from 4 down to 1; the original order is preserved.
- **`10-Migration/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the 20 Migration
  & Transfer practice questions, with 80 answer options and 20 answer blocks. Includes a
  review note on question 13: DataSync to S3 plus S3 File Gateway would also preserve SMB
  access, although FSx for Windows File Server provides native SMB.
- **`11-Analytics/README.es.md`** - Spanish translation of the Analytics module: Athena,
  Kinesis (Data Streams, Firehose, Data Analytics and Video Streams), EMR, AWS Glue,
  QuickSight, OpenSearch, Redshift, Data Pipeline, Lake Formation, MSK and data lake
  architecture. All 9 SQL examples and 2 Python examples are unchanged; the 13 ASCII
  diagrams and process diagrams are translated. Includes a review note on the source's
  QuickSight Standard author price (12 USD/month), which differs from the 9 USD/user
  figure in FAST-LEARN.md.
- **`11-Analytics/FAST-LEARN.es.md`** - Spanish translation of the Analytics Fast-Learn
  summary: service selector, comparison tables, Athena, Redshift, Glue and EMR diagrams,
  scenarios, decision trees, optimization tips and speedrun. All 14 diagrams are
  translated. Includes the corresponding review note on the QuickSight Standard price
  discrepancy with the module README.
- **`11-Analytics/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the Analytics
  Ultra-Fast summary, including Athena, Kinesis, EMR, Glue, Redshift, QuickSight,
  OpenSearch, Lake Formation, MSK, AWS Batch and exam tips.
- **`11-Analytics/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the 24 Analytics
  practice questions, with 96 answer options and 24 answer blocks. Includes a review note
  on question 14: the source does not specify long-term retention or exclude CloudWatch
  Logs Insights, so keeping recent logs in CloudWatch is also a valid option; the original
  answer is preserved.
- **`11-Analytics/AWS-ML-SERVICES-NOTES.es.md`** - Spanish translation of the AWS Machine
  Learning services quick notes (Comprehend, Forecast, Fraud Detector, Kendra, Lex, Polly,
  Rekognition, SageMaker, Textract, Transcribe and Translate), including the 22 sample
  questions.
- **`12-Architecture-Patterns/README.es.md`** - Spanish translation of the Architecture
  Patterns module: Well-Architected pillars, multi-tier, serverless, event-driven,
  microservices, high availability, disaster recovery, caching, cost optimization,
  security, scenarios and anti-patterns. All 8 ASCII diagrams are translated. Includes a
  review note on the CloudFront/Route 53 order in the diagrams, the passive RDS instance
  shown in the "Active-Active" diagram, and the zero-data-loss requirement in scenario 3
  despite asynchronous cross-Region Aurora replication. It also notes that CloudWatch
  Events is the former name of Amazon EventBridge.
- **`12-Architecture-Patterns/FAST-LEARN.es.md`** - Spanish translation of the Architecture
  Patterns Fast-Learn summary: pattern selector, reference tables, hot topics, nine exam
  scenarios, decision trees and rapid-fire facts. All 17 diagrams and 4 tables are
  preserved. Includes a review note on the SQS "consumer group" wording and on the
  typical, non-guaranteed Aurora Global Database replication lag.
- **`12-Architecture-Patterns/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the
  Architecture Patterns Ultra-Fast summary, including the six pillars, 3-tier, serverless,
  event-driven, HA, DR, decoupling, caching, microservices and security patterns. All 10
  diagrams are translated. Includes a review note on the Pilot Light RTO, which this file
  gives as tens of minutes while the README and Fast-Learn give hours.
- **`12-Architecture-Patterns/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the 20
  Architecture Patterns practice questions, with 80 answer options and 20 answer blocks.
  Includes review notes on question 15 (DynamoDB supports ACID transactions across multiple
  items, so the explanation is inaccurate although Aurora remains the correct answer) and
  question 20 (Instance Scheduler does not support NAT Gateway, and the stated schedule
  covers about 73% of the week outside business hours, not 65%).
- **`13-Cost-Optimization/README.es.md`** - Spanish translation of the Cost Optimization
  module: pricing fundamentals, Free Tier, EC2 purchasing models, S3/RDS/Lambda/data
  transfer pricing, Cost Explorer, Budgets, CUR, cost allocation tags, consolidated
  billing, optimization strategies, Trusted Advisor, Pricing Calculator and the
  Well-Architected cost pillar. All 27 fenced blocks are preserved, including the three
  SQL queries byte-for-byte. Includes a review note on the RI pricing example arithmetic
  (at 8,760 hours per year, $0.0416/hour is about $364/year, not $304), on the comparison
  table that says RIs apply only to EC2 although service-specific RIs exist, and on the
  legacy CloudWatch Events name (now part of Amazon EventBridge).
- **`13-Cost-Optimization/FAST-LEARN.es.md`** - Spanish translation of the Cost
  Optimization Fast-Learn summary: SCRAP-BCT selector, cost-optimization mindset,
  purchasing and tool comparison tables, S3 storage classes, 12 exam hot topics, 18
  scenarios, decision trees and a timed practice speedrun. All 17 fenced examples and
  diagrams are translated.
- **`13-Cost-Optimization/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the Cost
  Optimization Ultra-Fast summary, including pricing dimensions, Free Tier, EC2 models,
  storage, databases, data transfer, cost tools, strategies, support plans and exam tips.
  Includes a review note on the Convertible RI discount (this file says 66%; the README
  and practice question 17 say 54%) and on the simplified Dedicated row, since Dedicated
  Hosts can also be reserved for 1 or 3 years.
- **`13-Cost-Optimization/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the 20
  Cost Optimization practice questions, with 80 answer options and 20 answer blocks.
  Includes review notes on question 13 (reducing Lambda memory only produces the stated
  ~6x saving if execution duration does not increase) and question 20 (Spot Instances do
  not guarantee performance by themselves; the answer assumes an On-Demand baseline plus
  Spot capacity).
- **`14-Practice/README.es.md`** - Spanish translation of the Practice & Exam Prep
  module guide: exam format, domain weights, folder index, recommended workflow,
  elimination strategy and deeper-review links. The Spanish index links to the
  translated study files and keeps the English targets for exam-review pages that
  have no Spanish version. The root Spanish status table and index now link to all
  eight Module 14 files.
- **`14-Practice/ULTRA-FAST-LEARN.es.md`** - Spanish translation of the Ultra-Fast
  exam cheat sheet: format, domains, top 20 services, scenarios, mnemonics, decision
  trees, key numbers and exam-day tips. Includes review notes on RDS automated backup
  retention (the file says 1-35 days; the configurable range is 0-35) and on io2
  256K IOPS being the io2 Block Express maximum.
- **`14-Practice/FAST-LEARN.es.md`** - Spanish translation of the Fast-Learn exam
  strategies: question-type tactics, elimination method, decision trees, study plan,
  must-memorize facts, service limits and final checklists. All 20 fenced examples
  keep the same line counts and structure. Includes a review note that the RDS read
  replica limit is engine-dependent, not universally 5.
- **`14-Practice/FLASHCARDS.es.md`** - Spanish translation of the 27 flashcards on
  Auto Scaling, storage, networking, databases, containers, analytics, monitoring,
  migration and best practices. Includes a review note on the RDS "requires
  versioning" question, whose answer does not match RDS behaviour.
- **`14-Practice/PRACTICE-QUESTIONS.es.md`** - Spanish translation of the 15 practice
  questions, with 63 answer options, 15 explanations and 20 correct-answer markers.
- **`14-Practice/SERVICE-QUESTION-MAPPING.es.md`** - Spanish translation of the draft
  service-to-question mapping. All 46 service entries and module paths are preserved.
- **`14-Practice/STUDY-NOTES.es.md`** - Spanish translation of the consolidated study
  notes: key concepts, service-specific notes, common mistakes, best practices and
  translated table-of-contents anchors.
- **`14-Practice/TEST-RESULTS-TRACKER.es.md`** - Spanish translation of the three-attempt
  results tracker: domain tables, 111 checklist items, weak-area summary, action plan
  and resource list, with placeholders and thresholds unchanged.
- **FLASHCARDS.md** - Enhanced Core Services Overview section (2.1):
  - Added Security & Identity category (IAM, Cognito, Secrets Manager, KMS, WAF, Shield, GuardDuty, Macie)
  - Added Application Integration category (SQS, SNS, EventBridge, Step Functions, AppSync, MQ)
  - Added Monitoring & Management category (CloudWatch, CloudTrail, Config, Systems Manager, Trusted Advisor, Health Dashboard)
  - Added Analytics category (Athena, EMR, Kinesis, Glue, QuickSight, Data Pipeline)
  - Added Migration & Transfer category (DMS, SMS, Snow Family, DataSync, Transfer Family, Migration Hub)
  - Expanded Quick Service Selection Guide (2.2) with 14 additional service recommendations
  - Complete alignment with all 14 module categories in the workspace
- Repository organization with `scripts/` and `docs/` folders
- Enhanced Mermaid diagram validation script with new checks:
  - Quoted subgraph syntax detection
  - Unescaped HTML operators detection
  - Floating nodes detection with smart filtering
  - Subgraph ID exclusion from node detection
- Auto-fix script improvements:
  - Converts quoted subgraph syntax to ID-based format
  - Escapes HTML entities while preserving `<br/>` tags
  - Safe pattern matching to prevent corruption
- Documentation:
  - `scripts/README.md` - Script usage documentation
  - Repository structure section in main README
  - Validation workflow in CONTRIBUTING.md

### Fixed
- **`simulator/build_questions.py`** now reads the Markdown sources as UTF-8 and writes
  `questions.js` with LF endings, so the build runs on Windows (previously failed with
  `UnicodeDecodeError: 'charmap' codec`) and produces no spurious line-ending diffs.
- **208 broken relative links** repaired across 20 files (wrong `../` depth after the
  `exam-reviews/` reorganisation, stale `docs/` paths, moved files). 45 anchors were
  corrected to the real heading slugs and 19 links to non-existent sections now fall
  back to the target page. Link and anchor checks now report **0 broken**.
- Anchors of 40 question links in `exam-reviews/navigation/QUICK-NAVIGATION.md` now
  include the leading hyphen that GitHub generates for headings starting with an emoji
  (e.g. `#-question-2-ecs-task-definitions`).
- Removed references to files that no longer exist: `docs/MERMAID-VALIDATION-GUIDE.md`
  (now points to `scripts/README.md` / `CONTRIBUTING.md`), `project-docs/*`,
  `14-Practice/COMPREHENSIVE-PRACTICE-QUESTIONS.md` and
  `navigation/00-CATEGORIZATION-COMPLETE.md`.
- **Counts unified** to the real totals: **298 practice questions** and **217 diagrams**
  in `README.md`, `index.html`, `_config.yml` and `docs/README.md`;
  `scripts/count_stats.py` now includes `14-Practice` (was reporting 283).
- **10-Migration/DIAGRAMS.md** - Snow Family Device Comparison:
  - Fixed quoted subgraph syntax
  - Connected floating Decision node
  - Added comprehensive color-coded styling
  - Improved internal subgraph connections
- **08-Application-Integration/DIAGRAMS.md** - AWS AppSync Architecture:
  - Fixed quoted subgraph syntax
  - Connected Features node
  - Added database cylinder shapes
  - Enhanced with color-coded components
- **07-Security/DIAGRAMS.md** - Amazon Inspector Assessment:
  - Fixed quoted subgraph syntax
  - Connected Features node
  - Added complete scan-to-finding flows
  - Implemented risk-based color coding

### Changed
- **Balanced correct-answer positions** in the generated question bank. 199 of the 298
  questions were relabelled deterministically so the correct option is spread across A–D
  (was 53/155/81/9; now 73/72/73/73 for single-answer questions). The 43 questions whose
  explanation or options refer to letters (e.g. "Option C", "Both B and C") keep their
  original order and carry `"lock": true`. Option text, explanations and answers are
  unchanged; only their labels move. The transform is documented in
  `simulator/build_questions.py` and is reproducible.
- Moved Python scripts from root to `scripts/` folder
- Moved validation guide to `docs/` folder
- Updated all script paths in documentation
- Scripts now auto-detect repository root directory
- Improved validation error messages with line numbers

### Planned
- Video tutorials for complex topics
- Interactive quiz platform
- Hands-on lab CloudFormation templates
- Mobile-friendly PDF versions
- Community study group features

---

## [1.2.0] - 2026-01-02

### Added
- **Module 01: AWS Fundamentals** - Complete guide covering Regions, AZs, Well-Architected Framework, and Shared Responsibility Model
- **Module 02: IAM** - Comprehensive IAM guide with users, groups, roles, policies, MFA, and federation
- **Module 03: Compute Services** - EC2, Lambda, Auto Scaling, Load Balancers, and container services
- **Module 04: Storage Services** - S3, EBS, EFS, Storage Gateway, and Snow Family

### Changed
- README.md updated to show all 14 modules complete
- Module status indicators updated from "Missing" to "Complete"
- Quick Start guide updated to reference Module 01

### Impact
- **100% module coverage** - All 14 modules now available
- Complete foundation topics for exam preparation
- Full study path from basics to advanced topics

---

## [1.1.0] - 2026-01-02

### Changed
- **Documentation Cleanup**: Consolidated duplicate content for clarity
- Merged README.md and README_PUBLIC.md into single comprehensive README
- Removed redundant PACKAGE-SUMMARY.md (content integrated into README)
- Removed empty UPDATE-SUMMARY.md file
- Streamlined documentation structure for better navigation
- Updated table of contents and cross-references
- Improved consistency across all documentation files

### Improved
- Cleaner file structure with no duplicates
- Better organization for public release
- Easier navigation for learners
- More concise and focused content

---

## [1.0.0] - 2026-01-02

### 🎉 Initial Public Release

This is the first public release of the AWS Solutions Architect Associate Study Guide.

### Added

#### Core Modules (14 Complete)
- **Module 01**: AWS Fundamentals - Regions, AZs, Well-Architected Framework
- **Module 02**: Identity & Access Management - IAM, policies, federation
- **Module 03**: Compute Services - EC2, Lambda, ECS, Auto Scaling
- **Module 04**: Storage Services - S3, EBS, EFS, Snow Family
- **Module 05**: Database Services - RDS, Aurora, DynamoDB, caching
- **Module 06**: Networking - VPC, Route 53, CloudFront, Direct Connect
- **Module 07**: Security & Compliance - KMS, WAF, GuardDuty, encryption
- **Module 08**: Application Integration - SQS, SNS, EventBridge, Step Functions
- **Module 09**: Monitoring & Management - CloudWatch, CloudTrail, Config
- **Module 10**: Migration & Transfer - DataSync, DMS, Migration Hub
- **Module 11**: Analytics Services - Athena, Kinesis, EMR, Glue, QuickSight
- **Module 12**: Architecture Patterns - Multi-tier, serverless, HA, DR
- **Module 13**: Cost Optimization - Pricing models, Cost Explorer, Budgets
- **Module 14**: Practice Questions - 50+ questions with detailed explanations

#### Quick Learning Resources
- **QUICK-STUDY-NOTES.md** - Mnemonics, memory aids, and exam shortcuts
- **FLASHCARDS.md** - Service comparisons and rapid review cards
- **VISUAL-GUIDE.md** - Architecture diagrams and visual decision trees

#### Documentation
- **README.md** - Complete project overview and navigation
- **STUDY-ROADMAP.md** - 8-week comprehensive study plan
- **QUICK-REFERENCE.md** - Service lookup tables and quick facts

#### Project Files
- **LICENSE** - MIT License
- **CONTRIBUTING.md** - Contribution guidelines
- **CONTRIBUTORS.md** - Recognition of contributors
- **CHANGELOG.md** - This file

### Features

#### Content
- 850+ pages of comprehensive study material
- 100% coverage of SAA-C03 exam domains
- 50+ practice questions with detailed explanations
- 40+ hands-on lab suggestions
- 25+ architecture diagrams
- 50+ service comparison tables
- 30+ mnemonics and memory aids

#### Learning Tools
- Multiple learning approaches (text, visual, memory-based)
- Decision trees for service selection
- Common exam scenario patterns
- Real-world use cases and examples
- Best practices and anti-patterns

#### Study Support
- 8-week structured study plan
- Module completion tracking
- Weak area identification
- Exam day preparation checklist
- Quick reference guides

### Documentation Quality
- Consistent formatting across all modules
- Clear section hierarchies
- Comprehensive table of contents
- Cross-referenced modules
- Exam-focused tips throughout

---

## Version History

### [1.0.0] - 2026-01-02
- Initial public release
- All 14 modules complete
- Quick learning resources added
- Full documentation suite

---

## Future Releases

### Planned for v1.1.0
- [ ] Additional 50+ practice questions
- [ ] Video walkthrough for VPC module
- [ ] CloudFormation templates for hands-on labs
- [ ] Mobile-optimized reading experience
- [ ] Community-contributed exam tips

### Planned for v1.2.0
- [ ] Interactive quiz platform
- [ ] Spaced repetition flashcard system
- [ ] Progress tracking dashboard
- [ ] Community study groups feature

### Planned for v2.0.0
- [ ] Complete video course
- [ ] Auto-graded practice exams
- [ ] Personalized study recommendations
- [ ] Multiple language support

---

## How to Update

To get the latest version:

```bash
# If you forked the repo
git pull upstream main

# If you cloned directly
git pull origin main
```

---

## Stay Updated

- **Watch** this repository for notifications
- **Star** ⭐ to bookmark
- Check **[Releases](../../releases)** for new versions
- Follow **[Discussions](../../discussions)** for announcements

---

## Changelog Format

This changelog follows these conventions:

### Types of Changes
- **Added** - New features, content, or modules
- **Changed** - Changes to existing functionality or content
- **Deprecated** - Soon-to-be removed features
- **Removed** - Removed features or content
- **Fixed** - Bug fixes and corrections
- **Security** - Security-related updates

### Version Numbering
- **Major** (X.0.0) - Significant new content or restructuring
- **Minor** (0.X.0) - New modules, features, or substantial additions
- **Patch** (0.0.X) - Bug fixes, typos, small improvements

---

_For the complete version history, see [Releases](../../releases)_

_Last updated: January 2, 2026_


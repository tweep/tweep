# Jan-Hinnerk Vogel

**Senior Principal Engineer · Cloud and agentic AI platforms for life sciences**

I design and deliver cloud platforms and AI systems for multimodal biomedical data (genomics, imaging and clinical), with a focus on reliability, security and regulated (GxP) delivery.

San Francisco Bay Area · [LinkedIn](https://www.linkedin.com/in/janhinnerkvogel/)

## Now at Gilead: platform engineering in a regulated (GxP) environment

- **Technical direction:** working with customers and business partners to turn needs into requirements, MVPs and technical specs with acceptance criteria; guiding contractors and distributed engineers through RFCs and code review.
- **Infrastructure as code and CI/CD:** Terraform and GitHub Actions across dev, test and production, with plan summaries in pull requests, approval gates and versioned, digest-pinned container releases.
- **Cloud security and identity:** least-privilege IAM, SSO and OIDC federation, secrets management and KMS encryption, network controls, secret and dependency scanning.
- **Reliability:** monitoring and alerting, incident follow-up and root-cause analysis across deployment, network, authentication and data failures.
- **Compliance and release risk:** change control, validation evidence, audit logging and policy checks in CI; roadmaps, SOPs, release strategy and risk mitigation for code changes.
- **AI-native engineering:** upskilling teams to work with AI; spec-driven development, custom coding agents and skills, shared repository standards; Amazon Bedrock, RAG, agent workflows and MCP integrations with human oversight.

## How I lead technical work

[lead-engineering-rfcs](https://github.com/cloud-platform-core/lead-engineering-rfcs) is a lightweight RFC process with a template, a worked example and an implementation spec with testable acceptance criteria. The example organization is fictional.

## Platforms at scale (Genentech)

Built **FireDB** and **Sunrise**, internal self-serve analysis platforms for 500+ scientists and research staff, handling petabyte-scale genomic and clinical data.

- **Architecture:** Sunrise was architected around [GA4GH](https://www.ga4gh.org/) (Global Alliance for Genomics and Health) standards.
- **Multimodal data:** worked with genomics and imaging data.
- **Scale:** genomic data pipelines on up to 75K parallel AWS EC2 instances, including GPU.
- **Job scheduling and workflows:** compute on AWS and Google Cloud, with Nextflow and Cromwell.
- **Traceability:** data lineage, parameter tracking and audit trails.
- **Production AI:** automated, auditable workflows that replaced weeks of manual analyst work, with human-in-the-loop review.
- **Releases:** roadmaps, release strategy, and creating and managing releases.

## Tools and platforms

| Area | What I use |
|---|---|
| AWS | EC2, Batch, Lambda, S3, API Gateway, RDS, CloudFront, Route 53, load balancing, VPC, ECR, CloudWatch, CloudTrail |
| Google Cloud | Compute for genomic workflows |
| Infrastructure as code | Terraform, CloudFormation |
| CI/CD and containers | GitHub Actions, GitHub environments, branch protection, CODEOWNERS, semantic versioning, Docker, GitHub Container Registry, GitLab |
| Security and identity | IAM, IAM Identity Center, Cognito, Secrets Manager, KMS, Okta, OIDC, TLS |
| Security scanning | Checkov, CodeQL, Gitleaks, Dependabot |
| Workflows and standards | Temporal, Nextflow, Cromwell/WDL, Ensembl eHive, GA4GH |
| Developer tools | GitHub Copilot CLI, GitHub Spec Kit, Claude Code, Lefthook, pre-commit, Conventional Commits |
| AI engineering | Amazon Bedrock, Anthropic and OpenAI APIs, MCP, RAG, LangChain, LangGraph |
| Exploring | Bedrock AgentCore, Kubernetes, Helm |
| Languages | Python (FastAPI), Go, Bash, Perl, SQL, Java |
| Data | PostgreSQL, MySQL, MongoDB |

## Public code

Most of my platform, SRE, CI/CD and DevOps work belongs to my employers, so it isn't published here. The public code below is earlier open-source work.

- [Ensembl eHive](https://github.com/Ensembl/ensembl-hive/pull/95): merged bug fix (2019)
- [cBioPortal](https://github.com/cBioPortal/cbioportal/pull/7503): merged Perl environment fix (2020)
- [ensembl-hive-slurm](https://github.com/tweep/ensembl-hive-slurm): extended SLURM scheduler support for eHive, including out-of-memory and time-limit handling; Ensembl's copy is forked from this one

## Background

15+ years of industry experience, plus research.

- **Genentech / Roche**: Research Software Engineering. Built AI-supported workflows for genomics at scale.
- **[EMBL-EBI](https://www.ebi.ac.uk/) · [Wellcome Sanger Institute](https://www.sanger.ac.uk/) · [Max Planck Institute](https://www.mpg.de/en)**: Early-career bioinformatics research and engineering across genome analysis, variant pipelines and scientific data infrastructure.

I'm particularly drawn to problems where rigorous engineering meets scientific ambiguity: where the data is messy, the domain is deep, and getting it right actually matters for patients.

![CloudMed: Zero Trust AWS Security Architecture](assets/readme-banner.png)

# CloudMed: Zero Trust AWS Security Architecture

![Status](https://img.shields.io/badge/Status-Completed-2ea043) ![Course](https://img.shields.io/badge/Northeastern-ITC%206630-1f6feb) ![Role](https://img.shields.io/badge/Role-Team%20lead-8957e5) ![Grade](https://img.shields.io/badge/Final%20report-96%2F100-2ea043)

**Wisdom Kwame Djam** · MPS Informatics (Information Security Management), Northeastern University · Toronto

A team project for **Cloud Security Planning and Design (ITC 6630)**, titled *From Compliance to Confidence: AI-Enabled Cloud Security for CloudMed Solutions*. I led a team of four and owned the hardest part: **the Zero Trust model and the AWS security architecture, including the architecture diagram**. This repository documents **my part**. Teammates' sections are not reproduced here.

**Outcome:** presented in class in December 2026; the final team report was graded **96/100** with the instructor's comment *"Excellent Work!"*

---

## The scenario

CloudMed Solutions is a healthcare provider in **Ontario, Canada**, which also serves some U.S. patients through telehealth. It runs six workloads on AWS: patient portals, scheduling, telehealth, mobile apps, electronic health records and payments. Healthcare has the highest average breach cost of any industry, so the design has to protect patient data, keep clinical services running and satisfy four regulations at once.

| | |
|---|---|
| **Regulations in scope** | PHIPA (Ontario health privacy), PIPEDA (Canadian privacy), HIPAA (U.S. patients), PCI DSS v4.0.1 (card payments) |
| **Data residency** | Primary AWS Region **ca-central-1 (Canada Central)**, so Canadian health data stays in Canada |
| **Frameworks** | AWS Well-Architected Security Pillar, AWS Security Reference Architecture, CIS Controls v8.1, NIST SP 800-207 (Zero Trust) |

### Data classification

| Class | Data | Protection required |
|---|---|---|
| **Restricted** | Patient health information, cardholder data | Encryption with customer-managed keys, strictest access, full audit logging, isolated payments account |
| **Confidential** | Employee information | Encryption, role-based access, audit logging |
| **Internal** | System and security logs | Integrity protection, retained in a separate Log Archive account |

---

## My part 1: Zero Trust security model

No user, device or service is trusted by default; every request is authenticated and authorized before access is granted. For a healthcare provider, where one compromised account could expose thousands of patient records, this is essential.

| Principle | How CloudMed applies it |
|---|---|
| **Verify explicitly** | Patients sign in through **Amazon Cognito** with MFA; staff through **IAM Identity Center** with MFA. Internal apps such as the clinician dashboard sit behind **AWS Verified Access**, which checks identity and device posture on every request instead of trusting a VPN. |
| **Least privilege** | Role-specific **permission sets** for clinicians, billing staff and administrators; **IAM roles** replace long-lived access keys with temporary credentials; **IAM Access Analyzer** flags unused and externally shared permissions; **Service Control Policies** set guardrails no account can override. |
| **Assume breach** | Workloads in **private subnets** with tightly scoped security groups, so a compromised web server cannot reach the health-records database; restricted data encrypted with **AWS KMS**; **GuardDuty** watching continuously; CloudTrail logs kept in a separate **Log Archive** account attackers cannot alter. |

**Result:** a stolen password, a misconfigured server or an insider mistake no longer leads directly to a breach.

---

## My part 2: AWS security architecture

I drew the architecture as **the journey of a single patient request**, left to right, because it shows Zero Trust in practice: the request is checked at every step before it reaches patient data.

![CloudMed AWS security architecture](architecture/cloudmed-aws-security-architecture.png)

| Step | Layer | Key controls |
|---|---|---|
| 1 | **Users** | Every request is treated as untrusted |
| 2 | **Edge filter** | Route 53, CloudFront (TLS 1.2+), **AWS WAF** (SQL injection, XSS, bots), **AWS Shield** (DDoS) |
| 3 | **Identity gate** | Cognito and IAM Identity Center with MFA, **Verified Access**, IAM roles + SCPs |
| 4 | **Private app tier** | ALB / API Gateway (validates Cognito tokens, addressing OWASP API broken-authorization risks), ECS on Fargate, Secrets Manager, tier-to-tier security groups |
| 5 | **Patient data core** | Aurora in an isolated subnet, S3 with Block Public Access, **KMS customer-managed keys**, **Macie** scanning for exposed PHI |

### Multi-account design (AWS Organizations)

| Account | Purpose | Why separate |
|---|---|---|
| **Production** | Patient-facing apps and health records | Limits the blast radius of an incident |
| **Payments** | Cardholder data only; accepts tokenized calls | Keeps PCI DSS scope small |
| **Security Tooling** | GuardDuty, Config, Detective, Security Hub, automated response | Security team works independently of workload owners |
| **Log Archive** | Organization-wide CloudTrail with **S3 Object Lock** | Attackers who compromise production can't erase evidence |

### Detect and respond automatically
GuardDuty, AWS Config and Detective feed **Security Hub**; critical findings trigger **EventBridge → Lambda** to fix the problem automatically, and **SNS** alerts the team. Example: GuardDuty flags a stolen key, Lambda revokes it and the team is emailed within seconds.

### Backup and recovery
**AWS Backup** copies Aurora and S3 daily to a separate vault protected by **Vault Lock**, so ransomware cannot delete backups, and restores are tested quarterly. This matters under PHIPA: in *PHIPA Decision 254* (2024), Ontario's privacy commissioner treated ransomware that encrypted a health unit's records and backups as both an unauthorized use and a loss of health information.

---

## Hands-on validation (team)

Our team tested three controls from this architecture in **AWS Academy Cloud Security Foundations** labs. Personal data is redacted.

**A. Data protection (AWS KMS):** an S3 object and an EC2 volume encrypted with our own KMS key became unreadable the moment the key was disabled.

![Data protection evidence](evidence/A-data-protection-kms.png)

**B. Detection and alerting:** five failed console logins, recorded by CloudTrail, triggered a CloudWatch alarm and an SNS email to the team.

![Detection and alerting evidence](evidence/B-detection-alerting.png)

**C. Auto-remediation (AWS Config + Lambda):** a security group opened to the internet was detected by an AWS Config rule and reverted automatically by Lambda, with every action logged.

![Auto-remediation evidence](evidence/C-auto-remediation.png)

---

## Governance angle

- **Classification drives control:** every protection traces back to a data class.
- **One control set, four regulations:** encryption, access control, audit logging, backup and monitoring each provide evidence for PHIPA, PIPEDA, HIPAA and PCI DSS at once.
- **Residency by design:** Canadian health data stays in a Canadian Region.
- **Shared responsibility:** AWS secures the cloud; CloudMed secures what it puts in it. The HIPAA Business Associate Addendum is accepted organization-wide through **AWS Artifact**.

---

## Team

**Team 1:** Wisdom Kwame Djam (Team Lead), Iyobosa Osayi Irabor, Dolapo Bridget Oluremi, Arjun Ambalavatta Kottayi. Instructor: Professor Bryan Li.

## Skills demonstrated
`Zero Trust` · `AWS Organizations` · `IAM Identity Center` · `AWS Verified Access` · `AWS KMS` · `AWS WAF` · `GuardDuty` · `Security Hub` · `AWS Config` · `Lambda auto-remediation` · `Security architecture` · `PHIPA / PIPEDA / HIPAA / PCI DSS` · `Team leadership`

## References
- Rose, S., Borchert, O., Mitchell, S., & Connelly, S. (2020). *Zero trust architecture* (NIST SP 800-207). https://doi.org/10.6028/NIST.SP.800-207
- Amazon Web Services. (n.d.). *AWS Security Reference Architecture (AWS SRA)*. https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html
- Amazon Web Services. (2024). *Security pillar: AWS Well-Architected Framework*. https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html
- Center for Internet Security. (2024). *CIS Critical Security Controls* (Version 8.1). https://www.cisecurity.org/controls/v8-1
- Information and Privacy Commissioner of Ontario. (2024). *PHIPA Decision 254*. https://decisions.ipc.on.ca/ipc-cipvp/phipa/en/521700/1/document.do
- OWASP Foundation. (2023). *OWASP API Security Top 10: 2023*. https://owasp.org/API-Security/editions/2023/en/0x11-t10/

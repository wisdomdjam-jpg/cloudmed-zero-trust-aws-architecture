# CloudMed: Zero Trust AWS Security Architecture

![Status](https://img.shields.io/badge/Status-In%20progress-d29922) ![Course](https://img.shields.io/badge/Northeastern-ITC%206630-1f6feb) ![Role](https://img.shields.io/badge/Role-Team%20lead-2ea043) ![Final](https://img.shields.io/badge/Final%20report-Dec%2019%2C%202026-6e7781)

**Wisdom Kwame Djam** · MPS Informatics (Information Security Management), Northeastern University · Toronto

> **In progress.** A team project for Cloud Security (ITC 6630), titled *From Compliance to Confidence: AI-Enabled Cloud Security for CloudMed Solutions*. I lead a team of four. This repository documents **my own part**: the Zero Trust design and the AWS security architecture. Teammates' sections are not included. The full project is presented in class in December 2026 and the final report is due December 19, 2026.

## The scenario

CloudMed Solutions is a healthcare provider in **Ontario, Canada**, which also serves some U.S. patients through telehealth. It runs six workloads on AWS: patient portals, scheduling, telehealth, mobile apps, electronic health records and payments.

Healthcare has the highest average breach cost of any industry, so the design has to protect patient data, keep clinical services running and satisfy four regulations at once.

| | |
|---|---|
| **Regulations in scope** | PHIPA (Ontario health privacy), PIPEDA (Canadian privacy), HIPAA (U.S. patients), PCI DSS v4.0.1 (card payments) |
| **Data residency** | Primary AWS Region **ca-central-1 (Canada Central)**, so Canadian health data stays in Canada |
| **Frameworks** | AWS Well-Architected Security Pillar, CIS Controls v8.1, NIST SP 800-207 (Zero Trust) |

## Data classification

The team agreed one classification scheme so every control maps back to how sensitive the data is.

| Class | Data | Protection required |
|---|---|---|
| **Restricted** | Patient health information, cardholder data | Encryption with customer-managed keys, strictest access, full audit logging, isolated payments account |
| **Confidential** | Employee information | Encryption, role-based access, audit logging |
| **Internal** | System and security logs | Integrity protection, retained in a separate log archive account |

## My part: Zero Trust in practice

Zero Trust means no user, device or network is trusted by default. Every request is verified.

| Principle | How CloudMed applies it |
|---|---|
| **Verify explicitly** | Amazon Cognito with MFA for patients; IAM Identity Center with MFA for staff; AWS Verified Access for internal apps, with no VPN |
| **Least privilege** | Permission sets per job role; IAM Access Analyzer to find excess access; Service Control Policies as guardrails across accounts |
| **Assume breach** | Private subnets, tight security groups, encryption everywhere, Amazon GuardDuty monitoring |

## My part: AWS security architecture

```mermaid
flowchart TB
    U[Patients and staff] --> EDGE
    subgraph EDGE[Edge layer]
        R53[Route 53] --> CF[CloudFront] --> WAF[AWS WAF + Shield]
    end
    WAF --> APP
    subgraph APP[Application layer: private subnets]
        ALB[Application Load Balancer] --> ECS[ECS on Fargate]
        APIGW[API Gateway] --> COG[Amazon Cognito + MFA]
    end
    APP --> DATA
    subgraph DATA[Data layer]
        AUR[(Aurora, encrypted with KMS)]
        S3[(S3, Block Public Access)]
        SM[Secrets Manager]
    end
    subgraph ID[Identity layer]
        ORG[AWS Organizations] --- IIC[IAM Identity Center + MFA] --- SCP[Service Control Policies]
    end
    subgraph MON[Monitoring and response]
        CT[CloudTrail] --> SH[Security Hub]
        CFG[AWS Config] --> SH
        GD[GuardDuty] --> SH
        SH --> EB[EventBridge] --> L[Lambda auto-response]
    end
    ID -.governs.-> APP
    ID -.governs.-> DATA
    APP -.logs.-> MON
    DATA -.logs.-> MON
```

### Multi-account design

| Account | Purpose | Why separate |
|---|---|---|
| **Production** | Patient-facing workloads | Limits the blast radius of an incident |
| **Payments** | Cardholder data only | Shrinks PCI DSS audit scope and cost |
| **Log Archive** | Immutable copies of all logs | Attackers who compromise production can't erase evidence |
| **Security** | Central GuardDuty, Security Hub and response tooling | Security team works independently of workload owners |

## AWS services I'm responsible for

| Service | Purpose in the design |
|---|---|
| **IAM Identity Center** | One place to manage staff access, with MFA and job-based permission sets |
| **AWS WAF** | Blocks common web attacks (injection, bots) at the edge, before they reach the apps |
| **AWS KMS** | Customer-managed encryption keys for Restricted data, with every key use logged |
| **AWS Verified Access** | Gives staff access to internal apps based on identity and device posture, without a VPN |

## Governance angle

- **Classification drives control:** every protection traces back to a data class.
- **Residency by design:** Canadian health data stays in a Canadian Region.
- **Accountability:** a separate log archive gives a tamper-resistant audit trail.
- **Shared responsibility:** AWS secures the cloud, and CloudMed secures what it puts in the cloud. The HIPAA Business Associate Addendum is signed through AWS Artifact.

## Progress

- [x] Project brief, shared assumptions and data classification agreed with the team
- [x] Work split into four packages; I lead and own Zero Trust and architecture
- [x] Zero Trust design and layered architecture drafted
- [ ] Architecture diagram finalized for the slides
- [ ] Merged deck and full team rehearsal
- [ ] In-class presentation (December 2026)
- [ ] Final report submitted (December 19, 2026)
- [ ] Before-and-after risk scorecard added here after grading

## References

- National Institute of Standards and Technology. (2020). *Zero trust architecture* (NIST SP 800-207). https://doi.org/10.6028/NIST.SP.800-207
- Amazon Web Services. (n.d.). *AWS security reference architecture*. https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html
- Amazon Web Services. (n.d.). *Security pillar: AWS Well-Architected Framework*. https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html
- Center for Internet Security. (n.d.). *CIS Critical Security Controls*. https://www.cisecurity.org/controls

---
title: "GN03: A-NZ Information Security Guidance for e-Invoicing Service Providers"
layout: default
---

<p align="center">
  <img src="assets/header.jpg" alt="Header Image" width="100%">
</p>

# A-NZ PEPPOL FRAMEWORK GUIDANCE NOTE

# A-NZ Information Security Guidance for e-Invoicing Service Providers  
**Guidance Note 03**

📄 Copy available for download [here](https://raw.githubusercontent.com/A-NZ-PEPPOL/Guidance-documents/master/pdf/GN03_A-NZ%20Information%20Security%20Guidance%20for%20e-Invoicing%20Service%20Providers.pdf)

| Issue Date | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Version &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|------------------|---------|
| 21 December 2026 | 2.0     |

| &nbsp;&nbsp; Effective From &nbsp;&nbsp;  | Artefacts Impacted |
|------------------|---------------------|
| December 2026    | NIL             |

---

## Introduction 

The [OpenPeppol Interoperabiity Framework](https://peppol.org/documentation/governance-documentation/) has been formally adopted by both the Australian and New Zealand governments for eInvoicing. The framework will provide businesses with the opportunity to fully digitise the invoicing process, allowing them to pay invoices faster, improve efficiency, reduce incidents of fraud and refuse costs associated with invoice handling.

This guidance note should be read in conjunction with *Guidance Note 10 End User Identification*. 

## Background 

Analysis of the threat landscape has identified additional assessment of controls in place, are required to respond and mitigate a number of risks rated as high. These risks can be summarised in the threat statement below.

*An external threat actor or insider motivated by financial profit, a desire to cause business disruption, state sponsored or industrial espionage, accesses an element of the eInvoicing process. They then modify or collect business and invoice data as it is being processed, stored or transmitted by the systems involved in eInvoicing. This results in financial losses for the affected businesses, attention from the media, a loss of stakeholder confidence in the eInvoicing process and poor uptake of eInvoicing by businesses due to the perceived
risks.*

---

### OpenPeppol Internal Regulations – Security Policy 

Section 6 of the OpenPeppol [Internal Regulations](https://openpeppol.atlassian.net/wiki/spaces/AF/pages/3963191334/Internal+Regulations) requires that Service Providers (SPs) submit up to date and accurate security information to ensure they meet OpenPeppol's minimum security requirements.  

It was created to protect the confidentiality, integrity, and availability of the data and transactions processed through the Peppol network, and to ensure that the trust on which the network operates is supported by a consistent, independently verified security baseline across all participants. 

Under this policy, the security requirements applicable to all Peppol Certified SPs are: 
- ISO/IEC 27001 certification requirement (mandated by 1 October 2027) 
- Risk management 
- Third-party and supply chain security 
- Incident management 
- Business continuity 
- Access control and identity management, and 
- Privileged access management.

OpenPeppol provides further guidance on the [OpenPeppol ISO/IEC 27001 Implementation Plan](https://openpeppol.atlassian.net/wiki/spaces/Security/pages/5232230408/ISO+IEC+27001+Implementation+plan) to meet the mandatory requirements, milestones and non-compliance timeframes. 

---

### Requirements for Service Providers 

Section 9 of the [Service Provider Agreement](https://peppol.org/documentation/governance-documentation/service-provider-agreement/), outlines the roles and responsibilities of SPs acting on behalf of their End Users connected to the Peppol network. 

Section 9.4.5 states that an SP who provides Access Point (AP) and Service Metadata Publisher (SMP) services must provide support services to the End Users it services for reporting security incidents or breaches, including contact information, such as an e-mail address and telephone number, that can be used for reporting and incident management. 

Section 17 ensures that SPs are considering both confidentiality and data protection within all technical and organisational implementations, to ensure an appropriate level of security is applied across all data exchanges. 

SPs that fail to meet the confidentiality or security requirements may have their agreement terminated under section 22.  

--- 

### Specific Requirements 

SPs that provide AP and SMP services in Australia and New Zealand, are required to meet minimum and local security requirements. This is defined in the Australia and New Zealand [Peppol Authority Specific Requirements](https://peppol.org/documentation/governance-documentation/peppol-authority-specific-requirements/). 

--- 

### Guidance for Accreditation 

## Key Requirements 

SPs will be required to provide details and evidence of security compliance against the local requirements for accreditation with OpenPeppol, and demonstrate their continued compliance to maintain their accreditation via an annual review. 

The below table describes the information security requirements required by eInvoicing Service Providers.

| **Requirement** | **Detail** | **Evidence**
|-----------------|------------|------------|
| **Independent certification against ISO/IEC 27001** | Prospective SPs **should** consider the applicability of all controls within the standard, however the assessment **must** include suitable evidence for the following controls: <br>• Encryption key management<br>• Network segregation<br>• Audit logging<br>• Patch and vulnerability management program<br>• Information security awareness, education and training<br>• Physical and environmental security<br>• Operational procedures and responsibility<br>• System acquisition, development and maintenance – including secure coding practices<br>• System access control<br>• Personnel security<br>• Backup | Completed documentation demonstrating your conformance with the requirements (full control suite):<br>•Copy of certificate upon completion of independent certification <br>•Letter of Compliance Letter of Engagement. | 
| **Encryption at rest** | Business documents when stored are encrypted at rest. Encrypting data at rest can be full-disk, container, and application or database level encryption techniques. Encryption at rest should follow [Australian Government Information Security Manual (ISM) approved cryptographic algorithms and protocols](https://www.cyber.gov.au/ism) / [New Zealand Government Information Security Manual (ISM) cryptographic algorithm and protocols](https://nzism.gcsb.govt.nz/) | <br>•Screenshot showing encryption enabled at the database or disk level with the type of encryption at rest being used. <br>• When using ‘out of the box’ encryption a licensing agreement or screenshot showing ‘out of the box’ encryption at rest enabled. <br>•If using the infrastructure of a cloud provider to encrypt data at rest, an invoice or contract agreement could be provided or screenshot from within the cloud environment showing encryption enabled.<br>• Also, provide an encryption key management policy (including details such as generation, distribution, storage, access, renewal, revocation, rotation, complexity of key, recovery). Where encryption at rest is not viable, evidence must be provided of a full range of data protection controls. These examples must include: <br>•Screenshots that show entity or product name. <br>•User/system (service account) access control (including authentication and authorisation) and active logging and monitoring protocols. <br>•Intrusion Detection System/Intrusion Prevention System. <br>•Internal employee screening or vetting. <br>•Isolation of/and handling procedures for sensitive data including restrictions such as ‘need to know’ principles. | 
| **Security monitoring practices** | Security monitoring must be in place to detect and respond to cyber-attacks, channel or eDelivery network misuse and business threats, and include denial of service mitigations | Provide an Incident Response or Incident Management Plan - including details such as what actions will be taken where anomalies are detected, with the aim being to safeguard business continuity, assign accountability, and ensure rapid threat mitigation. This can be in the format of an incident response Checklist. <br><ins>Network / Infrastructure layer</ins> – relevant combinations of the below:<br>•Screen shots (product page, the management console page).<br>•Product purchase/ownership doco (e.g. receipts, front page of a contract of product/support/service).<br>•Configuration files.<br>•Photos of the product.<br>•Photos of SOC/SIEM centre (using the products).<br><ins>Application layer</ins> – relevant combination of the below. <br>•Screen shots of the function page in the application.<br>•Reports from the backend system: <br><ins>Transaction (data) layer</ins>:<br>•Reports from the backend system. | 
| **Encryption in transit (Access Points only)** | Business documents are encrypted in transit utilising TLS 1.2 or higher or another [Australian Government (ISM) approved cryptographic algorithm and protocols](https://www.cyber.gov.au/ism) / [New Zealand Government ISM cryptographic algorithm and protocols](https://www.nzism.gcsb.govt.nz/). | When directly connected, provide a screenshot of one of the below: <br>•SSL certificates <br>•Showing HTTPS protocol being enforced <br>•Call to API <br>•TLS handshake protocol being enforced. | 
| **Multifactor authentication (Access Points only)** | Required for all internal users, including **privileged** administration permissions (system/ database level), and external users that directly interact with a Peppol AP. Privileged user role as defined by the [Australian Government (ISM)](https://www.cyber.gov.au/ism) /[New Zealand Government ISM](https://nzism.gcsb.govt.nz/) | Combination of two of the below factors: <br>•Something you know <br>•Something you have <br>•Something you are.| 

---

**Version history**

| **Version** | **Date**         | **Change**                |
|-------------|------------------|---------------------------|
| 1.0         | 15 November 2019 | Initial published version |
| 2.0         | 21 December 2026 | Second published version |

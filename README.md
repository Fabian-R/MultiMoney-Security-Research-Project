# MultiMoney — Organizational Security Research Project

**Course:** Organizational Security

**Student:** Fabián Robles Ramírez

---

## Table of Contents

1. [Topic Formulation](#1-topic-formulation)
2. [Hypothesis](#2-hypothesis)
3. [Research Purpose](#3-research-purpose)
4. [Conceptual Reference Framework](#4-conceptual-reference-framework)
   - [Cybersecurity in Finance](#cybersecurity-in-finance)
   - [Information Security Policies](#information-security-policies)
   - [Technological Security Risk Management](#technological-security-risk-management)
   - [Corporate and IT Governance](#corporate-and-it-governance)
   - [Regulatory Compliance and Data Protection](#regulatory-compliance-and-data-protection)
5. [Working File Organization](#5-working-file-organization)
6. [Information Classification](#6-information-classification)
7. [Coding and Hierarchization](#7-coding-and-hierarchization)
8. [Information Validation](#8-information-validation)
9. [Data Selection](#9-data-selection)
10. [Final Schema Development](#10-final-schema-development)
11. [Analysis and Organization of Results](#11-analysis-and-organization-of-results)
12. [Bibliography](#12-bibliography)

---

## 1. Topic Formulation

The financial sector in Costa Rica is undergoing a profound digital transformation, marked by the proliferation of financial technology companies (FinTech) and the growing adoption of online banking services. This evolution is driven by greater internet penetration and the widespread use of mobile devices among the population. **MultiMoney**, as a key player in this landscape, has adopted a 100% digital business model, offering its services primarily through mobile applications and online platforms. This technological shift not only promises greater efficiency and accessibility, but also significantly expands the attack surface for cyber threats — making robust cybersecurity an indispensable component for operational integrity.

The relevance of cybersecurity in the financial sector is undeniable. Financial institutions are highly attractive targets for cybercriminals due to the sensitive nature of the data they handle and the potential for substantial monetary gains from successful breaches. The confidentiality, integrity, and availability of financial systems are fundamental to maintaining public trust and economic stability.

This urgency is accentuated by the national context, which has been the scene of significant cyber incidents. A notable example is the ransomware attack by the Conti group against several government entities in April 2022 — an event that led to the declaration of a national state of emergency and exposed the vulnerability of the country's digital infrastructure. Threats such as ransomware and phishing are consistently identified as the most sensitive and high-impact threats in Latin America, including Costa Rica. This active threat landscape demands a proactive and resilient cybersecurity posture for all entities, with greater emphasis on financial ones.

MultiMoney, as a financial services company supervised by the **Superintendency of Financial Entities (SUGEF)**, positions itself as an interesting case study. Its operating model — characterized by the absence of physical branches and the centralization of all operations at its main offices — underscores its dependence on a 100% digital process for service delivery. The company offers a range of innovative app-based financial products, including "Smart" savings accounts, personal credit lines, and cryptocurrency services. MultiMoney's strategic objective of *"Providing financial services and products with a high level of technology"* highlights its deep technological integration.

The digital nature of MultiMoney makes it a key actor in the modernization of financial services in Costa Rica. However, this position also implies that its operational continuity, customer trust, and market reputation depend entirely on the strength and resilience of its cybersecurity defenses. The risks inherent to a fully digital model, combined with the demonstrated threat landscape at the national level, make MultiMoney a highly relevant and critical case study for evaluating cybersecurity, policies, risks, and governance in the contemporary financial sector.

---

## 2. Hypothesis

The implementation of a cybersecurity strategy based on data analytics, combined with the adoption of an IT governance framework aligned with current financial regulations in Costa Rica, will result in a significant improvement in MultiMoney's cybersecurity effectiveness — reducing cybersecurity incidents and maintaining continuous and proactive regulatory compliance.

---

## 3. Research Purpose

To comprehensively analyze and evaluate cybersecurity practices, information security policies, technological risk management, and the IT governance structure at MultiMoney, and to contextualize these within the national landscape. This analysis will be conducted within the general framework of national regulations and prevailing industry trends, with the aim of identifying existing strengths and highlighting opportunities for strategic improvement and optimization.

---

## 4. Conceptual Reference Framework

### Cybersecurity in Finance

Cybersecurity in the financial sector is defined as the comprehensive protection of digital assets, information systems, and networks against unauthorized access, use, disclosure, disruption, modification, or destruction. Its primary objective is to guarantee the **confidentiality, integrity, and availability** (the CIA triad) of data and financial services — elements critical to maintaining market stability and consumer confidence.

Financial institutions face an ever-evolving spectrum of cyber threats. **Ransomware**, for example, is a type of malware that encrypts an organization's data and demands a ransom for its decryption. Its impact can be devastating, causing significant operational disruptions, financial losses, and reputational damage. The Conti group's ransomware attack on Costa Rican government entities in April 2022 is a compelling national example, demonstrating the sophistication and speed of these attacks. This incident underscores the urgent need for robust preventive measures and effective incident response plans within financial institutions like MultiMoney.

**Supply chain attacks** represent a growing risk. Financial institutions increasingly rely on a complex ecosystem of external vendors, software developers, and service partners. A vulnerability or breach in any of these external entities can propagate risks throughout the entire supply chain, potentially compromising the main organization's data or systems. MultiMoney's use of Paxos Trust Company for cryptocurrency custody is directly tied to the cybersecurity posture of its external custodian.

**Cyber resilience** refers to an organization's ability to anticipate, resist, recover from, and adapt to adverse cyber events. For a 100% digital entity like MultiMoney, resilience is not simply a best practice but a fundamental operational imperative. Ensuring business continuity minimizes service disruption and protects customer trust in the face of persistent and evolving cyber threats.

---

### Information Security Policies

Effective information security is built on a comprehensive set of policies and controls designed to protect data and systems.

**Access control** is fundamental, involving the establishment of robust mechanisms to ensure that only authorized individuals can access specific information and systems. This includes implementing the **principle of least privilege**, where users are granted only the minimum access necessary for their functions.

Given MultiMoney's 100% digital nature and its dependence on its mobile application, **cloud and mobile application security** is crucial. Policies must address the secure configuration and management of cloud infrastructure and mobile application development — including guiding users to download applications only from official stores and to keep their devices' operating systems and applications up to date.

**Third-party and vendor management** is a critical area. Policies must govern the selection, evaluation, and ongoing monitoring of external service providers that handle or have access to the organization's data or systems. This is a key requirement under the new **CONASSIF Agreement 5-24** and an industry standard practice. MultiMoney's outsourcing of cryptocurrency custody to Paxos falls directly under this policy area.

Beyond technical controls, a solid security culture is built through ongoing **awareness and training programs** for employees and customers. MultiMoney's public cybersecurity page demonstrates its commitment to educating users on the prevention of fraud, phishing, and SIM Swapping — constituting a crucial first line of defense. Internal training for employees on secure practices is equally essential.

While MultiMoney effectively communicates user-facing security tips and generally mentions data protection and encryption, publicly available details about its internal and technical security policies are limited. The recently approved **CONASSIF Agreement 5-24** establishes a strong regulatory mandate for MultiMoney to implement and formalize many of these internal security policies — both technical and procedural — ensuring a more mature and auditable security framework.

---

### Technological Security Risk Management

Effective risk management involves systematic processes for identifying, analyzing, and prioritizing cybersecurity risks. This includes assessing internal vulnerabilities (e.g., system misconfigurations, software failures) and external threats (e.g., sophisticated cyberattacks, emerging malware). MultiMoney's strategic objective of *"Promoting a strengthening and continuous improvement of comprehensive risk management"* indicates an organizational commitment to this process.

Once risks are identified, appropriate controls and countermeasures must be implemented to reduce their likelihood or impact, complemented by continuous monitoring of systems, networks, and user behavior to detect anomalies and potential incidents in real time.

A critical component of risk management is a well-defined **incident response plan** — involving processes for detecting, analyzing, containing, eradicating, recovering from, and conducting post-incident reviews of cyber events. The new **CONASSIF 5-24 regulation** explicitly demands detailed requirements for the classification, registration, and reporting of security incidents to the superintendencies.

**Cryptocurrency service risks** are notable and unusual compared to other financial entities in the country. MultiMoney's offering of cryptocurrency services introduces specific and elevated risks. The explicit disclaimer that crypto assets "are not backed by the Central Bank of Costa Rica (BCCR), SUGEF, or any governmental or foreign entity" and "are not insured against cyber theft or other means" transfers a significant portion of the cyber theft risk directly to the customer. This highlights a gap in traditional financial guarantees for these innovative products and underscores the importance of the external custodian's (Paxos) security.

The **CONASSIF Agreement 5-24** formalizes and demands rigorous incident management processes, elevating regulatory expectations toward a highly structured and accountable approach to cyber incidents.

---

### Corporate and IT Governance

Effective IT governance requires clearly defined roles, responsibilities, and accountability mechanisms at all organizational levels — from the Board of Directors to operational IT and security teams. MultiMoney's "corporate governance" and its "management team with a high professional profile" suggest structured leadership. The public availability of its "Corporate Governance Code" indicates a formal commitment to governance principles.

The **CONASSIF Agreement 5-24**, in effect since July 2024, represents a significant and highly prescriptive regulatory framework for IT governance and cybersecurity for all supervised financial entities in Costa Rica, including MultiMoney. Key requirements include:

- **Responsibilities:** Explicitly defines responsibilities for IT governance, information security, and digital operational resilience at various organizational levels.
- **Asset Classification:** Requires the classification of information assets based on their criticality and sensitivity.
- **Third-Party Management:** Details responsibilities for outsourcing information and IT services, including the identification, assessment, and ongoing monitoring of risks associated with critical third-party IT providers.
- **Organizational Structure:** Requires the establishment of dedicated units, organizational functions, operations centers, and technical committees specifically for information security and cybersecurity risk management.
- **Security Culture:** Emphasizes the development and implementation of plans to promote a robust information security and cybersecurity culture throughout the organization.
- **Framework Assessment:** Requires regular processes to evaluate the effectiveness of the IT governance and management framework.
- **External Audits:** Requires external IT audits to provide independent assurance on the effectiveness of IT governance and security controls.

---

### Regulatory Compliance and Data Protection

Regulatory compliance is a fundamental pillar for MultiMoney's operations, especially regarding data protection and cybersecurity.

**Law 8968** — the Law on the Protection of Persons with Respect to the Processing of their Personal Data, enacted in 2011 — is the foundational legislation governing the processing of personal data in Costa Rica. Its key aspects include:

- **Informational Self-Determination and Informed Consent:** Every person has the right to control their personal data, and express, precise, and unambiguous consent is required for data collection and processing.
- **Information Quality Principle:** Data must be current, truthful, accurate, and adequate for the purpose for which it was collected. There is an obligation to rectify or delete inaccurate or irrelevant data, and data generally cannot be retained for more than ten years unless dissociated from the individual.
- **Individual Rights:** The law guarantees individuals the right of access, rectification, or deletion of their personal data, and to consent to its transfer.
- **PRODHAB:** The Agency for the Protection of the Data of Inhabitants (PRODHAB) is the national data protection authority responsible for overseeing compliance. Databases used for distribution, dissemination, or commercialization must be registered with PRODHAB.
- **Breach Notification:** Entities managing personal data must inform PRODHAB and affected parties of any breach (loss, destruction, or misplacement of personal information) within five business days of the incident.
- **Serious Violations:** The law establishes severe sanctions for non-compliance, such as the collection, storage, or transmission of personal data without informed consent.
- **Future Outlook:** A bill is currently being discussed to update Law 8968 and align its provisions more closely with the principles of the EU's **General Data Protection Regulation (GDPR)**, indicating a trend toward stricter data protection standards.

For a digital entity like MultiMoney, adherence to data protection laws and financial regulations is not just a legal obligation, but a strategic imperative to build trust. Leveraging data analytics transforms compliance from a reactive and manual process into a proactive, intelligence-driven function — enabling MultiMoney to efficiently manage large volumes of data while identifying potential risks and ensuring adherence to complex regulatory requirements.

---

## 5. Working File Organization

The organization of the working file for a 100% digital financial entity like MultiMoney is fundamental to its cybersecurity, regulatory compliance, and operational efficiency. This is not merely about storing documents and information, but about establishing a structured system that guarantees the integrity, accessibility, and usefulness of information throughout its lifecycle.

For MultiMoney, this implies the implementation of a formal and well-documented cybersecurity framework for its IT infrastructure. This framework must define and implement security policies and procedures to prevent unauthorized access and breaches in information systems. The documentation of its cybersecurity program must be detailed — with policies, guidelines, and standards that are reviewed and updated annually and approved by senior management.

Best practices for data organization at MultiMoney should include:

- **Logical and Standardized Structure:** Establishing a consistent folder structure and file naming convention across all departments. This facilitates effortless information retrieval and prevents data loss.
- **Digitization and Standardization of Workflows:** MultiMoney should digitize and standardize its document workflows across all departments to increase operational efficiency. This includes secure document storage and file sharing, as well as the use of granular, role-based permissions to control access.
- **Lifecycle Data Management:** Implementing data retention and deletion policies to reduce the attack surface and compliance risk. This involves defining data lifecycle policies, using data classification tools to identify redundant information, and applying secure deletion methods such as shredding, wiping, or degaussing.
- **Clarity in Data Ownership:** Fostering clear data ownership to promote accountability for quality, security, and compliance.
- **Addressing Data Fragmentation:** Recognizing and mitigating the challenges of siloed data repositories — often the result of legacy systems or historical organizational structures — which can lead to data fragmentation and hinder integration and compliance.
- **Version Control and Backups:** Implementing rigorous version control for all critical documents and data, along with regular and tested backups to protect against data loss due to ransomware attacks, system failures, or accidental deletions.
- **Audits and Assessments:** Data organization must facilitate efficient audits and assessments. A well-organized hierarchical structure provides clarity and consistency to cybersecurity and data privacy documentation, which is crucial for compliance.

The foundation for robust data governance at MultiMoney includes establishing adequate processes, selecting appropriate vendors, and identifying the right resources to manage organizational data. A robust internal data organization is not only a cybersecurity best practice but a fundamental requirement for continuous and proactive regulatory compliance in the ever-dynamic financial sector.

---

## 6. Information Classification

Information classification is a systematic process of categorizing data based on its intrinsic sensitivity, strategic value, and criticality to the organization's operations and mission.

The fundamental principle guiding this categorization is most often the **CIA triad (Confidentiality, Integrity, Availability)**, where the potential impact of a breach or compromise on each of these aspects directly determines the appropriate classification level. NIST provides specific guidance, recommending the assignment of impact levels (Low, Moderate, High) for each component of the CIA triad. Critically, NIST advises applying the **"High Watermark Principle"**, where the highest impact level among the three (Confidentiality, Integrity, Availability) dictates the overall classification of the dataset. ISO 27001 further reinforces the importance of classification as a means to ensure an "appropriate level of protection" for information assets.

For a FinTech like MultiMoney that handles highly sensitive financial and personal data, the CIA triad transcends its theoretical definition to become a direct and quantifiable measure of business risk. The High Watermark Principle is particularly relevant for a digitally native company, as the compromise of a single high-impact attribute (e.g., the confidentiality of clients' financial data) can trigger a serious breach affecting the entire dataset, regardless of potentially lower impacts on integrity or availability. This inherently implies the need for MultiMoney to adopt a conservative and robust classification approach.

The proposed classification scheme consists of four levels:

**Level 1 — Public**
Information explicitly intended for general public consumption. Its unauthorized disclosure would have no adverse impact on the organization. Examples: marketing materials, public website content, general press releases, publicly available product descriptions.

**Level 2 — Internal**
Information designated for internal business use only. While its disclosure would have a limited adverse effect, it is not considered highly sensitive. Examples: internal memos, non-sensitive project plans, general HR policies, internal process documentation containing no sensitive data.

**Level 3 — Sensitive**
Information whose unauthorized disclosure could cause moderate risk or damage to MultiMoney. Examples: internal financial reports (non-client-specific), specifications for unlaunched products, aggregated and anonymized customer data, non-PII employee data.

**Level 4 — Restricted/Confidential**
The highest and most critical classification level, assigned to information whose unauthorized disclosure, alteration, or destruction would cause significant harm, substantial financial loss, severe legal sanctions, or irreparable reputational damage to MultiMoney. This category explicitly includes all data subject to the strict requirements of **Law 8968** and **CONASSIF 5-24**. This includes:

| Data Type | Description |
|---|---|
| **Client Financial Data** | Bank account numbers, detailed transaction histories, credit card details, investment portfolios |
| **Personally Identifiable Information (PII)** | Full names, residential addresses, national ID numbers, contact information, biometric data, social security numbers |
| **Authentication Data** | Login passwords, API keys, multi-factor authentication tokens |
| **Proprietary Business Information** | Source code, unpatented research, strategic business plans, internal security audit results, vulnerability assessment reports |
| **Third-Party Data** | Information received from or shared with external partners, particularly Paxos (cryptocurrency custody), where the custodian's security posture directly impacts MultiMoney's risk profile |

The "Restricted/Confidential" category is broad and of critical importance for a financial institution, encompassing not only direct customer data but also internal proprietary information and data managed by third parties. This highlights the widespread and strict need for robust security controls throughout the company's entire digital ecosystem — extending beyond its direct control to its supply chain.

---

## 7. Coding and Hierarchization

Coding, in the context of data management for cybersecurity and IT governance, refers to the systematic assignment of unique identifiers, standardized labels, or structured tags to classified information. Its primary purpose is to facilitate efficient management, rapid retrieval, and crucially, advanced analytical processing of data.

For example, the application of standardized labels to documents or data entries enables automated searching, compliance report generation, and seamless integration into sophisticated security tools such as **Security Information and Event Management (SIEM)** systems or **Data Loss Prevention (DLP)** solutions.

Without proper coding, the large volumes of data inherent to MultiMoney's digital operations could not be efficiently processed to detect security anomalies or identify control weaknesses.

**Hierarchization** involves structuring an organization's information logically and in layers, progressing from high-level strategic principles to granular operational details. The **Secure Controls Framework (SCF)** offers an exemplary model for this hierarchical approach, highly compatible with MultiMoney's secure operations:

**Policy**
The foundational layer. High-level statements that articulate senior management's overall intent and strategic direction regarding cybersecurity and IT governance. For MultiMoney, this includes its general cybersecurity policy, specifically aligned with its strategic objective of *"Providing financial services and products with a high level of technology."*

**Standard**
Situated above policies, standards provide more specific and actionable requirements derived directly from general policies. They define the detailed best practices needed for effective policy implementation. Example: a comprehensive standard requiring multi-factor authentication (MFA) for all critical systems.

**Guideline**
Operating at a more flexible level, guidelines offer additional context, recommendations, and practical advice for specific scenarios — providing adaptability when professionals face unique or evolving situations. Examples: guidelines for secure remote work protocols or for handling specific types of cryptocurrency transactions.

**Procedure**
This layer forms the operational backbone of daily cybersecurity activities, breaking down standards into precise, step-by-step instructions. Procedures ensure consistency and repeatability in security practices. Example: a detailed incident response procedure outlining the steps for detecting, analyzing, containing, eradicating, recovering from, and conducting post-incident reviews of cyber events — an explicit requirement of CONASSIF 5-24.

**Technology-Specific Baseline**
Situated at the most granular level, these baselines define the specific security configurations and settings required for various systems, applications, and devices. They ensure that technology is configured in alignment with industry-recognized secure practices. Example: secure configuration baselines for MultiMoney's cloud infrastructure, mobile application development environments, or network devices.

This hierarchical structure is far more than an organizational preference — it is a fundamental requirement for establishing scalable, auditable, and resilient IT governance. A well-organized hierarchical structure brings clarity to the complex landscape of cybersecurity and data privacy documentation, ensuring each document has a defined role and place in the overall structure, reducing confusion and improving implementation consistency.

---

## 8. Information Validation

The verification of the relevance of materials was carried out by evaluating the authority and pertinence of each source. For example, regulatory documents from the **Ministry of Science, Innovation, Technology and Telecommunications (MICITT)** and the **National Council for the Supervision of the Financial System (CONASSIF)** represent the highest regulatory authority in the country, conferring unquestionable weight to their guidelines for any compliance analysis. Similarly, MultiMoney's public information — although limited in technical details — is fundamental to understanding its business model and external cybersecurity communication strategy. Finally, data analytics literature provides the conceptual framework needed to underpin the research's main argument.

The integration of theoretical and empirical information was achieved by using conceptual reference frameworks — such as the CIA triad and the **Governance, Risk and Compliance (GRC)** model — as a lens through which MultiMoney's practices were examined. This approach not only allowed data to be organized coherently, but also enabled the identification of causal relationships and the formulation of deeper conclusions. The interconnection between regulations (what the company must do), the company's practices (what it does), and industry models (what it could do) is the guiding thread of this analysis.

---

## 9. Data Selection

The proper management of information assets is a fundamental requirement for cybersecurity and compliance in a 100% digital financial entity. For MultiMoney, this implies the implementation of a rigorous data classification scheme.

The **High Watermark Principle** dictates that the highest impact level — whether in confidentiality, integrity, or availability of a dataset — must dictate its overall classification. Given that a breach in the confidentiality of clients' financial data represents a "high impact" risk, most of MultiMoney's information assets must be treated under the strictest classification.

The proposed four-level classification scheme, each with its own handling rules and access controls:

| Level | Name | Description | Examples |
|---|---|---|---|
| 1 | **Public** | Information intended for general consumption. No adverse impact from unauthorized disclosure. | Marketing material, press releases |
| 2 | **Internal** | For internal use with limited disclosure risk. | Non-sensitive internal memos |
| 3 | **Sensitive** | Disclosure could cause moderate damage. | Aggregated customer data without PII |
| 4 | **Restricted/Confidential** | Highest and most critical level. Subject to Law 8968 and CONASSIF 5-24. | Client financial data, full PII, authentication credentials, source code, third-party data (Paxos) |

---

## 10. Final Schema Development

IT governance requires a logical and hierarchical structure for security documentation, ensuring alignment from strategic direction to daily execution. The **Secure Controls Framework (SCF)** offers an ideal model for MultiMoney:

**Policy** — The highest layer. Strategic statements from senior management establishing the overall cybersecurity intent. For MultiMoney, this aligns with its objective of *"Providing financial services and products with a high level of technology."*

**Standard** — Provides specific and actionable requirements derived directly from policies. For MultiMoney, an example would be the requirement of multi-factor authentication (MFA) for all critical systems.

**Guideline** — Offers recommendations and practical advice for specific scenarios, providing flexibility. Examples: guidelines for secure remote work protocols or for handling cryptocurrency transactions.

**Procedure** — The operational layer. Breaks down standards into precise step-by-step instructions. A detailed incident response procedure is a key example and an explicit requirement of the new CONASSIF 5-24.

**Technology-Specific Baseline** — The most granular level. Defines specific security configurations for systems, applications, and devices. This is crucial for MultiMoney's cloud infrastructure and mobile applications.

This hierarchical structure is not simply a file organization system — it is a fundamental requirement for scalable and auditable IT governance. It allows external auditors, as required by CONASSIF 5-24, to trace accountability from a strategic policy down to a specific technical control, ensuring that MultiMoney's "Corporate Governance" translates into practical and effective risk management.

---

## 11. Analysis and Organization of Results

MultiMoney's operating model — characterized by its 100% digital approach — presents a paradigmatic case study for the evaluation of cybersecurity in the modern financial sector. This analysis delves into the company's risk management and security policies, confronting them with the regulatory environment and sector trends in Costa Rica.

### Cybersecurity Posture and National Context

MultiMoney's cybersecurity posture is intrinsically linked to its digital nature and the national context. The business model — lacking physical branches and centralizing all operations online — significantly expands the attack surface for cyber threats. This risk is compounded by the history of high-profile incidents in Costa Rica, such as the Conti ransomware attack on government entities in 2022. This event was not an isolated incident, but an indicator of the systemic vulnerability of the country's digital infrastructure. MultiMoney's resilience depends not only on its internal defenses, but also on the strength of the digital ecosystem in which it operates. Its capacity to anticipate and resist adverse cyber events is, to some extent, subject to "country risk" and the security quality of its local service providers, such as those in telecommunications and cloud services.

### Cryptocurrency Risk and Third-Party Dependency

MultiMoney's offering of cryptocurrency services introduces an additional layer of technological risk that is notable and distinguishable from other traditional financial entities in the country. While the company outsources the custody of these assets to Paxos Trust Company — a regulated entity in the United States — this risk mitigation strategy simultaneously creates a critical dependency and a supply chain risk.

The security of MultiMoney's assets and those of its customers is ultimately tied to this third party's security posture. Despite the outsourcing arrangement, MultiMoney's reputation is what is at stake if an incident affects Paxos. A disclaimer exempting MultiMoney from liability for cyber theft transfers the direct financial risk to the customer. While this practice may be legal, the long-term reputational impact and erosion of customer trust following a massive loss cannot be transferred and represent an inherent brand risk.

### Information Security Policies and the CONASSIF 5-24 Gap

MultiMoney's information security is based on a combination of public awareness practices and, presumably, internal policies. The company demonstrates a commitment to customer education by publishing guides and tips to prevent fraud, phishing, and SIM Swapping on its website. This user guidance constitutes a crucial first line of defense in a business model that depends on the security of customers' mobile devices. However, publicly available information about its internal security policies is limited.

This lack of public visibility contrasts with new regulatory demands. The **CONASSIF Agreement 5-24**, in force since July 2024, establishes a prescriptive mandate for the formalization and documentation of internal security policies. It not only requires third-party management, asset classification, and external auditing, but also demands the establishment of a robust and auditable IT governance framework.

Regulation acts as a catalyst driving MultiMoney to mature its security approach. The need to comply with CONASSIF 5-24 compels the company to close the gap between **perceived security** (what it communicates to its customers) and **actual security** (its internal and technical controls). This formalization process is essential to ensure that its operational resilience is backed by solid policies and procedures — not just user education.

### Validation of the Research Hypothesis

The systematic analysis of MultiMoney's practices, in the context of the national regulatory framework, validates the research hypothesis. The implementation of a cybersecurity strategy based on data analytics, combined with the adoption of an IT governance framework aligned with current regulations, will result in a significant improvement in MultiMoney's cybersecurity effectiveness — translating into fewer incidents and the maintenance of continuous and proactive regulatory compliance.

The governance framework, reinforced by **CONASSIF Agreement 5-24** and **Law 8968**, provides the necessary structure to establish auditable roles, responsibilities, and procedures. However, this structure alone is a skeleton. Data analytics — with its capacity to process large volumes of information in real time — provides the operational intelligence and the "muscles" for that structure to function proactively. By enabling early detection of anomalies and the automation of compliance, analytics transforms security from a reactive cost into a competitive advantage — essential for a 100% digital entity.

---

## 12. Bibliography

- SCF Council. (January 16, 2024). *The Hierarchical Nature of Cybersecurity Documentation*. Secure Control Frameworks. Retrieved from: https://securecontrolsframework.com/blog/hierarchical-nature-of-cybersecurity-documentation/

- Asamblea Legislativa. (July 7, 2011). *Law on the Protection of Persons with Respect to the Processing of their Personal Data No. 8968*. Sistema Costarricense de Información Jurídica. Retrieved from: http://www.pgrweb.go.cr/scij/Busqueda/Normativa/Normas/nrm_texto_completo.aspx?param1=NRTC&nValor1=1&nValor2=70975&nValor3=85989&strTipM=TC

- Banco Central de Costa Rica. (September 30, 2024). *Specific Cybersecurity Policies*. Retrieved from: https://www.bccr.fi.cr/transparencia-institucional/Doc_Seguridad_Informacion/Politicas_Especificas_Ciberseguridad.pdf

- Beggan, N. (May 23, 2023). *Data Management Best Practices for Financial Institutions*. Cherry Bekaert. Retrieved from: https://www.cbh.com/insights/podcasts/data-management-best-practices-for-financial-institutions/

- CONASSIF. (August 5, 2024). *CONASSIF Agreement 5-24 — General Regulation on IT Governance and Management*. SUGEF. Retrieved from: https://www.sugef.fi.cr/normativa/normativa_transversal/documentos/CONASSIF%205-24%20(v01%205%20agosto%202024).pdf

- DataManagementU. (March 7, 2025). *Data Governance in Banking: Key Insights and Best Practices*. Retrieved from: https://www.ewsolutions.com/what-is-data-governance-in-banking/

- Doshi, B. (July 1, 2025). *Cybersecurity Best Practices for Businesses*. Microminder Cyber Security. Retrieved from: https://www.micromindercs.com/blog/cyber-security-best-practices-for-businesses

- Fitzgerald, A. (February 5, 2025). *Data Classification: Explaining the What, Why, and How*. SecureFrame. Retrieved from: https://secureframe.com/blog/data-classification

- Florida International University. (n.d.). *IRB Data Management Security Tips*. Retrieved from: https://research.fiu.edu/irb/data-management-security/

- Harán, J. M. (July 22, 2022). *Details of how the Conti ransomware attack on Costa Rica occurred*. WeLiveSecurity. Retrieved from: https://www.welivesecurity.com/la-es/2022/07/22/detalles-como-produjo-ataque-conti-organismos-costa-rica/

- Irwin, L. (August 30, 2022). *What is ISO 27001 Information Classification?* IT Governance. Retrieved from: https://www.itgovernance.co.uk/blog/what-is-information-classification-and-how-is-it-relevant-to-iso-27001

- Kelly, B. (May 7, 2021). *Security threats in financial services*. GlobalSign. Retrieved from: https://www.globalsign.com/es/blog/5-friday-5-security-threats-facing-financial-services-industry

- Mandelecha, A. (April 7, 2025). *NIST Data Classification Guidelines Explained*. Strac. Retrieved from: https://www.strac.io/blog/nist-data-classification

- Markiewicz, M. (May 5, 2025). *Cybersecurity for Financial Services: Best Practices*. Netguru. Retrieved from: https://www.netguru.com/blog/cybersecurity-best-practices-finance-services

- MICITT. (2023). *National Cybersecurity Strategy*. Ministry of Science, Innovation, Technology and Telecommunications. Retrieved from: https://www.micitt.go.cr/sites/default/files/2023-06/Estrategia-Nacional-de-Ciberseguridad-MICITT-2023-2027.pdf

- Moody's. (June 28, 2024). *Credit Rating Maintenance Report — Financiera MultiMoney, S.A.* Retrieved from: https://moodyslocal.cr/wp-content/uploads/pdfs/7033_inf10552024financieramultimoney0324.pdf

- MultiMoney. (May 2023). *Privacy Policies*. Retrieved from: https://multimoney.com/cr/politicas-de-privacidad

- MultiMoney. (2025). *Who are we?* Retrieved from: https://www.multimoney.com/cr

- MultiMoney. (2025). *Invest in Crypto with MultiMoney*. Retrieved from: https://landings.multimoney.com/cripto/inverti-en-cripto

- MultiMoney. (2025). *Digital Protection: Cybersecurity*. Retrieved from: https://landings.multimoney.com/ciberseguridad

- Proofpoint. (2025). *Cybersecurity Analytics*. Retrieved from: https://www.proofpoint.com/es/threat-reference/cybersecurity-analytics

- Sabella, D. (April 10, 2025). *Cybersecurity for TPAs: Best Practices for Protecting Client Data*. Payroll Integrations. Retrieved from: https://www.payrollintegrations.com/insights/cybersecurity-for-tpas-best-practices-for-protecting-client-data

- Secoda. (September 16, 2024). *What is Data Tagging?* Retrieved from: https://www.secoda.co/glossary/data-tagging

- van Enckevort, B. (March 20, 2025). *Data Classification for Financial Institutions in the Age of SaaS Applications*. Metomic. Retrieved from: https://www.metomic.io/resource-centre/data-classification-for-financial-institutions

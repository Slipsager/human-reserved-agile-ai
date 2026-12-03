# EU AI Act Compliance Checklist (Jira Structure)

This checklist is structured to be imported or copied directly into Jira as **Epics**, **Stories/Tasks**, and **Sub-tasks**. It covers the core obligations under Regulation (EU) 2024/1689 (EU AI Act).

---

## Epic 1: AI Governance & Inventory Discovery
**Goal:** Identify all AI systems in use or development, determine the organization's role, and establish foundational governance.

### Task 1.1: Establish AI System Inventory
- [ ] **Sub-task:** Audit all internal tools, third-party SaaS integrations, and proprietary models to identify AI systems (per Art. 3(1) definition).
- [ ] **Sub-task:** Document the intended purpose, deployment context, and geographic reach (EU market/users) for each AI system.
- [ ] **Sub-task:** Assign a System Owner and Technical Lead to each identified AI system in Jira.

### Task 1.2: Determine Operator Role (Per System)
- [ ] **Sub-task:** Classify the organization's legal role for each system: **Provider**, **Deployer**, **Importer**, **Distributor**, or **Product Manufacturer** (Art. 2 & 3).
- [ ] **Sub-task:** Assess if any modifications or rebranding of third-party AI systems elevate the organization's role from *Deployer* to *Provider* (Art. 25).

### Task 1.3: AI Literacy & Staff Training (Mandatory since Feb 2025)
- [ ] **Sub-task:** Assess current AI literacy levels across technical, legal, and operational teams (Art. 4).
- [ ] **Sub-task:** Roll out role-specific AI Act compliance and risk awareness training for staff and contractors operating AI systems.
- [ ] **Sub-task:** Log training completion records for audit readiness.

---

## Epic 2: Risk Classification & Prohibited Practices Screening
**Goal:** Screen out banned AI practices and categorize remaining systems into their statutory risk tiers.

### Task 2.1: Screen for Prohibited AI Practices (Art. 5 - Mandatory since Feb 2025)
- [ ] **Sub-task:** Verify the system does not use subliminal, manipulative, or deceptive techniques to distort behavior.
- [ ] **Sub-task:** Verify the system does not exploit vulnerabilities due to age, disability, or socio-economic status.
- [ ] **Sub-task:** Confirm no biometric categorization is used to infer sensitive attributes (race, political opinions, sexual orientation, etc.).
- [ ] **Sub-task:** Confirm no untargeted scraping of facial images from the internet or CCTV for facial recognition databases.
- [ ] **Sub-task:** Confirm no emotion recognition is used in the workplace or educational institutions (unless for medical/safety reasons).
- [ ] **Sub-task:** Confirm no social scoring or predictive policing based solely on profiling is taking place.

### Task 2.2: High-Risk AI Assessment (Art. 6 & Annex I / Annex III)
- [ ] **Sub-task:** Check if the AI system is a safety component of a product covered by EU harmonization legislation (Annex I).
- [ ] **Sub-task:** Check if the AI system falls under Annex III high-risk use cases (Biometrics, Critical Infrastructure, Education, Employment/HR, Essential Private/Public Services, Law Enforcement, Migration/Border Control, Justice).
- [ ] **Sub-task:** If claiming an Art. 6(3) exemption (system does not pose a significant risk of harm), document the formal written assessment prior to market placement/use.

### Task 2.3: Limited Risk (Transparency) Assessment (Art. 50)
- [ ] **Sub-task:** Identify if the system interacts directly with natural persons (e.g., chatbots, virtual assistants).
- [ ] **Sub-task:** Identify if the system generates synthetic audio, image, video, or text content (GenAI / Deepfakes).

---

## Epic 3: High-Risk AI Requirements (Providers)
**Goal:** Fulfill strict technical, data, and procedural obligations for High-Risk AI systems before placing them on the market or putting them into service (Art. 8–15).

### Task 3.1: Risk Management System (Art. 9)
- [ ] **Sub-task:** Establish a continuous, iterative risk management lifecycle across the entire AI system lifecycle.
- [ ] **Sub-task:** Identify, analyze, and document known and reasonably foreseeable risks to health, safety, and fundamental rights.
- [ ] **Sub-task:** Implement and test risk mitigation measures; document residual risks.

### Task 3.2: Data & Data Governance (Art. 10)
- [ ] **Sub-task:** Establish data governance practices for training, validation, and testing datasets (collection, labeling, cleaning, aggregation).
- [ ] **Sub-task:** Conduct bias detection and mitigation assessments across demographic groups relevant to the intended purpose.
- [ ] **Sub-task:** Verify datasets are relevant, sufficiently representative, and as free of errors and complete as possible.

### Task 3.3: Technical Documentation & Record-Keeping (Art. 11 & 12)
- [ ] **Sub-task:** Draft comprehensive Annex IV Technical Documentation (architecture, algorithms, training methodologies, validation metrics, risk management).
- [ ] **Sub-task:** Implement automated logging capabilities (event recording) to ensure traceability throughout the system's lifecycle.

### Task 3.4: Transparency & Human Oversight (Art. 13 & 14)
- [ ] **Sub-task:** Draft clear "Instructions for Use" for downstream deployers covering capabilities, limitations, accuracy metrics, and foreseeable misuse.
- [ ] **Sub-task:** Design and implement Human-in-the-Loop (HITL) or Human-on-the-Loop (HOTL) interface controls.
- [ ] **Sub-task:** Build technical mechanisms allowing human operators to understand outputs, override decisions, or execute a "stop" button.

### Task 3.5: Accuracy, Robustness & Cybersecurity (Art. 15)
- [ ] **Sub-task:** Define and benchmark appropriate levels of accuracy, robustness, and consistency; declare metrics in the instructions for use.
- [ ] **Sub-task:** Conduct adversarial testing against AI-specific vulnerabilities (data poisoning, model evasion, prompt injection, model inversion).

---

## Epic 4: High-Risk AI Obligations (Deployers)
**Goal:** Ensure compliant operational use of third-party or internal High-Risk AI systems (Art. 26–27).

### Task 4.1: Operational Governance & Oversight
- [ ] **Sub-task:** Implement technical and organizational measures to ensure the system is used strictly in accordance with the Provider's Instructions for Use.
- [ ] **Sub-task:** Assign competent, trained human oversight personnel with authority to intervene.
- [ ] **Sub-task:** Ensure input data controlled by the organization is relevant and representative for the intended purpose.

### Task 4.2: Monitoring, Logging & Incident Reporting
- [ ] **Sub-task:** Continuously monitor system operation for anomalies or risks; suspend use if a serious risk is identified.
- [ ] **Sub-task:** Retain automatically generated system logs for at least 6 months (or longer if required by sector-specific law).
- [ ] **Sub-task:** Establish a workflow to report serious incidents or malfunctions to the Provider and relevant national authorities.

### Task 4.3: Fundamental Rights & Workplace Notifications
- [ ] **Sub-task:** Inform workers and their representatives before deploying a High-Risk AI system in the workplace (Art. 26(7)).
- [ ] **Sub-task:** Inform affected individuals when they are subject to decisions made or assisted by a High-Risk AI system (Art. 26(11)).
- [ ] **Sub-task:** Perform and notify authorities of a **Fundamental Rights Impact Assessment (FRIA)** prior to deployment (mandatory for public bodies and private entities providing essential public services, credit scoring, or life/health insurance - Art. 27).

---

## Epic 5: General-Purpose AI (GPAI) & Transparency Compliance
**Goal:** Comply with rules for GPAI models (Art. 51–56) and specific transparency disclosures (Art. 50).

### Task 5.1: Transparency Disclosures (Art. 50)
- [ ] **Sub-task:** Implement clear UI disclosures informing users they are interacting with an AI system (unless obvious from context).
- [ ] **Sub-task:** Implement machine-readable watermarking/metadata marking (e.g., C2PA) for synthetic audio, image, video, or text outputs.
- [ ] **Sub-task:** Add visible labels/disclosures for deepfakes and AI-generated text published to inform the public on matters of public interest.

### Task 5.2: General-Purpose AI (GPAI) Provider Obligations (If Applicable)
- [ ] **Sub-task:** Maintain up-to-date technical documentation (Annex XI) and make information available to downstream providers (Annex XII).
- [ ] **Sub-task:** Implement a policy to comply with EU Copyright Law (including respecting Text and Data Mining opt-outs).
- [ ] **Sub-task:** Publish a sufficiently detailed summary of the content used for training the GPAI model using the AI Office template.
- [ ] **Sub-task:** *(If Systemic Risk > $10^{25}$ FLOPs)* Conduct adversarial model evaluations, track/report serious incidents, and ensure heightened cybersecurity protections (Art. 55).

---

## Epic 6: Conformity Assessment, Registration & Post-Market Monitoring
**Goal:** Complete formal market-entry procedures and maintain ongoing compliance post-launch.

### Task 6.1: Quality Management & Conformity Assessment (Art. 17 & 43)
- [ ] **Sub-task:** Establish a formal Quality Management System (QMS) documenting compliance policies, design controls, and testing procedures.
- [ ] **Sub-task:** Execute the applicable Conformity Assessment procedure (internal control per Annex VI, or Notified Body assessment per Annex VII for biometrics/specific Annex I systems).

### Task 6.2: EU Declaration of Conformity, CE Marking & Registration (Art. 47–49)
- [ ] **Sub-task:** Draft and sign the written EU Declaration of Conformity (Annex V) and retain it for 10 years.
- [ ] **Sub-task:** Affix the visible, legible **CE marking** to the High-Risk AI system or its documentation.
- [ ] **Sub-task:** Register the system and organization in the **EU Database for High-Risk AI Systems** prior to market placement or deployment.

### Task 6.3: Post-Market Monitoring & Incident Response (Art. 72–73)
- [ ] **Sub-task:** Implement a Post-Market Monitoring plan to actively collect and analyze performance data throughout the system's lifetime.
- [ ] **Sub-task:** Establish a Serious Incident Reporting SOP (must report to market surveillance authorities within 2 to 15 days depending on severity).

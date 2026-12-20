<div align="center">
  <img src="assets/animated-banner.svg" width="100%" alt="MediCare — Healthcare EHR SaaS UX" />
</div>

# 🏥 MediCare — Next-Gen Clinic & Healthcare Operations SaaS

<div align="center">

### **End-to-End Product Design, Electronic Health Record (EHR) Workflows & Clinical Operations System**

[![Figma](https://img.shields.io/badge/Figma-Design_System-F24E1E?style=for-the-badge&logo=figma&logoColor=white)](https://figma.com)
[![Role](https://img.shields.io/badge/Role-Lead_UI%2FUX_Designer-007ACC?style=for-the-badge)](https://rahaman1721.framer.website)
[![Domain](https://img.shields.io/badge/Domain-Healthcare_SaaS-10B981?style=for-the-badge)](https://rahaman1721.framer.website)
[![Accessibility](https://img.shields.io/badge/Accessibility-WCAG_2.2_AA-6366F1?style=for-the-badge)](https://rahaman1721.framer.website)

<br/>

Designed by **[Obaidhur Rahaman](https://rahaman1721.framer.website)** · Full Stack Developer & UI/UX Designer  
*Bridging clinical efficiency, zero-cognitive-overload data visualization, and HIPAA-compliant healthcare workflows.*

</div>

---

## 📌 Executive Summary

**MediCare** is an enterprise-grade Clinical Practice & Electronic Health Records (EHR) SaaS platform designed for multi-specialty outpatient clinics, diagnostic centers, and healthcare providers. 

Modern clinical professionals spend up to **40% of their daily consultation time** navigating fragmented legacy medical interfaces, leading to physician burnout, patient queue bottlenecks, and medical billing discrepancies. MediCare solves this through:

- **Unified Clinical Triage**: Streamlined patient flow tracking from check-in to consultation, diagnosis, and billing.
- **Cognitive-Load Reduction**: High-density medical dashboards organized with progressive disclosure, reducing diagnostic review time.
- **Financial & Insurance Transparency**: Automated insurance claims reconciliation, copay handling, and revenue reporting.
- **Secure Multi-Role Access**: Granular permission boundaries between Chief Physicians, Resident Doctors, Nursing Staff, Lab Technicians, and Billing Accountants.

---

## 🏗️ System Architecture & Clinical Data Flow

MediCare unifies clinical encounters, electronic health records (EHR), lab orders, and healthcare revenue cycles into a **continuous, closed-loop clinical data stream**.

```mermaid
flowchart TD
    subgraph PatientIngestion ["🏥 Patient Ingestion & Triage"]
        CheckIn["Reception Check-In & Identity Verification"]
        VitalsTriage["Nurse Triage Station (BP, SpO2, Temp, Allergies)"]
        OPDQueue["Dynamic OPD Queue Manager (Urgency Sorting)"]
    end

    subgraph ClinicalEncounter ["🩺 Physician Consultation & Diagnostic Hub"]
        EHRTimeline["Longitudinal Electronic Health Record Timeline"]
        PrescriptionGen["1-Click E-Prescription & Drug Interaction Check"]
        LabOrder["Diagnostic Lab & Radiology Investigation Order"]
    end

    subgraph DiagnosticsAndLab ["🔬 Laboratory & Telemetry Workflow"]
        SampleCollection["Barcode Specimen Tracking"]
        AnalyzerInterface["Biomarker Analyzer Telemetry"]
        AbnormalAlert["Automated Abnormal Biomarker Alert Engine"]
    end

    subgraph FinancialCycle ["💳 Healthcare Finance & Revenue Management"]
        ClaimAdjudication["Insurance Policy & Pre-Authorization Check"]
        ItemizedInvoice["Automated CPT / Consultation Billing Engine"]
        PaymentReconciliation["Copay Gateway & Accounts Ledger"]
    end

    CheckIn --> VitalsTriage --> OPDQueue
    OPDQueue --> EHRTimeline
    EHRTimeline --> PrescriptionGen & LabOrder
    
    LabOrder --> SampleCollection --> AnalyzerInterface --> AbnormalAlert
    AbnormalAlert --> EHRTimeline
    
    PrescriptionGen & LabOrder --> ClaimAdjudication --> ItemizedInvoice --> PaymentReconciliation
```

### 🔬 Clinical Data Flow & Safety Breakdown

1. **Continuous Triage Synchronization**:
   - Nurse vitals entry immediately updates the physician's active OPD queue. High-risk parameters (e.g. Systolic BP > 160 or oxygen saturation < 92%) trigger ambient crimson highlight indicators.
2. **Physician Cognitive Offloading**:
   - The consultation workspace auto-completes frequent drug regimens and performs instant contraindication checks against recorded patient allergies, preventing adverse drug reactions.
3. **Closed-Loop Diagnostic & Billing Reconciliation**:
   - Diagnostic investigation requests route straight to the laboratory station; upon result verification, findings synchronize back into the patient's encounter note while generating itemized insurance claims with zero manual billing re-entry.

---

## 🖼️ High-Fidelity Design Artifacts & Production Screens

### 1. Secure Role-Based Authentication & Gateway
Multi-tier secure sign-in supporting biometric verification, role-based departmental routing (Clinical, Nursing, Admin, Finance), and HIPAA/GDPR privacy compliance notices.

![Authentication & Security Gateway](screens/01-authentication.png)

---

### 2. Clinical Command Center & Executive Dashboard
Real-time clinic telemetry showing active patient counts, doctor availability, appointment breakdown, daily outpatient volume, bed utilization, and emergency alert indicators.

![Executive Clinical Dashboard](screens/02-clinical-dashboard.png)

---

### 3. Patient Journey & Clinic Operations Workflow
Centralized OPD queue management, active encounter monitoring, vitals entry, past medical history timeline, and electronic prescriptions (e-Rx) with drug interaction warnings.

![Clinic Operations & Patient Queue](screens/03-clinic-operations.png)

---

### 4. Healthcare Finance, Billing & Accounts
Automated insurance claims adjudication, patient copay tracking, itemized invoice generators, multiple payment gateway integrations, and financial ledger audit trails.

![Healthcare Finance & Billing](screens/04-finance-and-accounts.png)

---

### 5. Diagnostic Laboratory & Radiology Reports
Structured diagnostic investigation viewer, longitudinal lab parameter tracking, automated abnormal biomarker highlights, and one-click specialist referral reports.

![Diagnostic Reports & Investigation Hub](screens/05-diagnostic-reports.png)

---

## 🧠 Design Philosophy & Healthcare UX Principles

| Principle | Implementation in MediCare |
|:---|:---|
| **Zero Cognitive Friction** | Clinical environments are high-stress. Critical patient metrics (vitals, allergies, emergency flags) are surfaced with persistent visual hierarchy and semantic color tokens. |
| **Fitts's Law for Rapid Prescriptions** | Frequently prescribed dosages and test investigations are mapped to 1-click preset chips, eliminating repetitive typing for physicians. |
| **WCAG 2.2 Level AA Accessibility** | High-contrast data grids (minimum 4.5:1 text contrast), large interactive tap targets (≥ 44×44px), and keyboard shortcuts (`Cmd/Ctrl + K` global patient search). |
| **Audit Trails & Data Integrity** | Every prescription amendment and payment alteration requires explicit confirmation with logged timestamps. |

---

## 🎨 Design System & Visual Tokens

- **Primary Clinical Blue (`#0284C7`)**: Communicates trust, precision, and clinical authority.
- **Sterile Mint / Health Green (`#10B981`)**: Signals completed encounters, verified tests, and settled payments.
- **Diagnostic Alert Amber (`#F59E0B`)**: Highlights pending approvals, insurance claims under review, and borderline biomarker results.
- **Critical Red (`#EF4444`)**: Reserved exclusively for medical contraindications, severe allergies, and emergency room reroutes.
- **Typography**: Inter / Plus Jakarta Sans — engineered for legibility across tabular numbers and high-density patient rosters.

---

## 🛠️ Tools & Deliverables

- **Design Tool**: Figma (Auto-layout 5.0, Component Variants, Interactive States, Design Tokens).
- **Deliverables**: Complete 5-screen desktop SaaS suite, clickable design prototype, typography scale, component library, and responsive design guidelines.
- **Target Users**: Multi-specialty Clinic Owners, Chief Medical Officers (CMO), Consulting Physicians, Practice Managers, and Healthcare Billing Specialists.

---
---

---

## 👨‍💻 Author, Engineering Scope & Hiring Availability

**Obaidhur Rahaman** — **Healthcare SaaS & EHR UI/UX Designer (Figma · Clinical Workflows)**  
**Education:** B.E. ECE (Anna University Regional Campus Madurai) · Diploma CSE · Webflow & UI/UX Certified  
**Languages:** Tamil · English · Hindi  

- **Project Verified Impact (`medicare-clinic-management-ux`):** Designed clinic triage queues, abnormal biomarker alerts, doctor-patient scheduling, and EHR insurance/billing interfaces focused on rapid scannability.
- **Career Transition — Immediate Joining (Currently Working):** Seeking a stronger **career growth opportunity** and ready for an **immediate / fast-track transition** across full-time, hybrid, on-site, or remote roles:
  - **Priority 1 (India):** **Chennai · Madurai · Coimbatore · Tamil Nadu · Bengaluru**
  - **Priority 2 (APAC):** **Singapore** *(Open to relocation / remote)*
  - **Priority 3 (GCC):** **Dubai (UAE) · Abu Dhabi · Saudi Arabia (Riyadh / Jeddah / KSA)**

<div align="center">

[![Career Switch](https://img.shields.io/badge/Career_Switch-Immediate_Transition-10B981?style=for-the-badge&logo=checkmarx&logoColor=white)](mailto:rahaman171920@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-rahaman1721.framer.website-6366F1?style=for-the-badge&logo=framer&logoColor=white)](https://rahaman1721.framer.website)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-obaidhur--rahaman--1721z-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/obaidhur-rahaman-1721z)
[![Email](https://img.shields.io/badge/Email-rahaman171920@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rahaman171920@gmail.com)

<br/>

[![GitHub Profile](https://img.shields.io/badge/Explore_All_Repositories-github.com%2Frahaman1721-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rahaman1721)

</div>

### 🔍 ATS Search Tags & Hiring Hashtags
#UIUXDesigner #HealthTech #SaaS #ProductDesigner #Figma #ChennaiJobs #MaduraiJobs #SingaporeJobs #DubaiJobs #SaudiArabiaJobs #ImmediateJoiner

<div align="center">
  <sub>Designed, Engineered & Security-Verified by Obaidhur Rahaman © 2026</sub>
</div>

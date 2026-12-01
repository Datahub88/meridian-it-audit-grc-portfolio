# Meridian Financial Services — IT Audit & GRC Portfolio

> **Educational simulation:** Meridian Financial Services is a fictional organization created for an independent cybersecurity, IT audit, and governance, risk, and compliance (GRC) portfolio project. All organizational records, roles, approvals, systems, evidence, findings, and test results are simulated unless explicitly identified as actual home-lab components. This repository does not represent work performed for a real client or employer.

## Project Objective

Build and document a practical, risk-based IT audit lifecycle demonstrating the application of CISA concepts and commonly used IT audit practices.

The project progresses from governance and organizational understanding through enterprise risk assessment, audit planning, control testing, reporting, and remediation validation.

## Scenario Organization

Meridian Financial Services (MFS) is a fictional, privately held financial services organization headquartered in Florida. It provides digital financial services to individual and small-business customers.

The scenario provides a consistent business environment for developing audit documentation, identifying technology risks, evaluating controls, and communicating audit results.

## Repository Roadmap

| Folder | Contents | Status |
|---|---|---|
| `01-Governance` | Internal Audit Charter, audit authority, independence, roles and responsibilities | Completed |
| `02-Company-Environment` | Organizational background, business processes, departments, data categories and preliminary IT environment | Completed |
| `03-Annual-Risk-Assessment` | Enterprise Risk Universe, risk register, annual risk assessment, risk scoring and prioritization | In Progress |
| `04-Risk-Based-Audit-Plan` | Annual audit plan, audit universe coverage, audit priorities and proposed engagements | Planned |
| `05-Company-Risk-Assessment` | Engagement-specific risk assessment, inherent risk, control environment and residual risk | Planned |
| `06-Audit-Work-Program` | Audit objectives, scope, criteria, audit procedures and sampling approach | Planned |
| `07-Audit-Testing-Evidence` | Control test plans, testing procedures, evidence logs, sample results and test conclusions | Planned |
| `08-Audit-Findings-Reporting` | Audit findings, root-cause analysis, risk ratings, recommendations and audit reports | Planned |
| `09-Follow-Up-Remediation` | Corrective action plans, management ownership, due dates, remediation tracking and validation | Planned |
| `10-References` | Framework references, audit standards, definitions and supporting materials | Planned |

## Current Risk Assessment Work

The MFS Risk Universe has been established as the master inventory of potential organizational and technology risks.

Current inventory:

- 25 identified risk entries (RU-001 through RU-025).
- 24 entries classified as Active Candidate.
- 1 emerging technology / AI risk classified as Monitor.
- Risk categories include cybersecurity, identity and access management, data protection, IT operations, business continuity, third-party risk, vulnerability management, and other technology and operational areas.

The Risk Universe is a baseline inventory, not a completed risk assessment. Risk applicability, likelihood, impact, inherent risk ratings, and prioritization require further evaluation.

## Home-Lab Environment

The current hands-on lab components are:

- **Ubuntu:** Wazuh server for security monitoring and log analysis.
- **Windows 10:** Endpoint with the Wazuh agent installed.
- **Kali Linux:** Virtual machine used for controlled security-testing exercises.
- **VirtualBox:** Virtual machine environment currently configured using NAT networking.

Active Directory and a Windows Server domain controller are not currently implemented. Any future expansion will be documented as planned until built and tested.

Testing is limited to systems owned and controlled within this educational simulation.

## Audit Approach and Working Principles

1. Establish the audit mandate, independence, objectives, scope, and criteria before testing.
2. Understand the business process and assess relevant risks before selecting controls.
3. Evaluate control design separately from operating effectiveness.
4. Obtain sufficient, relevant, and reliable audit evidence.
5. Use inquiry, inspection, observation, and reperformance appropriately; corroborate inquiry where necessary.
6. Investigate exceptions, assess their cause and impact, and expand testing when justified.
7. Document findings using condition, criteria, cause, effect/risk, and recommendation.
8. Track corrective actions and validate remediation using evidence.
9. Clearly distinguish simulated artifacts and results from actual home-lab activity.

## Project Status

### Phase 1 — Governance and Organizational Understanding
**Status: Completed**

- [x] Develop the Internal Audit Charter.
- [x] Establish the fictional organizational background.
- [x] Document business processes, departments, and preliminary technology environment.

### Phase 2 — Enterprise Risk Assessment
**Status: In Progress**

- [x] Establish the MFS Risk Universe.
- [ ] Validate risk applicability against the organizational scenario.
- [ ] Establish likelihood and impact scoring methodology.
- [ ] Complete inherent risk assessment and prioritization.
- [ ] Document the annual risk assessment results.

### Phase 3 — Annual Audit Planning
**Status: Planned**

- [ ] Develop a risk-based annual IT audit plan.
- [ ] Prioritize proposed audit engagements.
- [ ] Document audit objectives, coverage, and resource considerations.

### Phase 4 — Engagement Planning and Execution
**Status: Planned**

- [ ] Select a priority audit engagement.
- [ ] Develop an engagement-specific risk assessment.
- [ ] Prepare the audit work program.
- [ ] Perform simulated control testing and document evidence.

### Phase 5 — Reporting and Remediation
**Status: Planned**

- [ ] Evaluate audit exceptions.
- [ ] Prepare evidence-supported audit findings.
- [ ] Develop simulated management action plans.
- [ ] Track and validate remediation.

## Frameworks and Reference Sources

The project will use relevant concepts and guidance from:

- ISACA — CISA and IT Audit practices.
- COBIT — IT governance and management.
- NIST Cybersecurity Framework.
- NIST SP 800-53 — Security and privacy controls.
- CIS Critical Security Controls.
- IIA Global Internal Audit Standards.
- ISO/IEC 27001 — Information security management.

Framework applicability and specific control criteria will be identified at the relevant engagement-planning stage.

## Disclaimer

This repository is an educational portfolio and home-lab simulation. Meridian Financial Services, its personnel, governance bodies, approvals, business records, audit results, and findings are fictional.

The project does not represent an actual audit, an actual financial institution, or professional IT audit work performed for an employer or client. Simulated control weaknesses and test results must not be represented as verified organizational conditions.

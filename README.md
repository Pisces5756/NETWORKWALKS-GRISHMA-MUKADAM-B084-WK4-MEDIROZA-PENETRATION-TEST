
# 🛡️ Mediroza Hospital – Penetration Testing Project

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![Internship](https://img.shields.io/badge/Internship-Networkwalks-orange)
![Week](https://img.shields.io/badge/Week-04-green)
![Kali Linux](https://img.shields.io/badge/OS-Kali_Linux-black)
![Security](https://img.shields.io/badge/Security-Web_Application-red)
![Status](https://img.shields.io/badge/Documentation-Completed-green)

## 👨‍💻 Project Information

| Parameter | Details |
|---|---|
| Pentester | Grishma Mukadam |
| Organization | Networkwalks |
| Batch | B084 |
| Internship | Cybersecurity Internship |
| Task | Week 04 |
| Project | Mediroza Hospital Penetration Testing |
| Date | 27 November 2026 |
| Domain | Web Application Security |
| Environment | Kali Linux |

---

## 📖 Project Overview

This project was documented as part of the Week 04
Cybersecurity Internship at Networkwalks.

The primary objective of this project was to understand
web application security weaknesses associated with
the Mediroza General Hospital application.

The assessment focused on authentication security,
sensitive document access, weak PDF password protection,
potential database backup exposure and professional
penetration testing documentation.

The project also provides recommendations to improve
application security and protect confidential information.

---

## 🎯 Project Objectives

- Understand web application penetration testing.
- Assess authentication mechanisms.
- Identify potential SQL injection vulnerabilities.
- Understand broken access control.
- Evaluate encrypted PDF document security.
- Identify sensitive information exposure risks.
- Understand database backup security.
- Perform vulnerability risk assessment.
- Prepare a professional penetration testing report.
- Recommend appropriate remediation measures.

---

## 🛠️ Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux | Security assessment environment |
| Nmap | Network and service assessment |
| Web Browser | Web application interface review |
| PDF Security Audit Tool | Password strength assessment |
| PDF Reader | Document verification |
| GitHub | Project documentation |

---

## 📋 Project Milestones

| Milestone | Description |
|---|---|
| M1 | Initial Access |
| M2 | Data Extraction |
| M3 | Data Exposure |
| M4 | Penetration Testing Report |

---

# 🔍 Milestone 1 – Initial Access

## 1.1 Network and Service Assessment

The network assessment was documented to understand
the application environment and associated services.

The assessment highlighted the importance of minimizing
unnecessary network service exposure.

## 1.2 Web Application Review

The Mediroza Hospital homepage and patient portal
were reviewed to understand the application structure
and authentication mechanisms.

### Screenshot – Hospital Homepage

![Hospital Homepage](screenshot/01-homepage.png)

### Screenshot – Patient Login Portal

![Patient Portal](screenshot/02-patient-portal.png)

## 1.3 SQL Injection Security Finding

A potential SQL injection weakness was reported
in the patient portal authentication workflow.
![Patient Portal](screenshot/07-patient-portal_sql.png)
The reported finding indicates that improper handling
of user-controlled input may compromise authentication.

### Potential Impact

- Authentication bypass.
- Unauthorized application access.
- Sensitive information exposure.
- Potential database security risks.

### Recommended Mitigation

- Implement parameterized SQL queries.
- Use prepared statements.
- Implement server-side input validation.
- Apply secure authentication controls.
- Follow the principle of least privilege.

The finding remains subject to validation by the
authorized system owner.

---

# 📂 Milestone 2 – Data Extraction

## 2.1 Patient Reports Assessment

The patient reports interface displayed three
encrypted pathology PDF documents.

The assessment highlighted the importance of
implementing proper authentication and authorization
for confidential document downloads.

### Document Summary

| Document | Type | Protection |
|---|---|---|
| Report 1 | Pathology Report | Password Protected |
| Report 2 | Pathology Report | Password Protected |
| Report 3 | Pathology Report | Password Protected |

### Screenshot – Reports Dashboard

![Reports Dashboard](screenshot/03-dashboard-redacted.png)

## 2.2 Security Observations

- Three encrypted PDF documents were identified.
- Confidential medical information requires strong protection.
- Document-level authorization should be enforced.
- Password protection alone is not sufficient.

---

# 🔐 Milestone 3 – Data Exposure

## 3.1 PDF Password Security Assessment

The security of three password-protected PDF
documents was evaluated.

The documented audit results indicated that
predictable passwords reduced the effectiveness
of document encryption.

### PDF Security Assessment Results

| Document | Encryption | Password Security |
|---|---|---|
| Report 1 | Enabled | Weak |
| Report 2 | Enabled | Weak |
| Report 3 | Enabled | Weak |

### Report 1 – Security Assessment

![Report 1 Assessment](screenshot/04-report1-redacted.png)

### Report 2 – Security Assessment

![Report 2 Assessment](screenshot/05-report2-redacted.png)

### Report 3 – Security Assessment

![Report 3 Assessment](screenshot/06-report3-redacted.png)

Recovered passwords, document hashes and confidential
medical information are excluded from public documentation.

## 3.2 Potential Directory Listing Exposure

The assessment report contains evidence suggesting
that a directory listing exposed a database backup.

This observation highlights the security risks of
storing sensitive backup files in publicly accessible
locations.

### Potential Risks

- Exposure of confidential files.
- Unauthorized access to backup information.
- Disclosure of internal application information.
- Increased risk of data breaches.

## 3.3 Potential HR Database Backup Exposure

The evidence appendix contains an HR database backup
schema and staff-related information.

The observation suggests a potential weakness in
backup storage and access control practices.

### Potential Impact

- Employee information exposure.
- Loss of organizational confidentiality.
- Privacy violations.
- Legal and regulatory consequences.
- Reputational damage.

### Recommended Mitigation

- Disable unnecessary directory listing.
- Store backups outside the public web root.
- Restrict backup access to authorized administrators.
- Encrypt sensitive database backups.
- Monitor unauthorized file access.
- Implement secure backup retention policies.

The original backup, its location and staff records
are excluded from public documentation.

---

# 📊 Vulnerability Assessment Summary

| ID | Vulnerability | Severity |
|---|---|---|
| F-01 | Potential SQL Injection / Authentication Bypass | High |
| F-02 | Sensitive PDF Document Exposure | High |
| F-03 | Weak PDF Password Protection | Medium |

### Additional Security Observations

| Observation | Status |
|---|---|
| Directory Listing Exposure | Requires validation |
| HR Database Backup Exposure | Requires validation |

All severity ratings are provisional.
The additional observations were not assigned
separate severity ratings in the source report.

---

## 📈 Risk Assessment

| Severity | Number of Rated Findings |
|---|---|
| 🔴 Critical | 0 |
| 🟠 High | 2 |
| 🟡 Medium | 1 |
| 🟢 Low | 0 |
| Total | 3 |

---

## 🚨 Business Impact

The reported security weaknesses may result in:

- Unauthorized application access.
- Exposure of confidential patient information.
- Exposure of employee information.
- Loss of data confidentiality.
- Privacy and compliance violations.
- Financial and reputational damage.
- Reduced trust in healthcare information systems.

---

# 🛡️ Remediation and Recommendations

## Application Security

- Implement parameterized SQL queries.
- Validate user input on the server side.
- Implement secure authentication.
- Enforce role-based access control.
- Conduct regular vulnerability assessments.

## Document Security

- Use strong and unique document passwords.
- Implement secure document access controls.
- Encrypt sensitive information.
- Verify authorization before every download.
- Use secure document distribution mechanisms.

## Server Security

- Disable unnecessary directory listing.
- Remove sensitive files from public directories.
- Restrict access to database backups.
- Apply regular security patches.
- Monitor application and server logs.

## Data Protection

- Follow the principle of least privilege.
- Implement encryption at rest and in transit.
- Maintain secure backup policies.
- Implement incident response procedures.
- Conduct periodic security audits.

---

# 📄 Milestone 4 – Penetration Testing Report

The final penetration testing report contains
13 pages of security assessment documentation.

### Report Contents

- Executive Summary
- Scope and Authorization
- Vulnerability Summary
- Methodology and Evidence
- Authentication Security Assessment
- Patient Report Access Assessment
- PDF Password Security Assessment
- Directory Listing Exposure
- HR Database Backup Exposure
- Technical Findings
- Risk Analysis
- Remediation
- Learning Outcomes
- Conclusion

### 📥 Project Report

[View Penetration Testing Report](report/Mediroza_Week4_Grishma_Mukadam.pdf)

---

## 📁 Repository Structure

    Mediroza-Pentest-Project/
    |
    |-- README.md
    |
    |-- reports/
    |   |-- Mediroza_Week4_Redacted.pdf
    |
    |-- screenshots/
        |-- 01-homepage.png
        |-- 02-patient-portal.png
        |-- 03-dashboard-redacted.png
        |-- 04-report1-redacted.png
        |-- 05-report2-redacted.png
        |-- 06-report3-redacted.png

---

## 📚 Learning Outcomes

Through this project, I developed knowledge of:

- Web application penetration testing concepts.
- Network and service assessment.
- SQL injection vulnerabilities.
- Authentication and authorization security.
- Sensitive data exposure.
- PDF password security.
- Directory listing vulnerabilities.
- Database backup security.
- Vulnerability classification.
- Risk assessment and remediation.
- Professional cybersecurity report writing.
- Responsible handling of confidential information.

---

## ✅ Project Status

- [x] Milestone 1 – Initial Access Assessment
- [x] Milestone 2 – Data Extraction Assessment
- [x] Milestone 3 – Data Exposure Assessment
- [x] Milestone 4 – Report Documentation
- [ ] Independent validation of findings
- [ ] Public evidence sanitization

---

## 📝 Conclusion

The Mediroza Hospital Penetration Testing Project
provided practical learning opportunities in
web application security assessment.

The documented findings highlighted the importance
of secure authentication, proper authorization,
strong password protection and secure backup storage.

Implementing the recommended security controls
can help reduce the risk of unauthorized access
and protect confidential information.

This project also improved my understanding of
vulnerability assessment, risk analysis,
remediation and professional cybersecurity reporting.

---

## ⚠️ Ethical and Legal Disclaimer

This repository is intended for educational and
cybersecurity awareness purposes.

Authorization was reported in the source documentation
but has not been independently verified.

The evidence does not independently establish the
authenticity of the records, full database access
or an actual data breach.

Security testing must only be conducted with explicit
permission from the authorized system owner.

Confidential records, passwords, hashes, database
backups and sensitive technical details must not
be publicly disclosed.

---

## 👨‍💻 Author

### Grishma Mukadam

- Computer Science Student
- Cybersecurity Enthusiast
- Networkwalks Cybersecurity Intern
- Batch: B084

### Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Grishma_Mukadam-blue?logo=linkedin)](https://www.linkedin.com/in/grishma-mukadam-357592382/)

---

## 🙏 Acknowledgement

Thanks to Networkwalks for providing cybersecurity
training and practical learning opportunities.

---

⭐ If you find this project informative, consider
starring the repository.

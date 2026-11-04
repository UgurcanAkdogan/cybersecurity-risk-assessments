# Data Leak Analysis & Risk Mitigation (NIST CSF)

> Part of my Google Cybersecurity Professional Certificate portfolio. The company and the incident are a simulated course scenario.

## Project Overview

This project analyzes a data leak at an educational technology company. I applied the **Principle of Least Privilege (PoLP)** and the **NIST Cybersecurity Framework (CSF)** to find the root causes and improve the company's information privacy.

## Scenario

A sales representative accidentally shared a link to an entire folder of confidential business plans instead of only the promotional materials. Three things made this possible:

- **Excessive permissions:** a manager did not revoke access after a meeting.
- **Human error:** the representative shared a folder link instead of a link to one file.
- **Lack of oversight:** the principle of least privilege was not consistently enforced.

## Methodology & Frameworks

- **NIST CSF (Protect function):** data security and protection against leaks
- **NIST SP 800-53 (AC-6):** security controls for the principle of least privilege
- **Risk assessment:** impact of unauthorized disclosure on information privacy

## Analysis Steps (Data Leak Worksheet)

1. **Issue identification:** analyze the root causes of the leak.
2. **Framework review:** study the NIST SP 800-53 AC-6 guidance.
3. **Recommendations:** suggest control improvements such as automated access expiration and employee awareness training.
4. **Justification:** explain how these controls lower the likelihood of future incidents.

## Key Takeaways

- **Least privilege is critical:** give users the minimum access they need.
- **Frameworks add structure:** industry standards make security work repeatable.
- **People matter:** technical controls work best together with procedures and training.

## Skills Demonstrated

- Cybersecurity risk assessment
- Information privacy management
- Applying NIST frameworks
- Incident analysis and reporting

## Repository Contents

| File | Description |
| --- | --- |
| [`NIST-CSF-Data-Leak-Analysis.pdf`](NIST-CSF-Data-Leak-Analysis.pdf) | Completed data leak worksheet |

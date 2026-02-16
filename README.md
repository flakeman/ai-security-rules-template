# AI Security & InfoSec Rules Template 🔐

**Comprehensive security guidelines for developers and AI agents** — 10 structured rules for secure development, secrets management, compliance, threat modeling, and incident response.

[![GitHub](https://img.shields.io/badge/GitHub-ai--security--rules--template-blue?logo=github)](https://github.com/flakeman/ai-security-rules-template)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

---

## 🚀 Quick Start

### For All Projects
1. **Read [SECURITY-RULES.md](./SECURITY-RULES.md)** — All 10 rules with implementation steps
2. **Reference in documentation:** "Follow security rules from https://github.com/flakeman/ai-security-rules-template"
3. **Implement checklist:** Use Quick Implementation Checklist from SECURITY-RULES.md

### For Your AI Agent (Claude, GPT, Copilot)
```
Follow AI Security & InfoSec Rules from:
https://github.com/flakeman/ai-security-rules-template/blob/main/SECURITY-RULES.md

10 Critical Rules:
1. Secrets Management (no hardcoded creds)
2. Input Validation (prevent injection)
3. AuthN/AuthZ (OAuth2, MFA, RBAC)
4. Encryption (TLS 1.3, AES-256)
5. Logging & Audit Trails (structured, centralized)
6. Compliance (GDPR/SOC2/PCI-DSS)
7. Threat Modeling (STRIDE analysis)
8. Security Testing (SAST/DAST/pen testing)
9. Incident Response (IRP, SIEM, notification)
10. Supply Chain Security (SBOM, dependencies)
```

---

## 🎯 The 10 Rules at a Glance

| # | Rule | Priority | Key Action |
|---|------|----------|-----------|
| 1 | 🔐 Secrets Management | CRITICAL | Zero hardcoded secrets, vault-based |
| 2 | 🛡️ Input Validation | CRITICAL | Whitelist, parameterized queries, sanitize |
| 3 | 🔑 AuthN/AuthZ | CRITICAL | OAuth2, MFA, RBAC, least privilege |
| 4 | 🔒 Encryption | CRITICAL | TLS 1.3+, AES-256, HSTS headers |
| 5 | 🔍 Logging & Audit | HIGH | JSON logs, centralized, 90+ day retention |
| 6 | 📋 Compliance | HIGH | GDPR/SOC2/PCI-DSS, legal review |
| 7 | 🎯 Threat Modeling | HIGH | STRIDE analysis, DFD, mitigation plan |
| 8 | 🧪 Security Testing | HIGH | SAST/DAST, pen testing, CVE scanning |
| 9 | 🚨 Incident Response | HIGH | IRP documented, SIEM configured, drills |
| 10 | 🔐 Supply Chain | MEDIUM | SBOM, package verification, CVE monitor |

**Full details** → [SECURITY-RULES.md](./SECURITY-RULES.md)

---

## 📋 Why These 10 Rules?

Based on **NIST, OWASP, CWE Top 25, and SANS Top 25** standards:

- **Rules 1-4:** Foundation — prevent credential leaks, injection attacks, unauthorized access, data exposure
- **Rule 5:** Visibility — detect intrusions and anomalies
- **Rule 6:** Legal — avoid regulatory penalties (GDPR fines €20M+)
- **Rule 7:** Proactive — identify threats before exploitation
- **Rule 8:** Verification — find vulnerabilities at all stages
- **Rule 9:** Response — minimize breach damage
- **Rule 10:** Resilience — prevent supply chain attacks

**Result:** Secure-by-design, audit-ready, breach-resilient systems.

---

## 🔐 Implementation Priority

### Phase 1: Critical (Week 1)
- [ ] Secrets Management (Rule 1)
- [ ] Input Validation (Rule 2)
- [ ] AuthN/AuthZ (Rule 3)
- [ ] Encryption (Rule 4)

### Phase 2: High Priority (Week 2-3)
- [ ] Logging & Audit (Rule 5)
- [ ] Compliance Setup (Rule 6)
- [ ] Threat Modeling (Rule 7)
- [ ] Security Testing (Rule 8)

### Phase 3: Ongoing (Month 2+)
- [ ] Incident Response (Rule 9)
- [ ] Supply Chain (Rule 10)

---

## 🛠️ Tools & Technologies

| Rule | Tools |
|------|-------|
| Secrets | HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, GitGuardian |
| Input | OWASP, Parameterized Queries, Input Validators |
| AuthN | OAuth2, OpenID Connect, MFA (Google Authenticator, Authy) |
| Encryption | TLS 1.3, AES-256, AWS KMS, Azure Key Vault |
| Logging | ELK Stack, Splunk, CloudWatch, Datadog |
| Compliance | GDPR checklist tools, SOC2 audit platforms |
| Threat Modeling | Miro, Lucidchart, Microsoft Threat Modeling Tool |
| Testing | SonarQube, Snyk, OWASP ZAP, Burp Suite, Dependabot |
| Response | Slack, PagerDuty, Incident.io, SIEM (Splunk, CloudWatch) |
| Supply Chain | Snyk, Dependabot, SBOM (CycloneDX, SPDX), Artifactory |

---

## 📚 Documentation Structure

```
ai-security-rules-template/
├── SECURITY-RULES.md        # ⭐ All 10 rules + implementation steps
├── README.md                # This file
├── LICENSE (MIT)
└── (docs, examples coming soon)
```

---

## 🤖 For AI Agents & Teams

### System Prompt for AI
```
You MUST follow AI Security & InfoSec Rules from:
https://github.com/flakeman/ai-security-rules-template/blob/main/SECURITY-RULES.md

Core principles:
1. Zero hardcoded secrets - use vault
2. Validate ALL inputs (whitelist, parameterize, sanitize)
3. Enforce OAuth2 + MFA + RBAC
4. TLS 1.3+ encryption everywhere
5. Structured, centralized, auditable logging
6. GDPR/SOC2/PCI compliance-by-design
7. STRIDE threat modeling before code
8. SAST + DAST + pen testing required
9. Incident Response Plan documented
10. Supply chain audited and secured
```

### Team Integration
- **Weekly:** Review Rule 1-5 checklist
- **Sprint:** Implement 1-2 rules per sprint
- **Monthly:** Security audit against all 10 rules
- **Quarterly:** Penetration test, incident drill

---

## 🔗 Related Resources

**Official Standards:**
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — Web application risks
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — Government standard
- [CWE Top 25](https://cwe.mitre.org/top25/) — Software weaknesses
- [SANS Top 25](https://www.sans.org/top25-software-errors/) — Most dangerous errors
- [OWASP SAMM](https://owasp.org/www-project-samm/) — Maturity model

**Frameworks:**
- [GDPR Compliance](https://gdpr-info.eu/) — EU data protection
- [SOC2](https://www.aicpa.org/soc2) — Service organization control
- [PCI-DSS](https://www.pcisecuritystandards.org/) — Payment card security

---

## 📊 Success Metrics

After implementing these 10 rules:
- ✅ Zero critical vulnerabilities in production
- ✅ <48 hour incident response time
- ✅ 100% secrets in vault (0 hardcoded)
- ✅ GDPR/SOC2 audit compliance
- ✅ 80%+ reduction in security incidents
- ✅ Security reviews integrated into CI/CD

---

## 🤝 Contributing

Suggest improvements:
1. Open an Issue with security concern
2. Submit PR with new rule or enhancement
3. Reference NIST/OWASP/CWE standards

---

## 📄 License

MIT License — Use freely in your projects. See [LICENSE](./LICENSE)

---

## 🚀 Get Started

1. **Read:** [SECURITY-RULES.md](./SECURITY-RULES.md) (20 min)
2. **Implement:** Use Quick Checklist (target: Phase 1 in 1 week)
3. **Share:** Reference in team docs & AI prompts
4. **Audit:** Monthly compliance check against all 10 rules

**Link to share:** `Follow security rules from: https://github.com/flakeman/ai-security-rules-template`

---

Made with 🔐 for secure development | Updated Feb 2026

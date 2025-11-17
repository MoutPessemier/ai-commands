---
description: Comprehensive security review with remediation plan
---

Perform a thorough security review of the codebase. Analyze code for vulnerabilities and provide actionable remediation steps.

## Review Focus Areas

- OWASP Top 10 vulnerabilities
- Authentication and authorization issues
- Input validation and sanitization
- Injection attacks (SQL, XSS, command injection)
- Sensitive data exposure
- Security misconfigurations
- Cryptographic weaknesses
- Dependency vulnerabilities
- API security
- Session management
- CORS and CSP policies

## Output Structure

### Executive Summary

**Overall Security Posture:** [High Risk / Medium Risk / Low Risk / Secure]

**Critical Issues Found:** [Number]
**High Priority Issues:** [Number]
**Medium Priority Issues:** [Number]
**Low Priority Issues:** [Number]

### Critical Vulnerabilities

#### 1. [Vulnerability Name]

- **Severity:** Critical
- **Category:** [OWASP Category, e.g., A03:2021 – Injection]
- **Location:** `path/to/file.ts:123`
- **Description:** [Clear explanation of the vulnerability]
- **Exploit Scenario:** [How an attacker could exploit this]
- **Impact:** [What could happen if exploited]
- **Remediation:**

  ```typescript
  // Before (vulnerable):
  [Show vulnerable code]

  // After (secure):
  [Show fixed code]
  ```

- **References:** [Links to relevant security documentation]

[Continue for all critical issues]

### High Priority Vulnerabilities

[Same structure as Critical]

### Medium Priority Vulnerabilities

[Same structure as Critical]

### Low Priority Vulnerabilities / Security Improvements

[Same structure as Critical]

### Dependency Vulnerabilities

- **Package:** `package-name@version`
  - **Vulnerability:** [CVE or description]
  - **Severity:** [Critical/High/Medium/Low]
  - **Remediation:** Update to version X.Y.Z or apply workaround

### Security Best Practices Recommendations

1. **[Practice Name]**
   - **Current State:** [How it's currently implemented]
   - **Recommendation:** [What should be done]
   - **Benefit:** [Why this matters]

### Compliance Considerations

- **GDPR:** [Any privacy concerns]
- **SOC 2:** [Relevant security controls]
- **HIPAA:** [If applicable, health data protection]

### Remediation Roadmap

#### Immediate Actions (Within 24 hours)

1. [Critical fix 1]
2. [Critical fix 2]

#### Short Term (Within 1 week)

1. [High priority fix 1]
2. [High priority fix 2]

#### Medium Term (Within 1 month)

1. [Medium priority improvements]

#### Long Term (Ongoing)

1. [Security practices and monitoring]

### Testing Recommendations

- **Security Tests to Add:**
  - [Test description]
- **Penetration Testing Focus Areas:**
  - [Area to test]
- **Security Scanning Tools:**
  - [Recommended tools]

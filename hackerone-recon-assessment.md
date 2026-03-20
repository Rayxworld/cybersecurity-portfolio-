# Project: Subdomain Reconnaissance & Defense Analysis

## Target: hackerone.com
## Date: 2026-03-20
## Analyst: Raymond Fafi
## Tools Used: subfinder v2, httpx v1.9.0
## Platform: Termux (Android)

---

## Executive Summary

Conducted automated subdomain enumeration and live host detection against hackerone.com using open-source reconnaissance tools. Discovered 16 subdomains with 10 responding to HTTP/HTTPS requests. Analysis identifies critical attack surface exposure and provides specific detection and hardening recommendations.

**Key Findings:**
- 16 subdomains enumerated in 12 seconds
- 62.5% (10/16) subdomains are live and accessible
- API endpoint and support portal identified as high-value targets

---

## Red Team: Reconnaissance Results

### Methodology

| Step | Command | Purpose |
|------|---------|---------|
| Subdomain Discovery | `subfinder -d hackerone.com -o hackerone_subdomains.txt` | Enumerate DNS entries |
| Live Host Detection | `httpx -l hackerone_subdomains.txt -o live_hosts.txt` | Verify HTTP/HTTPS response |

### Complete Subdomain Inventory (16 Total)

| # | Subdomain | Status | Classification |
|---|-----------|--------|----------------|
| 1 | api.hackerone.com | Live | **Critical** - API Endpoint |
| 2 | www.hackerone.com | Live | **Critical** - Main Application |
| 3 | support.hackerone.com | Live | **High** - Support Portal |
| 4 | docs.hackerone.com | Live | Medium - Documentation |
| 5 | gslink.hackerone.com | Live | Medium - URL Shortener |
| 6 | mta-sts.hackerone.com | Live | Low - Email Security |
| 7 | mta-sts.forwarding.hackerone.com | Live | Low - Email Infrastructure |
| 8 | mta-sts.managed.hackerone.com | Live | Low - Email Management |
| 9 | a.ns.hackerone.com | Live | Low - DNS Server |
| 10 | b.ns.hackerone.com | Live | Low - DNS Server |
| 11 | events.hackerone.com | Not Live | Medium - Events Platform |
| 12 | go.hackerone.com | Not Live | Medium - URL Shortener |
| 13 | info.hackerone.com | Not Live | Low - Information Portal |
| 14 | design.hackerone.com | Not Live | Low - Design Resources |
| 15 | links.hackerone.com | Not Live | Medium - Link Management |
| 16 | websockets.hackerone.com | Not Live | **High** - WebSocket Service |

### Attack Path Analysis

**Primary Targets (Reconnaissance Priority):**

1. **api.hackerone.com**
   - Direct data access point
   - Likely exposes programmatic interfaces
   - Attack vectors: authentication bypass, injection attacks, rate limit abuse

2. **www.hackerone.com**
   - Main application surface
   - User authentication and data processing
   - Attack vectors: XSS, CSRF, session management flaws

3. **support.hackerone.com**
   - Customer support interface
   - Potential for credential harvesting via social engineering
   - Attack vectors: phishing, account takeover, information disclosure

---

## Blue Team: Defensive Analysis

### Detection Opportunities

| Attack Indicator | Log Source | Detection Method |
|------------------|------------|------------------|
| Rapid subdomain enumeration | DNS query logs | Threshold alert: >50 queries/minute for non-existent subdomains |
| subfinder tool fingerprint | Web server logs | User-agent string analysis (contains "subfinder") |
| Certificate transparency monitoring | CT logs | Automated monitoring for new certificates issued to *.hackerone.com |
| Sequential HTTP probing | WAF/Load balancer logs | Pattern detection: sequential requests to multiple subdomains |

### Prevention Measures

| Control | Implementation | Effectiveness |
|---------|----------------|---------------|
| DNS Zone Transfer Restriction | Disable AXFR queries on nameservers | Prevents bulk subdomain extraction |
| Certificate Transparency Monitoring | Subscribe to CT log feeds for domain | Early warning of unauthorized certificates |
| Internal DNS Segregation | Separate internal/external DNS views | Hides internal subdomains from external reconnaissance |
| Subdomain Minimization | Regular audit and removal of unused DNS entries | Reduces attack surface |
| Rate Limiting | Implement on DNS resolvers and web endpoints | Slows automated enumeration |

### Specific Hardening Recommendations

| Subdomain | Risk Level | Recommended Action |
|-----------|------------|-------------------|
| api.hackerone.com | Critical | Implement strict API authentication, rate limiting, request validation, and comprehensive logging |
| www.hackerone.com | Critical | Deploy WAF, enable CSP headers, implement bot detection, regular security assessments |
| support.hackerone.com | High | Enforce MFA for all support staff, IP allowlisting for admin functions, monitor for credential stuffing |
| websockets.hackerone.com | High | (Currently not live) If enabled: implement authentication, message validation, connection limits |
| docs.hackerone.com | Medium | Review for sensitive information disclosure, implement access controls for internal documentation |

---

## Tools & Commands Reference

### subfinder

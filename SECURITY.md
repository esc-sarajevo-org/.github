<![CDATA[# Security Policy

## Supported Versions

We actively maintain security for the following:

| Category | Supported |
|----------|-----------|
| Active project repositories | ✅ |
| Archived/legacy projects | ⚠️ Limited |
| Workshop materials & examples | ⚠️ Best-effort |

## Reporting a Vulnerability

We take security seriously. If you discover a security vulnerability in any ESC project, please report it responsibly.

### How to Report

**For sensitive vulnerabilities:**

1. **Do not** open a public GitHub issue
2. Contact club leadership directly through private channels
3. Provide as much detail as possible:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

**For less sensitive issues:**

- Open a GitHub issue with the `security` label
- Avoid including exploit details that could be misused

### What to Expect

- **Acknowledgment** within 7 days of your report
- **Assessment** of severity and impact
- **Updates** on progress toward a fix
- **Credit** in the fix announcement (unless you prefer anonymity)

### Response Timeline

| Severity | Target Response |
|----------|-----------------|
| Critical | 24-48 hours |
| High | 1 week |
| Medium | 2 weeks |
| Low | Next release cycle |

*Note: As a student organization with volunteer maintainers, response times may vary, especially during exam periods.*

## Security Considerations for Embedded Projects

### General Guidelines

When contributing to or using ESC embedded projects:

- **Never hardcode credentials** - Use environment variables or secure storage
- **Validate inputs** - Especially for network-connected devices
- **Use secure communication** - Prefer encrypted protocols (TLS, HTTPS)
- **Keep dependencies updated** - Regularly check for security patches
- **Document security assumptions** - Make limitations clear to users

### Hardware Security

For projects involving physical hardware:

- Consider physical access threats
- Protect debug interfaces in production
- Be cautious with firmware update mechanisms
- Document any security-sensitive components

### IoT & Network Security

For connected devices:

- Implement proper authentication
- Use encrypted communications
- Consider network isolation
- Plan for secure firmware updates
- Don't expose unnecessary services

## Responsible Disclosure

We ask that security researchers:

1. Give us reasonable time to address issues before public disclosure
2. Make a good faith effort to avoid privacy violations and data destruction
3. Do not access or modify data belonging to others

In return, we commit to:

1. Respond promptly to your report
2. Keep you informed of our progress
3. Not pursue legal action against good-faith researchers
4. Credit you for the discovery (with your permission)

## Security Resources

For learning more about embedded security:

- OWASP Embedded Application Security Project
- NIST Cybersecurity Framework
- ICS-CERT Advisories

---

*This security policy was last updated in January 2026.*
]]>
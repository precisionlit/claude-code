# Security Policy

Thank you for helping us keep Claude Code secure!

## Reporting Security Issues

The security of our systems and user data is Anthropic's top priority. We appreciate the work of security researchers acting in good faith in identifying and reporting potential vulnerabilities.

Our security program is managed on HackerOne and we ask that any validated vulnerability in this functionality be reported through their [submission form](https://hackerone.com/anthropic-vdp/reports/new?type=team&report_type=vulnerability).

## Vulnerability Disclosure Program

Our Vulnerability Program Guidelines are defined on our [HackerOne program page](https://hackerone.com/anthropic-vdp).

## Security Practices for Contributors

When contributing to Claude Code, please follow these guidelines:

### Secrets and Credentials
- **Never** commit secrets, API keys, tokens, or passwords to the repository
- Use environment variables or a secrets manager for all credentials
- The `.gitignore` is configured to block common secret file patterns (`.env`, `*.pem`, `*.key`)
- If you accidentally commit a secret, consider it compromised — rotate it immediately

### Code Safety
- Avoid `eval()`, `new Function()`, and other dynamic code execution
- Use parameterized queries instead of string interpolation for SQL
- Use `subprocess` with argument lists (not `shell=True`) in Python
- Use `execFile` instead of `exec` for child processes in Node.js
- Sanitize all user input before rendering in HTML contexts
- Use `yaml.safe_load()` instead of `yaml.load()`
- Use cryptographically secure random sources for security-sensitive values

### Dependencies
- Review new dependencies before adding them
- Prefer well-maintained packages with active security response teams
- Keep dependencies up to date to incorporate security patches

### The Security Guidance Plugin
This repository includes a `security-guidance` plugin that automatically warns about common vulnerability patterns during code edits. It is enabled by default and covers:
- GitHub Actions workflow injection
- Command injection (exec, os.system, subprocess with shell)
- XSS patterns (innerHTML, dangerouslySetInnerHTML, document.write)
- Unsafe deserialization (pickle, marshal, yaml.load)
- SQL injection via string interpolation
- Hardcoded secrets
- Weak cryptographic hashes (MD5, SHA1)
- Insecure random number generation

## Security Configuration

For enterprise or security-sensitive deployments, see the example configurations in `examples/settings/`:
- `settings-strict.json` — Locked-down configuration with disabled bypass mode, managed hooks only, and sandbox restrictions
- `settings-bash-sandbox.json` — Sandbox-focused configuration for restricted shell access

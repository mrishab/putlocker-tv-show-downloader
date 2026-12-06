# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in this repository (such as dependency vulnerabilities, command injection risks, or unsafe handling of scraped URLs/filenames), please report it responsibly:

1. **Do not** open a public issue with exploit details.
2. Use GitHub's **Private Vulnerability Reporting** ("Security" tab -> "Advisories" -> "Report a vulnerability") on the repository if enabled, or contact the repository maintainer directly through GitHub.
3. Include:
   - A clear description of the vulnerability and affected file(s)
   - Steps to reproduce or a minimal proof of concept
   - Any suggested remediation, if known

## Operational Security Best Practices for Contributors & Users

- Keep dependencies (`axios`, `cheerio`, `puppeteer`, and `yt-dlp`) updated to patched versions.
- Do not commit `.env` files, credentials, or downloaded media to version control.
- Always validate and sanitize inputs such as URLs and output filenames before passing them to shell commands.

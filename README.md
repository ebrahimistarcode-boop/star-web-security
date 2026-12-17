![Star Web Security](banner.jpg)

# Star Web Security

A practical web security skill for AI coding agents and developers. It walks through the security layers that matter on a real PHP web application: security headers and CSP, a scanner and request-flood guard, rate limiting, real client IP behind proxies, session rotation, single-session tokens, CSRF protection, secure uploads, IDOR checks, `.htaccess` hardening, and `noindex`.

Each layer ships as a reference file with concrete code patterns, configuration snippets, and test steps. The examples come from a PHP 8.1 / Apache / MySQL application, and the class names and paths are meant to be adapted to your project.

## What is inside

```
.
├── SKILL.md                    # entry point: skill frontmatter, layer map, implementation order
├── README.md
├── banner.jpg
└── references/
    ├── 01-headers-and-csp.md
    ├── 02-request-guard-and-throttle.md
    ├── 03-real-ip-and-proxy.md
    ├── 04-session-and-auth.md
    ├── 05-htaccess-and-files.md
    ├── 06-client-shield.md
    ├── 07-uploads-csrf-idor.md
    ├── 08-config-and-env.md
    ├── 09-checklist.md
    └── 10-lessons.md
```

## Install

1. Copy this repository into your project's skills folder, for example `skills/star-web-security/`.
2. Keep `SKILL.md` at the folder root. Its frontmatter has `name: star-web-security` and a `description` that tells the agent when to use it.
3. In a new project, start with `SKILL.md`, then open only the reference files for the layers you need.
4. Before deploying, run through `references/09-checklist.md`.

## Example prompts

- "Harden this PHP app using the star-web-security skill."
- "Add security headers, a strict CSP, and rate limiting to my login and OTP endpoints."
- "Review my uploads, CSRF protection, and IDOR checks against star-web-security."

## Notes

- No real secrets, domains, IPs, or credentials are included. Examples use placeholders such as `example.com` and `<db-password>`.
- The content is general hardening guidance, not a guarantee of security. Review ownership checks, inputs, and dependencies for each project.
- Known limitations and open items are recorded in `references/10-lessons.md`.

## License

MIT. See [LICENSE](LICENSE).

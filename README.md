![Star Web Security](banner.jpg)

# Star Web Security

A general web security pattern extracted from a sample project: security headers and CSP, a scanner and flood guard, rate limiting, real client IP behind a proxy, session rotation, CSRF, secure uploads, IDOR prevention, `.htaccess`, and noindex.

## Structure

```
skills/star-web-security/
├── SKILL.md                    # main skill entry point (frontmatter + layer map + implementation order)
├── README.md                   # this file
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

## Using this in GitHub / other projects

1. Copy the whole `skills/star-web-security/` folder into your repository or skills folder.
2. If your tool reads skills from a `skills/` folder, this structure works as-is: `SKILL.md` with frontmatter `name: star-web-security` and `description`.
3. For a new project, start with `SKILL.md` and take the sections you need from `references/`. The code is an adaptable sample; align class names and paths with the target project's structure.
4. Before deployment, run `references/09-checklist.md`.

## Important notes

- This folder contains no sensitive data: no database password, real username, SMS password, key, domain, or personal IP. All values are samples (`example.com`, `<db-password>`, ...).
- The skill content is general advice, not a security guarantee. Every project must review ownership, inputs, and dependencies on its own.
- Open items and limitations (such as remaining inline scripts and direct `REMOTE_ADDR` use in some services) are listed in `references/10-lessons.md`.
- Made by Matin Ebrahimi & Shayan Gholami

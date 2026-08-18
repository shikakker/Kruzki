# Kruzki — Modernization Roadmap

## Repository evidence

Kruzki is a historical web project rather than a design-only archive. The repository contains HTML, PHP, JavaScript, CSS, images/files and a sizeable JSON configuration, including multiple historical/test PHP entry points.

The safest portfolio strategy is to preserve the original implementation while documenting how it would be hardened and modernized today.

## 10 improvement tasks

1. **Inventory PHP entry points** — determine the purpose of `index.php`, `test.php` and `test1.php`; prevent experimental endpoints from being exposed in any public deployment.
2. **Audit `config.json`** — check for credentials, private endpoints, personal data and obsolete configuration before publishing or deploying.
3. **Separate archive from production** — preserve the historical source but create a clearly identified modern preview path rather than silently rewriting old files.
4. **Security review** — inspect PHP input handling, output escaping, includes, filesystem access and external requests before executing the code on a public server.
5. **Remove obsolete dependencies** — inventory scripts/styles and replace unsupported libraries only in a modernization branch.
6. **Responsive QA** — review the existing HTML/CSS at current mobile, tablet and desktop widths and document layout failures.
7. **Accessibility pass** — verify semantic headings, labels, keyboard access, focus states, image alternatives and contrast.
8. **Performance pass** — optimize oversized images/assets, caching and blocking scripts while retaining an archival copy.
9. **Deployment documentation** — document required PHP version, server assumptions, writable paths and configuration instead of implying zero-config deployment.
10. **Portfolio case** — add verified screenshots, project context, role boundaries and concrete outcomes without claiming modern framework/full-stack capabilities not demonstrated by the repository.

## Recommended repository structure for a future cleanup

```text
archive/          # untouched historical implementation
preview/          # safe static screenshots or rebuilt preview
docs/             # case-study assets
README.md
MODERNIZATION.md
```

Do not move the current files until links, deployment assumptions and historical provenance have been checked.

## Security note

The presence of PHP and configuration files means this repository should not be deployed blindly. Historical code must be reviewed for secrets, unsafe request handling and compatibility before being exposed to internet traffic.

## Portfolio framing

Use Kruzki as evidence of earlier web/product work and implementation exposure. Distinguish the historical technology from current engineering practice, and emphasize what can be verified directly from the repository.
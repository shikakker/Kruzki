# Kruzki — Historical Vinyl Magnet Landing Page

Historical commercial landing-page project for custom **vinyl magnet** production and ordering.

The repository name is `Kruzki`, while the actual page title and product copy in `index.html` are focused on:

```text
Магниты
Виниловые магниты
```

This is a legacy HTML / CSS / JavaScript / PHP website rather than a modern framework application.

## Product / page structure

The site presents a conversion-oriented landing flow with sections for:

- order / lead capture;
- vinyl magnet product presentation;
- advantages;
- artwork / print requirements;
- payment;
- delivery;
- contacts.

The hero includes commercial copy such as:

```text
ВИНИЛОВЫЕ МАГНИТЫ
Срок изготовления — 24 часа
Доставка до адреса дома или офиса
Разработка дизайна любой сложности
Магнитный винил 0.4 мм
```

and a historical price claim:

```text
от 4 руб/шт.
```

These values are archival site content and should not be treated as current pricing / SLA information.

## Lead form

The page contains an order form for:

```text
name
phone
email
order description
artwork / file upload
```

The plain HTML version currently uses a placeholder-style form action.

The repository also contains PHP variants such as:

```text
index.php
test.php
test1.php
```

Before republishing the site, inspect which PHP file was intended as the real production form handler and verify that uploaded files and personal data are processed safely.

## Technology

- HTML5
- CSS
- Bootstrap
- JavaScript
- jQuery-era frontend patterns
- Slick slider
- animate.css / WOW-style animations
- PHP page / form experiments
- Google Fonts

There is no Node / npm build system in the repository root.

## Running locally

### Static HTML

You can serve the static version with any local server:

```bash
python -m http.server 8000
```

then open:

```text
http://localhost:8000/
```

### PHP variants

For PHP behavior, use a local PHP-capable server, for example:

```bash
php -S localhost:8000
```

and test the intended `.php` entry point.

## Security / privacy boundary

The historical form asks for contact information and accepts a file upload.

A modern production version would need to validate:

- allowed file types;
- maximum upload size;
- generated filenames / path traversal;
- executable-file rejection;
- malware scanning where appropriate;
- CSRF / spam protection;
- email / form injection;
- personal-data consent;
- retention / deletion behavior;
- secure transport over HTTPS.

Do not assume legacy PHP form code is safe for internet exposure without review.

## Content freshness

Before any public relaunch, verify all historical business claims, including:

- price per unit;
- 24-hour production promise;
- delivery terms;
- contact information;
- product thickness / materials;
- payment methods;
- production capabilities.

The repository documents an older commercial site, not current operational terms.

## Repository structure

```text
index.html        static landing page
index.php         PHP variation
config.json       historical configuration / page data
css/              styles and vendor CSS
js/               scripts and vendor JS
images/           page imagery
files/            supporting files
test.php          experimental PHP version
test1.php         experimental PHP version
```

## Current status

**Historical commercial landing-page archive.** The design, responsive layout, slider, order form, and PHP experiments are preserved. It is best used as evidence of earlier web / conversion-page work rather than a currently maintained e-commerce system.

## Portfolio use

This repository is useful for showing older hands-on commercial web work: product positioning, landing-page information architecture, responsive UI, lead forms, file-upload concepts, and production-oriented PHP experiments.

## License

No repository-wide license is assumed by this README. Verify rights to images, fonts, vendor scripts, logos, and commercial content before redistribution.
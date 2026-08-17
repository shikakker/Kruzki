# Completion plan

1. Classify Kruzki as a historical static commercial/landing-site artifact built from HTML/CSS/JS/vendor assets and a large media folder. Do not describe it as a modern application without evidence of an application backend.
2. Establish the site's actual purpose from HTML/config/README and preserve original terminology. Filenames alone are not sufficient evidence for product, client or campaign claims.
3. Audit `config.json` and any scripts/forms for endpoints, credentials, phone/email destinations, analytics and third-party services. Disable obsolete data submission/tracking in an archival deployment rather than sending visitor data to unknown legacy endpoints.
4. Audit image provenance and licenses, especially externally named/stock-looking files in `files/`. Do not republish assets in a new public portfolio showcase unless usage rights are known; substitute/remove questionable media in a derivative copy while preserving private historical source.
5. Review bundled Bootstrap, Slick, animate.css, fonts and other vendor code for versions/licenses/security. Preserve notices and avoid pretending vendored libraries are original code.
6. Create a clean canonical static entry point and remove broken references/duplicate asset paths only after comparing against the historical rendering. Capture screenshots before cleanup.
7. Improve accessibility while respecting the historical visual design: semantic headings, alt text where known, form labels/errors, keyboard controls for carousels, reduced motion and adequate focus states.
8. Optimize public delivery: responsive images, lazy loading, compressed media and elimination of duplicate public assets. Keep archival masters separate from optimized showcase copies.
9. Add simple static validation for broken links/assets and form endpoint safety. Do not introduce a modern framework just to increase apparent technical complexity.
10. Rewrite README as verified historical project documentation: purpose/context supported by source, technology, asset/licensing caveats, preview instructions, archival status and clear separation between design/frontend work and any unverified backend/business outcomes.

Title Page

- When a file already has a title page that isn't the standard layout (wrong paper size, or a heading missing or repeated), Title Page now builds a fresh standard page with the console picture instead of stopping with "This title block differs from the audited template". The existing page is left unchanged, and the command line says which headings didn't match. Switch: "Build a new title page when the existing one isn't the standard layout" on the Dev tab; OFF restores the earlier stop.

Tested with offline Title Page checks (non-standard page, repeated heading, wrong paper size, standard page, switch off) and the full dev-switch suite.

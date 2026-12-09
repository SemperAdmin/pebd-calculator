# Security

Please report suspected vulnerabilities privately through GitHub's
**Report a vulnerability** button on this repository's **Security** tab,
not in a public issue. Include what you found, where, and how to reproduce
it. You will get an acknowledgement, and a fix or an explanation, as soon as
practical.

This is a static site: it has no accounts and stores no user data on a
server. See the README for what, if anything, leaves the browser.

## Third-party code: SheetJS

- **Library:** SheetJS Community Edition 0.18.5, vendored at
  `assets/vendor/xlsx.full.min.js` and served from this site. There is no
  CDN or other remote script load; the Content Security Policy on both pages
  would block one.
- **Use is write-only.** The Basic Pay Comparison page uses it only to build
  and save the DTMS spreadsheet (`XLSX.utils.book_new`,
  `XLSX.utils.aoa_to_sheet`, `XLSX.utils.book_append_sheet`,
  `XLSX.writeFile`) from values the page itself calculated. The code never
  calls `XLSX.read` or `XLSX.readFile`, and there is no file-upload or
  file-open control, so no spreadsheet is ever parsed.
- **Known advisories do not apply.** The published issues for versions before
  0.19.3 and 0.20.2, CVE-2023-30533 (prototype pollution) and CVE-2024-22363
  (regular-expression denial of service), are triggered by reading a crafted
  workbook. That code path is not reachable here.
- **Follow-up:** the library may still be refreshed to a current release
  during routine maintenance.

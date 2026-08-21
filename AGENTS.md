# EASY — Residential College Management System (UI templates)

This repository holds the **front-end UI templates** for "EASY" (Sistem Pengurusan
Kolej Kediaman) for UNIMAS. It is a collection of **static HTML files only** — there
is no backend, database, build system, package manager, or lockfile in this repo.

Each top-level directory (`Allamanda_f3701d`, `Bunga_Raya_6c0403`, `Cempaka_0a2540`,
`Kasturi_1a8285`, `Kenanga_054a42`, `Rafflesia_2a7479`, `Sakura_94225c`,
`Seroja_675816`, `Tun_Ahmad_Zaidi_501979`) is a **different visual theme variant of
the same app**. `Cempaka_0a2540` is the most complete variant. Files ending in
`-topnav` are the top-navigation-bar versions of each page.

## Cursor Cloud specific instructions

- **Nothing to install/build.** This is pure static HTML/CSS with a little inline
  vanilla JS. There are no dependencies, so the startup update script is effectively
  a no-op. `python3` (3.12) and `node` (22) are already available on the VM.
- **How to run for development/preview:** serve the repo with any static file server
  from the repo root, then open a page in the browser. Example:
  `python3 -m http.server 8000` then visit
  `http://localhost:8000/Cempaka_0a2540/homepage-topnav.html`. Any port works; there
  is no hard-coded port anywhere.
- **These are hosted-platform templates, not standalone pages.** They contain
  low-code platform template syntax — `{{$.field}}` bindings, `<x-if>` / `<x-else/>`
  conditionals, and `$user$` role checks. When served as plain static files, the
  layout, CSS, icons (Font Awesome CDN), and Google Fonts all render correctly, but
  the template tags appear as literal text (e.g. `{{$_no_matrik}}`) and role-gated
  sections are not evaluated. This is expected locally — full data binding, auth
  (`{{$.logoutUrl}}` / UNIMAS SSO), Datasets, and Forms only work inside the external
  hosting platform, which is **not** part of this repo. So local testing is limited
  to visual/layout/interaction checks.
- **No lint / no automated tests exist.** There is no test framework, linter config,
  or CI in the repo. "Building" is not applicable. Verification = serving the files
  and visually confirming pages render and navigation/hover interactions work.
- External assets loaded from CDNs/hosts: Font Awesome 6.4.0, Google Fonts,
  `studentphotos.unimas.my`, `directory.unimas.my`. Missing network access only
  affects fonts/icons/photos, not layout.

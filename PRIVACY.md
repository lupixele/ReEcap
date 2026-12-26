# Privacy Policy — ReEcap

**Effective Date:** December 26, 2026

ReEcap is an unofficial browser extension that provides a clean, modern, and responsive interface for Aditya University's ECAP (`info.aec.edu.in`) and SABL (`sabl.adityauniversity.in`) portals.

## Data Collection & Transmission

**ReEcap does not collect, transmit, sell, or share any user data with the developer or any third party.**

- All logins, form submissions, postbacks, and fee payments happen directly between your browser and the official university portals.
- ReEcap contains no analytics, telemetry, ads, or external backend servers.

## Local Browser Storage

To function smoothly, ReEcap uses Chrome's built-in storage APIs strictly for your own experience:

- **`chrome.storage.sync`**: Stores non-sensitive UI preferences only (enabled/disabled toggle, dark/light mode, accent color, sidebar section state, hidden navigation items, and selected login role tab).
- **`chrome.storage.local`**: Temporarily caches your own locally parsed portal views (such as attendance counts, timetable schedule, and grade summaries) on your device so pages load faster. This data never leaves your browser and is cleared when you uninstall the extension or clear extension storage.

## Permissions Used

- **`storage`**: Used solely for the preferences and local caching described above.
- **Host access (`info.aec.edu.in`, `sabl.adityauniversity.in`)**: Used solely to apply the interface redesign and local enhancements on Aditya University ECAP and SABL portals.

## Affiliation Disclaimer

ReEcap is an independent, unofficial project created by `lupel"/` (`https://github.com/lupixele`) and is not affiliated with, endorsed by, or operated by Aditya University.

## Contact & Bug Reports

For questions, privacy inquiries, or bug reports, please open an issue at:
https://github.com/lupixele/ReEcap-legacy/issues

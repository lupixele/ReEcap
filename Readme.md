# 𝚁𝚎𝙴𝚌𝚊𝚙"/

> A clean, modern, and distraction-free interface for Aditya University student portals (**ECAP**, **SABL**, and **Maya**).

[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Install%20ReEcap-ff6b2c?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/reecap/ecoojemgbmdmjmhgkpcgncadggkdiedc)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-2563eb?style=for-the-badge)](https://developer.chrome.com/docs/extensions)
[![License: RIL v1.0](https://img.shields.io/badge/License-RIL%20v1.0-334155?style=for-the-badge)](LICENSE)

> [!IMPORTANT]
> **Install from the Chrome Web Store:** [**Add ReEcap to Chrome**](https://chromewebstore.google.com/detail/reecap/ecoojemgbmdmjmhgkpcgncadggkdiedc)  
> Legacy ZIP releases have been removed. This public repository remains open for **issues, bug reports**, and the [**Privacy Policy**](PRIVACY.md).

**ReEcap** replaces the cluttered Aditya University portal UI with a fast, cohesive dark & light workstation featuring 5 switchable accent themes. Everything runs **100% locally in your browser** — logins, postbacks, form submissions, and fee payments go directly to the official university portals with no external servers or tracking.

> **Scope**: Built for students (`info.aec.edu.in`, `sabl.adityauniversity.in`, and upcoming `maya.adityauniversity.in` support). Unofficial project created by [`𝚕𝚞𝚙𝚎𝚕"/`](https://github.com/lupixele).

---

## Install

Works on **Google Chrome**, **Microsoft Edge**, **Brave**, and other Chromium browsers:

1. Open the [**ReEcap Chrome Web Store listing**](https://chromewebstore.google.com/detail/reecap/ecoojemgbmdmjmhgkpcgncadggkdiedc).
2. Click **Add to Chrome**.
3. Visit [`info.aec.edu.in/aus/`](https://info.aec.edu.in/aus/) or [`sabl.adityauniversity.in`](https://sabl.adityauniversity.in/) — the redesigned interface activates automatically.

---

## UI Showcase

> All screenshots use anonymized sample data (`Sample Student`, `Alex Rivera`, `25A91A0001`).

### ECAP (`info.aec.edu.in`)

| Overview (Dark Mode) | Overview (Light Mode) |
| --- | --- |
| ![ECAP Student Overview — Dark Mode](docs/screens/ecap-overview.jpg) | ![ECAP Student Overview — Light Mode](docs/screens/ecap-overview-light.jpg) |

| Redesigned Login | Interactive Class Timetable |
| --- | --- |
| ![ECAP Login Page](docs/screens/ecap-login.jpg) | ![Interactive Class Timetable](docs/screens/ecap-timetable.jpg) |

| Academic Calendar (Semesters I–VIII) | Fee Receipts |
| --- | --- |
| ![Academic Calendar](docs/screens/ecap-calendar.jpg) | ![Fee Receipts](docs/screens/ecap-receipts.jpg) |

#### Course Registration
![Course Registration](docs/screens/ecap-course-registration.jpg)

---

### SABL (`sabl.adityauniversity.in`)

Clean event dashboard with summary counters and a hover-to-reveal floating navigation dock.

![SABL Home Dashboard](docs/screens/sabl-home.jpg)

---

### Maya (`maya.adityauniversity.in`) — *Rolling out in an upcoming update*

> **Note:** The Chrome Web Store currently serves an earlier published build. The redesigned Maya portal interface below is part of the next scheduled release.

| Clean Site Map | My Maya Dashboard |
| --- | --- |
| ![Maya Site Map](docs/screens/maya-sitemap.png) | ![My Maya Dashboard](docs/screens/maya-dashboard.png) |

| Owl Code | Employability |
| --- | --- |
| ![Owl Code Dashboard](docs/screens/maya-coding.png) | ![Employability Dashboard](docs/screens/maya-employability.png) |

#### Hackathons & Competitions
![Maya Hackathons](docs/screens/maya-hackathons.png)

---

## Highlights

- **Dark & Light Modes + 5 Accent Themes** — Switch between **Orange**, **Lime**, **Blue**, **Pink**, and **Yellow** live from the toolbar popup.
- **Student Overview Dashboard** — Live attendance ring, normalized active backlog count (`0` — *All subjects cleared*), fee balance, today's schedule, and upcoming calendar events.
- **Subject-Wise Attendance Hints** — Instantly shows how many classes you can safely skip or need to attend to hit the 75% target.
- **Minimal Color-Coded Timetable** — Merged multi-period lab blocks with faculty, room, and course details on hover/focus.
- **8-Semester Academic Calendar** — Searchable milestones and holidays with live status chips (`Completed`, `In Progress`, `Scheduled`).
- **Redesigned Portal Pages** — Login, Bio-Data (with default ID masking), Receipts, Online Payment, Counseling Logs, Course Registration, Marks, Grade Card, and SABL dashboards.
- **Hover-Only Floating Dock** — Compact bottom navigation bar with expandable route drawers and clean geometric SVG icons.
- **100% Local & Safe** — Only uses `chrome.storage`. No analytics, no ads, no third-party servers. Preserves native ASP.NET postbacks, Turnstile checks, and payment gateways.

---

## Privacy & Support

- **Privacy Policy:** [PRIVACY.md](PRIVACY.md)
- **Bug Reports & Feedback:** [Open an issue](https://github.com/lupixele/ReEcap-legacy/issues)
- **Author:** Made by [`𝚕𝚞𝚙𝚎𝚕"/`](https://github.com/lupixele)

---

## License

Released under the **ReEcap Institutional License (RIL v1.0)** — permitted for students, faculty, and management for personal, non-commercial educational use. See [LICENSE](LICENSE) for full terms.

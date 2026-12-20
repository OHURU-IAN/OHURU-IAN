# Ian Ohuru — Software Engineer

**Full-stack software engineer** building production applications with **TypeScript, React/Next.js, Node.js, Java/Spring Boot and PHP/Laravel**.
I take products from first commit to deployment: data models, server logic, UI, tests, and the CI/CD that ships them.

[Portfolio](https://ohuru-ian.github.io) · [CV (PDF)](https://ohuru-ian.github.io/Ian_Ohuru_CV_2026.pdf) · [Email](mailto:ohuruian@gmail.com)

**Based in Nairobi, Kenya. Open to software engineering roles**: full-stack, front-end or back-end.

---

## Tech Stack

| Area | Tools |
| --- | --- |
| **Languages** | TypeScript, JavaScript (ES2022+), Java 21, PHP, Python, SQL, HTML5, CSS3 |
| **Front end** | React 19, Next.js (App Router, Server Actions), Tailwind CSS, AG Grid, Three.js |
| **Back end** | Node.js, Express, WebSockets, Spring Boot, Laravel, Atlassian Forge, WordPress |
| **AI & integrations** | LLM function calling (Claude, Gemini) with Zod-validated tools, PayPal REST APIs and webhooks, Jira and Confluence REST APIs |
| **Data** | PostgreSQL, MySQL, SQLite, H2, JPA/Hibernate, Prisma, Eloquent, JSON Schema |
| **Testing** | JUnit 5 and Spring integration tests, Vitest, PHPUnit feature tests, Node test runner |
| **DevOps** | Git, GitHub Actions, GitHub Pages, Railway, Render, Maven, npm, Composer |

---

## Featured Projects

| Project | What it is | Stack |
| --- | --- | --- |
| **[Pesa Wallet API](https://github.com/OHURU-IAN/pesa-wallet-api)** | Mobile-wallet REST API for KES wallets tied to Kenyan phone numbers. Exact `BigDecimal` money handling that rejects rather than rounds, row-level locking taken in a fixed order so opposite transfers can't deadlock, idempotency keys so retries never double-charge, and RFC 9457 error responses. A concurrency test fires 80 simultaneous transfers and checks no money is created or lost. | Java 21, Spring Boot 4, JPA, PostgreSQL/H2, JUnit 5, OpenAPI |
| **[KaziPay](https://github.com/OHURU-IAN/kazipay)** · [live demo](https://kazipay-8oco.onrender.com) | AI billing agent for freelancers paid through PayPal. Describe a job in plain words and it builds a real PayPal draft invoice, chases overdue clients and forecasts cash flow. The agent can only *propose* sending, reminding or cancelling; a person approves each action. Tool arguments are validated with Zod and PayPal webhook signatures are verified. 40 unit tests. | Next.js, TypeScript, PayPal Invoicing API, Claude / Gemini, Zod, AG Grid, Vitest |
| **[ScopeGuard](https://github.com/OHURU-IAN/scopeguard)** | Atlassian Forge app and Rovo agent, built for Codegeist 2026, that checks every new Jira ticket against the client's statement of work in Confluence, tracks retainer hours and SLAs, and turns out-of-scope requests into change orders that a person must approve. 43 tests, including integration tests against a fake Atlassian API. | TypeScript, Atlassian Forge, Rovo, Jira and Confluence APIs, Vitest |
| **[Sweet Layers](https://github.com/OHURU-IAN/sweet-layers)** | Product catalogue with a password-protected admin CMS for full CRUD on products and image uploads. Server Actions for mutations, expiring HMAC-signed session cookies checked in both the proxy and every action, validated uploads, 3D product rendering. Deployed on Railway. | Next.js 16, React 19, TypeScript, Prisma, Tailwind, Three.js |
| **[Student Management System](https://github.com/OHURU-IAN/student-management-system)** | Laravel app for managing students and courses: staff login with rate limiting, resource controllers, Form Request validation, search, filtering and pagination, and a `belongsTo`/`hasMany` relationship that keeps students when a course is deleted. 40 feature tests run in GitHub Actions on PHP 8.2–8.4. | Laravel 12, PHP, Blade, Bootstrap 5, SQLite/MySQL |
| **[Employee Timesheet](https://github.com/OHURU-IAN/employee-timesheet)** · [live](https://ohuru-ian.github.io/employee-timesheet/) | Timesheet app used by a homecare business. Auto-totals shift hours, captures signatures and prints on one A3 page in every major browser. Includes a Python generator that builds filled sheets from JSON data, with a JSON Schema documenting the input format. | JavaScript, Python, JSON Schema |

### More projects

- **[Study Hub](https://github.com/OHURU-IAN/study-hub)**: learning-platform prototype with ordered courses, real-time chat per lesson over WebSockets, and token-protected admin controls for live streams. *Node.js, Express, `ws`*
- **[Club Registration](https://github.com/OHURU-IAN/club-desk-RU)** · [live](https://ohuru-ian.github.io/club-desk-RU/): university club directory and sign-up flow with a serverless Google Apps Script backend that records registrations in Google Sheets. Deployed by GitHub Actions. *JavaScript, Apps Script*

### Screenshots

<table>
  <tr>
    <td width="50%"><a href="https://github.com/OHURU-IAN/sweet-layers"><img src="https://raw.githubusercontent.com/OHURU-IAN/OHURU-IAN/main/assets/screenshots/sweet-layers.jpg" alt="Sweet Layers home page with a 3D cake"></a><br><sub><b>Sweet Layers</b>: catalogue home page with 3D cake</sub></td>
    <td width="50%"><a href="https://github.com/OHURU-IAN/sweet-layers"><img src="https://raw.githubusercontent.com/OHURU-IAN/OHURU-IAN/main/assets/screenshots/sweet-layers-admin.jpg" alt="Sweet Layers admin dashboard listing cakes"></a><br><sub><b>Sweet Layers</b>: admin CMS dashboard</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/OHURU-IAN/student-management-system"><img src="https://raw.githubusercontent.com/OHURU-IAN/OHURU-IAN/main/assets/screenshots/student-management-system.jpg" alt="Student Management System student list with search and filters"></a><br><sub><b>Student Management System</b>: searchable student list</sub></td>
    <td width="50%"><a href="https://ohuru-ian.github.io/employee-timesheet/"><img src="https://raw.githubusercontent.com/OHURU-IAN/OHURU-IAN/main/assets/screenshots/employee-timesheet.jpg" alt="Employee weekly timesheet"></a><br><sub><b>Employee Timesheet</b>: printable weekly timesheet</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/OHURU-IAN/study-hub"><img src="https://raw.githubusercontent.com/OHURU-IAN/OHURU-IAN/main/assets/screenshots/study-hub.jpg" alt="Study Hub home page"></a><br><sub><b>Study Hub</b>: learning platform home page</sub></td>
    <td width="50%"><a href="https://ohuru-ian.github.io/club-desk-RU/"><img src="https://raw.githubusercontent.com/OHURU-IAN/OHURU-IAN/main/assets/screenshots/club-registration.jpg" alt="Club Registration landing page"></a><br><sub><b>Club Registration</b>: club sign-up landing page</sub></td>
  </tr>
</table>

---

## How I Work

- **Ship end to end.** Schema design, server logic, UI, deployment and hand-off docs written for non-technical owners.
- **Build for real users.** Several of these projects run in production for small businesses and schools.
- **Automate the boring parts.** CI/CD pipelines, code generators and data-driven configuration instead of hard-coded content.
- **Get the hard parts right.** Money handled exactly, concurrency tested, secrets never defaulted, and AI agents that propose rather than act.
- **Keep code readable.** Typed code, tests, linting and small focused commits.

---

## Experience

- **Software Engineer**, AIMEX Software (Jul 2025 – Jun 2026): features, workflows and testing for a mobile gym-management application
- **Full Stack Web Developer**, ElevenPlusGCSE (Jun 2024 – Jun 2026): built and maintained [elevenplusgcse.com](https://elevenplusgcse.com)
- **BSc Computer Science (Software Engineering)**, Riara University, Nairobi (2022 – 2026)

---

## Contact

- Portfolio: [ohuru-ian.github.io](https://ohuru-ian.github.io)
- Email: [ohuruian@gmail.com](mailto:ohuruian@gmail.com)
- GitHub: issues and pull requests on any of my repositories are welcome

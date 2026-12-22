<a href="https://kunalrichards.github.io/"><img src="assets/readme-banner.jpg" alt="Kunal Richards, Senior QA Engineer, 8 years in software testing, creator of QA TestPro" width="100%"></a>

I test web, mobile and API products, and I build AI tools that help testers do the same. ISTQB CTFL certified, based in Ahmedabad, India.

**[Portfolio](https://kunalrichards.github.io/)** · **[QA TestPro](https://kunalrichards.github.io/qa-testpro/)** · **[CV](https://kunalrichards.github.io/cv.html)** · **[LinkedIn](https://www.linkedin.com/in/kunal-richards-qa)** · **[Email](mailto:kunalrichards4@gmail.com)**

## QA TestPro

An AI QA tool I designed and built. It covers the test cycle from requirement to release report.

<a href="https://kunalrichards.github.io/qa-testpro/"><img src="qa-testpro/dash.webp" alt="QA TestPro dashboard on a sample project, showing release readiness, pass rate and coverage" width="100%"></a>

- **Reads the product first:** code, API specs, documents and past defects
- **Writes test cases with sources:** each case lists where it came from, and a tester approves, edits or rejects it
- **Runs the tests:** Playwright, API and load tests
- **Shows the gaps:** features, endpoints and screens that have no tests
- **Reports release readiness:** the status, and the reason for it

Built with Python, the Claude API, RAG, MCP and Playwright. The screenshot uses sample data. **[See how it works](https://kunalrichards.github.io/qa-testpro/)**

## Other tools I built

| Tool | What it does | Built with |
|---|---|---|
| **AI Bug Reporter** | Turns a Jira ticket into a structured bug report with steps, severity and a root-cause hypothesis | Node.js, React, TypeScript, SQLite, Claude |
| **Test Coverage Analyser** | Joins Zephyr and GitHub data into a coverage matrix that shows the gaps | React, TypeScript, Zephyr API, GitHub API, Claude |
| **AI Test Case Generator** | Drafts test cases from Jira stories and exports them for Zephyr Scale | Python, Jira REST API, Claude |
| **Selenium Framework** | Runs JSON-driven UI tests and API smoke tests with Allure reports | Java 11, Selenium 4, TestNG, RestAssured |

These four are working prototypes. Their source code is private.

## Skills

| Area | Tools and methods |
|---|---|
| **Testing** | Manual, functional, regression, integration, end-to-end, usability, mobile |
| **API testing** | Postman, RestAssured |
| **Automation** | Selenium WebDriver with Python and Java, TestNG, Maven, Allure |
| **AI-assisted QA** | Claude Code, GitHub Copilot, Cursor, MCP servers, prompt engineering |
| **Test management** | Jira, Zephyr, Xray, TestRail, Confluence, Bugzilla |
| **Domains** | Insurance, cybersecurity, ITSM (ServiceNow), SaaS, eCommerce |

## Experience

| Period | Company | Role |
|---|---|---|
| Aug 2024 – Present | Dyad Tech | Senior QA Engineer |
| Feb 2023 – Jul 2024 | Crest Data Systems | Senior QA Engineer |
| Aug 2022 – Feb 2023 | Secomind.AI | Sr QA Engineer |
| Sep 2021 – Aug 2022 | Codal Inc. | QA Engineer |
| Nov 2018 – Sep 2021 | KudosIntech Software | QA Engineer |

## About this repository

This is the source of [kunalrichards.github.io](https://kunalrichards.github.io/). It is plain HTML, CSS and JavaScript, with no framework and no build step.

| Path | Page |
|---|---|
| `index.html` | Portfolio |
| `cv.html` | CV, with a two-page print layout |
| `qa-testpro/` | QA TestPro product page |
| `404.html` | Not-found page |

To run it on your computer:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000`. The site is published by GitHub Pages from `main`. Security notes are in [SECURITY.md](SECURITY.md).

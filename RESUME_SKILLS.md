# Resume Skills

---

## Professional Experience

### AutoTrader Canada — Analytics Implementation Specialist (Working Student) → Analytics Engineer
**April 2024 – Present · Toronto, Ontario**

**Role progression.** Joined Trader Corporation in April 2024 as an Analytics Implementation Specialist working student and moved into a full-time IC1 engineering role in February 2025. The November 2026 promotion pitch documents my case for progression to IC2.

**Team and scope:** Data Enablement (DEN), working across AutoTrader, AutoSync, and the AutoNex / AutoScout24 organization. Product and operational areas include TAdvantage dealership websites, AutoSync eCommerce, TRFFK, Paid Ads, and AdOps.

I started in analytics implementation and expanded into product measurement, software engineering, and automation. I work between Product, Analytics, and Engineering. Product gets clear success measures, Engineering gets precise event and payload requirements, Analytics gets data it can report on, and QA gets a way to verify the full path from a user action to the reporting destination. On the operational side, I build self-service tools that let AdOps complete routine dealership onboarding work directly.

#### Google Tag Manager, GA4, and analytics implementation

- **GTM and GA4 at scale.** Onboarded and maintained GTM and GA4 web tracking for 600+ TRFFK clients. Authored and maintained GTM tags, triggers, and variables across dealership websites and worked with site-specific destination IDs and conversion settings.
- **Website-to-reporting implementation.** Define the event and its meaning at the application layer, implement or specify the browser `dataLayer.push()`, map the event and parameters through GTM, and verify that GA4 receives the expected event. I can troubleshoot each step independently when a conversion is missing, duplicated, firing in the wrong context, or missing required parameters.
- **GTM configuration.** Work with custom event triggers, data layer variables, lookup-based configuration, destination IDs, and event parameters. Maintain GA4 event tags and Paid Ads conversion tags, including Google Ads conversion ID and label mapping. Account for where configuration is shared and where it must vary by dealership, page, or action.
- **GA4 measurement and reporting.** Map product questions to the right event, metric, and breakdown. Distinguish event counts from total users, define rate denominators and ordered funnels, and verify whether a parameter is available for reporting. For example, successful submission count and the number of GA4-identifiable submitters answer different questions. The same person can appear as multiple users across devices or browsers.
- **Browser and destination QA.** Use GTM Preview and Tag Assistant to see the event sequence, variable values, and which tags fired in a specific container. Use Chrome DevTools, the Network panel, page source, and the live data layer to verify the outgoing request, destination, and payload. Use GA4 DebugView or reporting checks where appropriate. These checks establish different parts of the implementation, from tag execution to request delivery to reporting availability.
- **Advertising tag setup and conversion tracking.** Configure and troubleshoot GTM tags for OpenAI Ads (ChatGPT Ads), Google Ads, Meta (Facebook Ads), Microsoft Advertising (Bing Ads), and Simpli.fi. Map site actions to the appropriate conversion events, verify that the tags fire and send the expected requests, and check that the events populate in the advertising platforms.
- **Advertising reporting and conversion troubleshooting.** Build reports in Google Ads and Meta Ads to track customer ad spend and reported conversions. Use those reports to investigate inflated or lower-than-expected conversion counts, then trace discrepancies through GTM, the browser request, and the destination as needed.
- **Paid Ads validation.** Check dealership homepages, search results pages (SRPs), and vehicle detail pages (VDPs), as well as click-to-call, successful form submissions, and timed VDP conversions. Confirm the Google Ads conversion ID and action-specific label together, and check that the request was triggered by the expected page or interaction.
- **Automotive Standards Council (ASC) implementation.** Interpret and document ASC event definitions, names, payloads, and page context for automotive websites. Use consistent form and CTA identifiers, preserve dealer context, and coordinate fixes when an implementation diverges from the event contract. This work supports AutoSync's ASC compliance and certification requirements.

#### AutoSync eCommerce — product questions, tracking plans, and validation

I work with Product Managers, software engineers across time zones, analysts, QA, and DEN on new eCommerce features. My role covers defining what needs to be measured, choosing how to capture it, and checking that the resulting data answers the original question.

- **Translate the PRD into a measurement plan.** Review the Product Manager's requirements, proposed UI and UX, and business questions. Work with Product to clarify what each question is trying to answer and why it matters. Examples include how a feature affects lead volume and how many users who begin a new flow complete the next steps. Agree on what counts as a start, completion, or successful outcome and how those rates will be calculated.
- **Audit existing tracking and define the gaps.** Review what the current implementation captures, what ASC compliance requires, and which business questions existing events and parameters already support. Define and add events or parameters where coverage is missing. Check with Analytics whether the question can be answered in GA4 or needs application records as well.
- **Write the tracking specification and developer tickets.** Walk through the new UI and document measurement requirements for each interaction or outcome in scope. Specify when and where events fire, the source and allowed values for parameters, and the expected page and dealer context. Create Jira tickets with expected payloads, reproduction steps, and acceptance criteria. Maintain the specification in Confluence and coordinate schema changes in Avo.
- **Give partner teams a reference they can use independently.** Created a central eCommerce tracking implementation guide for event definitions, requirements, and ad hoc questions. AutoSync Product Analytics credited my documentation with translating complex tracking requirements into actionable detail for a dashboard used in Product decisions. I also helped AutoSync Engineering clarify which GTM containers were in scope across TAdvantage and eCommerce.
- **Support UAT and implement the GTM and GA4 changes.** Work with developers and QA to compare actual behavior with the plan in staging and after release where applicable. Verify which event fired, what payload arrived, and what needs fixing. Update Google Tag Manager and Google Analytics so the new application events and parameters are captured and available for reporting.
- **Hand off the reporting details to analysts.** Explain what each new event and parameter represents, when it fires, and how to incorporate it into GA4 reports and dashboards. Check that the reporting setup can answer the question Product started with.

Examples from eCommerce analytics reviews. These describe measurement and validation scope across the features.

| Feature | What I worked through with Product, Analytics, and Engineering |
| --- | --- |
| **Car buyer account creation** | Clarified authentication entry, account creation and login outcomes, and how to tell a click or attempted action from a completed account event. |
| **Save Deal** | Reviewed CTA exposure and interaction, confirmed deal saves, authenticated and unauthenticated paths, and whether there was evidence for downstream CRM delivery. |
| **My Vehicles / My Deals** | Assessed navigation and vehicle interactions, saved versus recently viewed context, how a vehicle entered the list, and whether later engagement or leads could be attributed to that journey. |
| **Appointment / Test Drive** | Mapped display and first interaction to `asc_form_engagement` with `load` and `start`, and successful requests to `asc_form_submission`. Defined lead count and unique-submitters measures. Worked through the main drop-off stages and requirements for dealer, device, and language breakdowns. |
| **Deposit** | Separated CTA and form activity from payment, reservation, and refund outcomes. Identified where a confirmed business outcome would require its own reliable data source or signal. |
| **Credit Application Intent** | Assessed disclosure and CTA exposure, form engagement and successful intent submission. Reviewed how to identify this journey separately from other financing forms. |
| **Add-Ons, Accessories, and Protection Plans** | Worked through when an add-on should count as selected, whether preselected items count, what “per deal” includes, and how to measure selections, removals, and deal value. |
| **Payment Calculator** | Audited lead-gated and non-gated flows on SRP and VDP, including the inline lead-gated calculator. Checked CTA clicks, `asc_form_engagement` with `engage` for interactions and `send` for the submission action, and `asc_form_submission` for confirmed success. Checked the legacy events where required and compared key ASC parameters with the documented contract. Turned staging findings into developer tickets and documented the observed versus expected behavior. |

**GA4 investigation example.** Used a GA4 Exploration to check whether a dealership's form submissions could be attributed to specific vehicles. Of 32 submission events, six captured a VIN or stock number. All seven test-drive submissions lacked both identifiers. The finding helped distinguish form-level reporting from vehicle-level attribution and identify where the instrumentation needed investigation.

#### Tag Sheriff — Slack intake agent for TRFFK and Paid Ads

- **Led early adoption of AWS Bedrock AgentCore.** As part of the KTLO Transformer project, I adapted AutoScout24's new AgentCore golden template for DEN, built a working version of Tag Sheriff, and demoed it to the team within one week. I turned a new platform with few established examples into a shared Slack agent that DEN could maintain and extend. My promotion pitch records DEN as the first team across AutoNex to adopt the template.
- **Designed adaptive, thread-based intake.** Tag Sheriff collects missing information for GTM, tracking implementation, container access, and Paid Ads Tagging Portal requests. It keeps the thread context, recognizes conflicting or revised details, and asks targeted follow-up questions. For example, it can confirm which container ID is correct after the requester changes it and clarify whether the job is a new onboarding or a migration before it reaches an engineer.
- **Applied software engineering to an agent workflow.** Worked with Slack message events, thread state, structured agent instructions, evaluation cases, deployment and handoff behavior, and the distinction between model-led conversation and controlled operations. The stack includes a TypeScript Slack service, a Python agent runtime on AWS Bedrock AgentCore, and AWS CDK infrastructure. Evaluated model selection and cost with DEN and moved agentic triage to Claude with the team's approval.
- **Created a reusable AgentCore implementation guide.** I wrote a Confluence guide explaining how I adapted the golden template, the problems I encountered, and how I resolved them. I recorded a walkthrough and shared both resources so other engineers could get started with a working example. The guide received **78+ views** by the time of my promotion pitch. I also helped a DEN colleague deploy a separate Slack agent and understand its Slack permissions.
- **Earned recognition at a global company meeting.** DEN's Tag Sheriff implementation was recognized at a global meeting, giving other teams a working example of the AgentCore template in use. Platform Engineering recognized my initiative, and I shared feedback from the live Slack implementation with the Core team that developed the template.
- **Reported impact.** My project notes estimate at least **two hours of manual follow-up saved per ticket** for the triage work described.

#### Agentic `load.js` deployment — AdOps self-service in Slack

- **Moved a recurring campaign launch dependency into Slack.** AdOps previously waited for a DEN engineer to deploy the TRFFK `load.js` that loads the dealership's GTM container. I worked with DEN to let AdOps inspect a current script, create one when needed, and add or replace a GTM container as part of a guided Slack workflow.
- **Designed the boundary between conversational intake and deployment.** The deployment workflow resolves the dealership and GTM inputs, checks the existing file, and presents the exact proposed change for human confirmation. The publishing path uses predictable application logic for the file update, S3 upload verification, and CloudFront cache refresh status.
- **Simplified the operator experience.** Worked on letting the Paid Ads Tagging Request Form start the deployment flow, presenting numbered actions, and using **Confirm** and **Cancel** buttons in place of typed tokens. Improved the language around missing files, successful uploads, the deployed script URL, and cache refresh so AdOps could see what happened and follow up when needed.
- **Reported impact.** Roughly three routine deployments per week at about 20 minutes each translated to **about one engineering hour per week**, or **about 52 engineering hours per year** at that pace. AdOps could complete routine deployments directly, removing the **one- to two-day wait for DEN** reported in my project notes.

#### AdOps onboarding tools and infrastructure

- **Google Apps Script Paid Ads Tagging Portal.** Built a self-service web application for dealership tracking setup. AdOps can create GTM containers, manage Google Ads links and GA4 audiences, deploy conversion labels, and manage data layer lookup values. The portal guides users through the setup and validates inputs before applying changes. My project notes report **more than four engineering hours saved per ticket**, **about two days less waiting for AdOps**, and a **70% year-over-year decline in TRFFK TAdvantage onboarding tickets**, as reported in the November 2026 promotion pitch. The pitch anticipated a further drop as AdOps adopted self-service `load.js` deployment.
- **WordPress Admin publishing for Trader websites.** Built a WordPress admin plugin so AdOps could publish routine marketing variables without handing off every change to DEN. The plugin validates the input format and publishes the JavaScript snippet through the admin workflow. My project notes estimate **one to two days less waiting** for changes that previously depended on the engineering queue.
- **AWS-hosted client onboarding portal.** Architected and deployed a full-stack onboarding portal for Advertising. Built CI/CD for the application and its infrastructure and worked on hosting, configuration, and operational monitoring. My prior career records report a **62.5% reduction in ticket turnaround time** for this work.
- **Ticket volume illustration.** At an assumed baseline of 12 onboarding tickets per week, a 70% reduction would take volume to 3.6 per week, or from about 624 to 187 over a 52-week year. That is about 437 fewer tickets. At an estimated 5–7 hours of manual work per avoided ticket, the model implies **about 2,184–3,058 hours of manual work avoided per year**.
- **Handling-time illustration.** I estimate that the previous manual process took about 5–7 hours per ticket. If the reported 62.5% turnaround reduction applied to that same time measure, the implied result would be about 1.9–2.6 hours per ticket, a reduction of about 3.1–4.4 hours. At an illustrative volume of 3.6 tickets per week, that per-ticket reduction would amount to **about 585–819 hours per year**. This scenario requires both the assumed ticket volume and a like-for-like time comparison.
- **Repository automation.** Worked on CI validation and controlled Apps Script deployment. Evaluated and applied AutoScout24's Harness Composer to the Apps Script portal repository and checked the generated agent guidance, validation rules, and deployment boundary.

#### Azure-to-AWS migration — Trader and TRFFK customer-facing assets

- **Owned migration planning and cutover.** Assessed the risks of moving an Azure-hosted Trader codebase that served hundreds of Trader and TRFFK customers. Coordinated with the teams that depended on its customer-facing files, including Creative Banner, and used their input to plan the migration around live dealership traffic.
- **Moved the codebase and dealer assets to AWS.** Migrated `load.js` assets used by hundreds of dealerships and served the files through Amazon CloudFront. Carried the work from dependency discovery and risk assessment through deployment and cutover.
- **Maintained customer availability.** The promotion pitch reports no downtime during the cutover. This work demonstrates cloud migration ownership, CDN delivery, and coordination across teams with live dependencies.

#### Volvo Cars Canada — OEM tagging on TAdvantage

- **Implemented a vendor measurement specification in the Achilles application.** Translated Volvo Cars Canada's requirements into event triggers and payloads across Volvo dealership sites. Worked in PHP and JavaScript, reused shared logic across events, and queued events so they would fire when each event's required data became available.
- **Delivered across team boundaries.** Coordinated technical review and release timing with the TAdvantage Core team, kept Product and DEN informed, and worked with QA to verify data in staging and after release. Shipped ahead of the original schedule, and Volvo Cars Canada confirmed all required events with no missing data, as recorded in my project notes.
- **Achilles engineering and validation.** Shipped analytics bug fixes and new tracking in a codebase owned by another team. Worked through pull requests and reviews, and wrote Jest tests for payload shape and event firing conditions.
- **Customer impact.** The November 2026 promotion pitch credits the tagging work with helping retain Volvo Cars Canada by meeting its analytics requirements across TAdvantage dealership sites. It puts the account's annual revenue at approximately **CAD 400,000**.

#### Jaguar and Land Rover — Paid Ads conversion tracking

- **Planned and implemented the conversion tracking.** Reviewed the Advertising team's measurement plan for Jaguar and Land Rover, translated it into an efficient GTM setup, implemented the container changes, and verified the resulting conversion data in Google Ads.
- **Supported an intern and received company-wide recognition.** Worked with a co-op student on the implementation to help her learn the tracking workflow. The project received a company-wide shout-out.
- **Program context.** Earlier career records cite a **$2.5M broader OEM analytics program** covering Jaguar and Land Rover. The currency and what the figure measures are unconfirmed.

#### GA4 access workflow migration — Trader to AutoScout24

- **Migrated the request workflow.** Modified the existing Google Form, migrated the linked Google Sheets and historical request records, and updated the Google Apps Script code that supported request processing and approvals.
- **Validated and handed over the migration.** Checked that the migrated workflow and historical data were available in the new setup, verified the workflow behavior, and handed it over to DEN.

#### Other analytics and agent engineering contributions

- **TagPilot dealership tag validation.** Defined and worked on a browser-based workflow to identify TAdvantage sites, inspect the core site data layer and the TRFFK configuration event, and match Google Ads conversion IDs and labels to network requests. Covered homepage, SRP, VDP, click-to-call, form success, and timed VDP events. Work included a reviewable validation flow and local dashboard. The Slack agent's public-site inspection was pending platform confirmation in the project records I used for this entry.
- **GA4 anomaly and investigation agent.** Contributed through code review, deployment guidance, and operational troubleshooting on a teammate's Slack agent. Worked with GA4 historical reporting, the Analytics MCP integration, and AWS CloudWatch logs. Investigated date interpretation, request observability, Slack history processing, and retry behavior. A completed Slack reply and a successful GA4 API request are distinct signals when diagnosing these issues.
- **End-to-end tracking agent.** Started supporting DEN's effort to apply agentic workflows to analytics implementation. The work involves identifying suitable tracking tasks, validating output against AutoScout24 standards, and using feedback from engineers and analysts to improve handoffs. My November 2026 plan targeted the end of Q1 2027 for the rollout.
- **Agent-assisted engineering and enablement.** Spearheaded team adoption of Claude Code and use it alongside GitHub Copilot, ChatGPT, and custom GPTs for development, reviews, debugging, and documentation. Represented the team at Google's Build with AI event and shared learnings on agentic workflows, including LangGraph, LangChain, and Google ADK. My professional implementation experience includes AgentCore, Slack integrations, and controlled deployment workflows.
- **Delivery and technical communication.** Work in Agile/Scrum and Jira, including high-volume support queues, implementation tickets, sprint coordination, and cross-team delivery. Write Confluence guides, review GitHub pull requests, and turn operational feedback into improvements that other teams can test and adopt.

#### Stakeholder feedback and professional development

- **Feedback across functions.** My November 2026 promotion pitch summarized input from eight stakeholders across Platform Engineering, DEN, AutoSync Engineering, AdOps, Product Analytics, and QA. They highlighted my responsiveness and follow-through, clear Jira updates, ability to learn and apply unfamiliar tools such as AgentCore and GitHub Actions, and support for AdOps colleagues adopting the new GTM setup process under tight timelines.
- **Use feedback to improve the work.** I revised the `load.js` workflow after DEN asked for fewer steps and clearer Slack replies. My development priorities are to validate assumptions and tracking compatibility more consistently, bring initial findings and a recommendation to reviews, share dependencies and release risks earlier, and make the evidence behind technical trade-offs explicit. I am continuing to deepen my advertising-platform and business knowledge through hands-on Google Ads and Meta Ads reporting work.
- **Growth direction.** I want to become an engineering expert and apply what I learned in Paid Ads to other business areas. My November 2026 plan targeted completing the eCommerce tagging scope by the end of Q2 2027, subject to release schedules and Product decisions. It also called for sharing more implementation walkthroughs, checking AdOps adoption of the deployment workflow, and giving more actionable code-review feedback. A separate stretch goal was to help automate routine security maintenance ticket handling in DEN.

---

### Emkal Inc — Service Desk Technician Intern
**September 2023 – January 2024 · Brampton, Ontario**

#### Network & Infrastructure
- **Unifi (Ubiquiti)** — Upgraded and configured networking hardware on-site; provisioned LAN/WAN infrastructure for clients requiring reliable, enterprise-grade connectivity
- **Network Hardware Deployment** — Visited client sites to physically install and configure upgraded network equipment alongside senior team members

#### Microsoft Environment & Identity
- **Microsoft Admin Center** — Performed account delegation, user account management, and license assignment for client Microsoft 365 environments
- **Domain Controller** — Administered AD user provisioning and group policy in on-premises domain environments
- **Microsoft Azure AD (Entra ID)** — Provisioned cloud user accounts and managed identity in Azure Active Directory

#### Security & Compliance
- **Microsoft Entra (SIEM)** — Conducted security audits for suspicious activity patterns using Entra ID sign-in and audit logs
- **MFA Rollout** — Executed a mass organizational rollout of Multi-Factor Authentication, enforcing new security policy across all users
- **Security Policy Implementation** — Drafted and enforced updated security policies across client organizations

#### Support & Documentation
- **Remote IT Support** — Diagnosed and resolved complex technical issues for end users of multiple client organizations via remote support sessions
- **VoIP Deployment** — Assisted in deploying EmKal VoIP communication systems for client organizations
- **Incident Documentation** — Accurately documented all incidents and system bugs to optimize troubleshooting protocols and reduce ticket resolution time

---

### Sheridan College — Laptop and Classroom Support Technologist
**December 2022 – August 2023 · Brampton, Ontario**

#### Hardware & Asset Management
- **Hardware Lifecycle Management** — Managed an inventory of IT equipment valued at over $150,000; oversaw asset tracking, distribution, auditing, and end-of-life processes for laptops, peripherals, and printers
- **Preventive Maintenance** — Performed daily classroom and printer health checks proactively, identifying and resolving issues before they generated support tickets

#### Systems & Deployment
- **Windows 11 Deployment Testing** — Participated in compatibility assessment and UAT for Windows 11 prior to large-scale rollout across Sheridan College's network (2,000+ users)
- **Microsoft Azure Active Directory** — Maintained and updated institutional user and device records in Azure AD

#### IT Service Management
- **ServiceNow** — Created, managed, and resolved technical support tickets for faculty and students; maintained SLA compliance across high-volume request queues
- **End-User Support (500+ users)** — Resolved hardware, software, and connectivity requests for students and teaching staff; supported AV and equipment setup for special events

#### Process Improvement & Leadership
- **Service Portal Redesign** — Developed and presented UI improvement recommendations for the IT self-service portal directly to the Director and Manager of IT
- **Knowledge Base Authoring** — Created and maintained internal knowledge base articles to reduce ticket turnaround time and accelerate onboarding for new technicians
- **Experience Flow Design** — Designed the student and faculty IT interaction flow for Help Desk services, improving request routing and resolution efficiency

---

## Projects

### LazyFruit — Full-Stack Job Board

A job board SPA that aggregates listings from LazyScrape, featuring auth, saved jobs, SEO, and analytics.

#### Frontend Development

##### Core Framework & Language
- **React 18** — Built full-featured SPA with functional components, custom hooks, and React lifecycle patterns
- **JavaScript (ES2020+)** — Modern JS with async/await, destructuring, optional chaining, and ES modules
- **JSX** — Component-based UI development with React JSX syntax
- **Vite** — Configured and used Vite as build tool with HMR for fast development iteration

##### Routing
- **React Router v6** — Implemented client-side routing with dynamic routes (e.g., `/details/:jobid`, `/company/:employerId`), nested routes, and programmatic navigation

##### Styling & UI
- **Tailwind CSS v4** — Utility-first styling across entire application; implemented responsive breakpoints, dark mode classes, and animation utilities
- **CSS Variables / Custom Properties** — Implemented theme switching (dark/light mode) using CSS variables (`--bg-main`, `--text-primary`, etc.)
- **Responsive Design** — Mobile-first layout with breakpoints; distinct UX patterns for mobile vs. desktop (drawer vs. modal)
- **Bootstrap Icons & Font Awesome** — Integrated icon libraries for UI elements
- **Google Fonts** — Custom font integration for branding

##### State Management
- **React Context API** — Built multiple global context providers:
  - `AuthContext` — User session and authentication state
  - `ThemeContext` — Dark/light mode with `localStorage` persistence
  - `SavedJobsContext` — Saved jobs list with optimistic UI updates

##### HTTP & API
- **Axios** — REST API integration with `withCredentials` for session-based auth, environment-based base URL configuration via `import.meta.env`
- **REST API Consumption** — Integrated with multiple endpoints: job listings, job detail, auth, company info, saved jobs CRUD

##### Performance & UX Patterns
- **Infinite Scroll** — Implemented offset-based pagination with `requestAnimationFrame` for smooth scroll performance
- **Skeleton Loading** — Built placeholder loading states using `animate-pulse` for perceived performance
- **Optimistic UI Updates** — Immediate state updates on save/unsave with async API confirmation
- **Scroll Throttling** — Used `requestAnimationFrame` to debounce expensive scroll event handlers
- **Lazy Loading** — Load-on-demand pattern for job list pagination

##### SEO & Meta
- **React Helmet Async** — Dynamic `<title>`, `<meta>` descriptions, and Open Graph tags per page for SEO
- **Open Graph Tags** — Implemented structured social sharing metadata

##### Third-Party Integrations
- **Google Analytics 4 (GA4)** — Advanced Consent Mode integration with cookieless pings
- **Google Tag Manager (GTM)** — Tag management for analytics and tracking scripts
- **Web3Forms API** — Contact form submission integration
- **Reddit Community Integration** — Embedded community banner with UTM-tracked links

##### Browser APIs
- **Cookie Management** — Custom cookie utility for consent state (`granted`/`denied`) and UI persistence with `SameSite=Lax` security policy
- **localStorage API** — Theme preference and UI state persistence
- **Intersection Observer / Scroll Events** — Scroll-triggered data loading and sticky navigation

---

#### Backend Development

##### Framework & Runtime
- **Node.js** — Server-side JavaScript runtime; built and deployed production REST API
- **Express.js** — Routing, middleware chains, request/response handling, query parameter parsing
- **nodemon** — Development auto-restart tooling for faster iteration

##### Database
- **PostgreSQL** — Relational database with schema namespacing (`oi.*`), parameterized queries, JOINs across multiple tables, ILIKE case-insensitive search, `ON CONFLICT DO NOTHING/UPDATE` upserts, array column types, and transaction management (`COMMIT`/`ROLLBACK`)
- **node-postgres (`pg`)** — PostgreSQL client for Node.js; configured connection pooling and SSL
- **AWS RDS** — Managed PostgreSQL on RDS; configured SSL connections with CA bundle (`rejectUnauthorized: true`) and environment-variable-based credentials

##### Authentication & Identity
- **AWS Cognito** — User pool with OAuth 2.0/OIDC login; integrated post-confirmation Lambda trigger to sync users to PostgreSQL
- **OpenID Connect (OIDC)** — Implemented full Authorization Code Flow using `openid-client`: discovery, auth URL generation, callback validation, token exchange, and userinfo fetch
- **PKCE / Nonce + State** — Generated and validated `nonce` and `state` parameters to prevent CSRF and replay attacks
- **express-session** — Server-side session management with `SameSite=Lax` cookie policy; stored user identity and Cognito `sub` securely in session
- **Cognito Logout Flow** — Implemented federated logout with dynamic redirect URI construction

##### AWS Serverless
- **AWS Lambda** — Wrote Node.js Lambda handler for Cognito post-confirmation trigger; used warm invocation optimization (lazy singleton DB connection via `clientPromise`) to minimize cold-start overhead
- **Cognito Lambda Triggers** — Implemented `PostConfirmation_ConfirmSignUp` trigger to auto-provision users in PostgreSQL on signup

##### AI Integration
- **Google Gemini AI (`@google/genai`)** — Integrated Gemini `gemini-2.5-flash-lite` model to auto-generate resume keyword tags from job descriptions
- **Prompt Engineering** — Designed structured prompts to extract JSON-parseable arrays from LLM responses; handled malformed output gracefully

##### API Design & Security
- **RESTful API Design** — Built resource-based endpoints (GET, POST, DELETE) with proper HTTP status codes (200, 201, 204, 400, 401, 404, 500)
- **Dynamic SQL Filtering** — Constructed parameterized WHERE clauses at runtime based on optional query params; avoided SQL injection via positional placeholders (`$1`, `$2`, ...)
- **Offset-based Pagination** — `LIMIT`/`OFFSET` pagination with configurable page size
- **Input Validation** — Type-checked and sanitized incoming request parameters and body fields
- **CORS** — Configured `cors` middleware with `credentials: true` and explicit `origin` allowlist
- **Environment Variables** — Used `dotenv` for config isolation; zero secrets in source code

##### SEO Backend
- **Dynamic XML Sitemap** — Generated `sitemap.xml` server-side from live database records with proper XML structure, `<changefreq>`, and `<priority>` tags
- **In-Memory Caching** — Cached sitemap in process memory on startup; refreshed every 24 hours via `setInterval` to avoid per-request DB load
- **Content-Type Serving** — Set correct `application/xml` headers for sitemap and static asset serving

##### Web Scraping Integration
- **Child Process (`spawn`)** — Spawned external scraper subprocess from Node.js backend
- **Scraper Orchestration API** — Built endpoints to serve next URL to scrape (`/scrape/urls`) and receive scraped job batch inserts (`/web_scrapping/insert`) with full replace-then-insert logic and `lastscrape` timestamp tracking

---

#### DevOps & Infrastructure

##### CI/CD
- **GitHub Actions** — Wrote automated deployment pipeline triggered on push to `main`:
  - Build step: `npm install` → `vite build`
  - Deployment: SCP file transfer to remote server over SSH
  - Post-deploy: Remote Nginx restart via SSH

##### AWS
- **AWS EC2** — Deployed application on EC2 Linux instance; managed deployment destination and SSH-based access
- **SSH Key Management** — Configured SSH key-based authentication for secure CI/CD access to EC2

##### Web Server
- **Nginx** — Served static frontend build on Ubuntu Linux; configured deployment path (`/usr/share/nginx/html/`) and managed service lifecycle

##### Environment Configuration
- **Environment Variables** — Used `.env` files with Vite's `import.meta.env` for environment-specific API base URLs (dev vs. production)
- **Node.js v18** — Runtime environment; specified in GitHub Actions workflow

---

#### Code Quality & Tooling
- **ESLint** — Configured ESLint v9 with React, React Hooks, and React Refresh plugins for consistent code quality
- **npm** — Package management, dependency tracking, and script execution
- **Git & GitHub** — Version control, branching strategy, and pull request workflow
- **ES Modules** — Project configured with `"type": "module"` for native ESM support

#### Software Engineering Practices
- **Component-Driven Architecture** — Built reusable, single-responsibility React components
- **Separation of Concerns** — Contexts for state, utilities for helpers, components for UI
- **Mobile-First Responsive Design** — Designed for mobile with progressive enhancement for desktop
- **Accessibility Patterns** — Semantic HTML, keyboard-navigable UI elements
- **Security Practices** — Cookie `SameSite=Lax`, `withCredentials` for secure session handling, no token exposure in frontend state

---

### LazyScrape — AI-Guided Web Scraper

LazyScrape is the data-collection engine powering LazyFruit. It uses a large language model to navigate arbitrary company career pages without hardcoded CSS selectors, extracting structured job data and inserting it into the shared PostgreSQL database.

#### Runtime & Framework
- **Python 3.14 (async/await)** — Entire scraping stack is strictly async end-to-end, from browser navigation through DB insert
- **FastAPI** — ASGI REST + WebSocket API server exposing scraper control, company management, job export, and real-time log streaming endpoints
- **Uvicorn** — ASGI server running FastAPI in production; frontend static files served from the same process via `StaticFiles`
- **Pydantic** — Request body validation via FastAPI's `BaseModel` for all incoming API payloads

#### Browser Automation & Anti-Detection
- **Playwright (async API)** — Headless Chromium automation; incognito contexts per session, `wait_until="networkidle"` page loads, `page.evaluate()` for DOM extraction, frame-level interaction (`frame.content()`, `frame.click()`, `frame.goto()`)
- **playwright-stealth** — Applied stealth patches to every Playwright page to evade bot-detection fingerprinting
- **Headless/Headed Fallback** — Automatically retried in headed (visible) browser mode when headless returned zero jobs
- **xvfb-run** — Virtual framebuffer wrapper for running headed Playwright on headless Linux servers
- **Scroll-to-Bottom Loop** — Programmatic `scrollHeight` comparison loop to trigger lazy-loaded job cards before HTML extraction

#### AI / LLM Integration
- **Google Gemini (`gemini-2.5-flash`)** — Core intelligence of the scraper; four distinct call types: job listing page analysis, iframe candidate ranking, iframe content analysis, and structured job detail extraction
- **Structured Output / `response_schema`** — Enforced Gemini's `response_schema` (JSON Schema) on all calls to guarantee valid JSON structure and eliminate unparseable responses
- **Prompt Engineering with Session Context** — Injected full session state (pages visited, jobs found, pagination history, errors) into every LLM prompt via `ScrapingMemory.get_context_for_ai()`, enabling stateful multi-page navigation decisions
- **Multi-Stage JSON Repair** — 6-step cascade repair strategy for malformed LLM output: markdown fence stripping → escape-sequence fixing → missing-comma insertion → unescaped quote normalization → control-character removal → brace extraction as last resort
- **Dynamic Model Escalation** — Retried failed job-detail extractions with `gemini-2.5-flash` (stronger model) when the default model returned incomplete fields
- **Selector-Free Scraping** — LLM identifies pagination buttons, job links, and next-page URLs dynamically from raw HTML — no hardcoded CSS selectors anywhere in the pipeline

#### Async Concurrency & Architecture
- **asyncio Semaphore + Task Pools** — Capped concurrent browser tabs at 5 with `asyncio.Semaphore(5)` combined with `asyncio.gather()` for parallel job detail scraping across multiple pages
- **Orchestrator-Worker Pattern** — `orchestrator.py` coordinates `WebScraper`, `AIAnalyzer`, and `ScrapingMemory`; each concern fully separated into its own module
- **Parent-Child Browser Model** — Child scrapers reuse the parent's browser process but open independent incognito contexts and pages, avoiding the overhead of launching multiple browser instances
- **Per-Company Isolated Queues** — Each concurrent company scrape gets its own `asyncio.Queue` and dedicated broadcaster coroutine, fully decoupled from other running jobs
- **`ContextVar` Stdout Multiplexer** — Replaced `sys.stdout` with a custom `TextIOBase` subclass using `contextvars.ContextVar` to route each `print()` to the correct company's log queue based on which `asyncio.Task` is executing — thread-safe via `loop.call_soon_threadsafe()` for Playwright's background threads
- **Session Memory (`ScrapingMemory`)** — `@dataclass` acting as short-term working memory for a scrape session; tracked job links, pagination state, iframe state, action history, and error log; serialized to JSON after each run

#### Database (PostgreSQL / asyncpg)
- **asyncpg** — Async PostgreSQL driver with connection pool (min=2, max=10), 60-second command timeout, and schema-change detection with automatic pool teardown and recreation
- **ACID Batch Inserts** — All jobs in a batch inserted inside a single `async with conn.transaction()` block; full rollback on any error
- **Active/Inactive Job Deduplication** — Set intersection between newly scraped URLs and DB records: matched URLs skipped, URLs no longer on the career page marked `is_active = FALSE`, only genuinely new URLs scraped and inserted
- **DB Queue Scheduling** — `oi.scrapeurl` table acts as a priority queue; jobs ordered by `lastscrape ASC` with polite 2-second delays between companies — no external scheduler (Celery/Airflow)
- **Parameterized Queries** — All SQL uses positional `$1, $2, ...` placeholders; schema names validated against `^[a-zA-Z_][a-zA-Z0-9_]*$` regex before interpolation to prevent SQL injection on non-parameterizable identifiers

#### Iframe & ATS Platform Handling
- **Heuristic Iframe Scoring** — Frames scored by URL pattern matching (+400 pts for known ATS keywords), bounding-box visibility (+100 pts, area-proportional), `in_iframe` parameter presence (+120 pts), and hard negatives for analytics/tracking URLs (−1000 pts)
- **In-Page Iframe Strategy** — Read content directly from `page.frames` without browser navigation for ATS platforms embedded as iframes (Greenhouse, Lever, Workday, iCIMS, Jobvite, Taleo, BambooHR, Workable, and 10+ others)
- **AI Iframe Ranking** — When multiple iframe candidates exist, Gemini ranked them by likelihood of being a job board before the browser navigated

#### Real-Time WebSocket Streaming
- **FastAPI WebSocket** — Bidirectional channel pushing `log`, `status`, `done`, `error`, `company_start`, `company_update`, and `ping` event types to connected clients
- **Reconnect History Replay** — On reconnect, server immediately sent last 500 log lines and last 3,000 structured company events; frontend reconstructed live UI state from replayed history without re-scraping

#### Data Processing & Type Safety
- **BeautifulSoup4** — HTML cleaning pipeline: decomposed `script`, `style`, `noscript`, `svg`, `meta`, `link`, `header`, `footer`, `nav` before sending to Gemini; content capped at 60,000 characters
- **Type Coercion Layer** — `coerce_text()`, `coerce_list()`, and `parse_date()` (8 format variants) normalized LLM-extracted values before PostgreSQL insert, handling `str | list | dict | None` heterogeneity
- **Excel Export (openpyxl)** — Streamed styled `.xlsx` workbooks via `StreamingResponse`: bold blue header row, auto-width columns (capped at 60 chars), array fields joined as comma-separated strings

#### Tooling & Experimentation
- **LangGraph** — Explored `StateGraph` with typed state (`TypedDict`), nodes, and compile/invoke patterns in Jupyter notebooks for future agent pipeline design
- **Jupyter / IPython** — Used notebooks for iterative AI prompt development and pipeline prototyping
- **python-dotenv** — Environment variable isolation; zero secrets in source code

---

## Hackathon

### Hack for Good 2022 — 1st Place, $2,500 Prize

Won the Hack for Good 2022 hackathon as a **solo participant**. Built an ADHD assistance application that gamifies focus-training and passively tracks patient behavior to give doctors longitudinal data beyond clinic visits.

#### Application Development
- **Game-Based UX** — Designed an interactive game that helps users with ADHD calm down and improve focus, making therapeutic engagement feel natural rather than clinical
- **Behavioral Click Tracking** — Implemented passive click and interaction tracking to capture how patients behave when unobserved, generating time-series data for clinical review
- **Doctor Dashboard** — Built a data-sharing mechanism so physicians can monitor patient progress over time rather than relying solely on in-person assessments

#### Product & Business Model
- **Premium Section** — Designed a monetization layer to fund continued development while keeping the core therapeutic tool accessible
- **Solo Execution** — Scoped, designed, and shipped a working prototype end-to-end as the only team member within the hackathon time constraint

---

## Capstone

### NEWSLY — Capstone Project Winner, 2024

A Chrome extension for real-time fake news detection, built to address the spread of fabricated content as billions of new users come online.

#### Machine Learning
- **BERT (NLP Model)** — Trained and implemented a BERT-based text classification model to identify fabricated news articles with high accuracy
- **ML Model Integration** — Embedded a trained transformer model into a browser extension runtime for on-demand inference against live web content

#### Browser Extension Development
- **Chrome Extension** — Built a full Chrome extension (manifest, content scripts, popup UI) that intercepts and analyzes news content in the browser
- **Content Script Architecture** — Injected scripts to extract page text and pass it to the ML classification pipeline without disrupting the host page

#### Product & Monetization
- **Freemium Model** — Designed a premium tier to support development costs and long-term sustainability, applying lessons from the AutoTrader work term on analytics-driven product decisions

---

## Education

### Sheridan College — Advanced Diploma in Software Development and Network Engineering
**September 2021 – December 2024 · Brampton, Ontario**

- **Object-Oriented Programming** — Core OOP principles: encapsulation, inheritance, polymorphism, abstraction
- **Data Structures and Algorithms** — Arrays, linked lists, trees, sorting and searching algorithms, time/space complexity analysis
- **SQL Database Management** — Relational database design, query writing, normalization, and administration
- **C# / .NET** — Application development with the .NET framework
- **Network Architecture** — LAN/WAN design, OSI model, routing and switching fundamentals

---

## Summary (Resume Bullet Points)

### Frontend
- Built a full-stack job board SPA using **React 18**, **Vite**, and **Tailwind CSS v4** with dark mode, responsive design, and mobile-optimized UX
- Implemented **CI/CD pipeline with GitHub Actions** to automatically build and deploy to **AWS EC2** via SSH/SCP with **Nginx** as web server
- Developed custom **React Context** providers for auth, theme, and saved jobs with **optimistic UI updates** and `localStorage` persistence
- Integrated **Google Analytics 4** with Advanced Consent Mode, **GTM**, and **Web3Forms** for analytics and contact functionality
- Built infinite scroll pagination, skeleton loading, and scroll throttling with **requestAnimationFrame** for performance
- Implemented **SEO** with **React Helmet Async** for dynamic meta tags and Open Graph support per page

### Backend
- Built a production **Node.js/Express** REST API with session-based auth, PostgreSQL, and dynamic SQL filtering with offset pagination
- Implemented **OAuth 2.0 / OIDC Authorization Code Flow** using **AWS Cognito** with nonce/state CSRF protection and federated logout
- Wrote an **AWS Lambda** post-confirmation trigger to auto-provision Cognito users into PostgreSQL, with warm-invocation DB connection reuse
- Integrated **Google Gemini AI** to automatically generate job keyword tags from descriptions using structured prompt engineering
- Built server-side **XML sitemap generation** with in-memory caching and 24-hour auto-refresh for SEO at scale
- Secured all database connections with **SSL/TLS** (RDS CA bundle, `rejectUnauthorized: true`) and parameterized queries to prevent SQL injection

### LazyScrape
- Built an AI-guided web scraper using **Playwright** + **Google Gemini** (`gemini-2.5-flash`) that navigates arbitrary company career pages without hardcoded CSS selectors, extracting structured job data at scale
- Designed a fully async orchestration pipeline with **asyncio Semaphore** capping 5 concurrent browser tabs and `asyncio.gather()` for parallel job detail extraction across pages
- Enforced structured LLM output via Gemini's **`response_schema`** (JSON Schema) and implemented a 6-stage JSON repair cascade to handle malformed AI responses reliably
- Built a heuristic **iframe scoring and fallback system** to handle 10+ ATS platforms (Greenhouse, Lever, Workday, iCIMS, Taleo, etc.) embedded as iframes, using pattern-matching and bounding-box visibility scoring
- Implemented per-company isolated **asyncio.Queue** pipelines with a custom `ContextVar`-based stdout multiplexer to route concurrent scraper logs to the correct real-time stream without cross-contamination
- Exposed a **FastAPI** + **WebSocket** control panel with reconnect history replay (last 500 log lines + 3,000 structured events) so clients reconstruct live state without re-triggering scrapes
- Applied **playwright-stealth** and headless/headed browser fallback, with `xvfb-run` for virtual framebuffer deployment on headless Linux servers
- Implemented ACID batch DB inserts via **asyncpg** transactions with active/inactive job deduplication (set intersection against existing DB URLs) and a DB-queue scheduler ordering by `lastscrape ASC`

### AutoTrader Canada / AutoNex / AutoScout24
- Translate **AutoSync eCommerce** business questions into ASC-aligned tracking plans, GA4 reporting requirements, developer-ready data layer specifications, and QA acceptance criteria across Product, Engineering, Analytics, and DEN. Wrote tracking guidance that helped Product Analytics build an AutoSync dashboard
- Onboarded and maintained **GTM and GA4** web tracking for 600+ TRFFK clients, with hands-on validation from browser data layer and GTM triggers through destination requests and GA4 reporting
- Led DEN's early adoption of AutoScout24's **AgentCore golden template** by building a working version of **Tag Sheriff** in one week. DEN's implementation received recognition at a global company meeting, and my reusable Confluence guide received **78+ views**
- Extended Tag Sheriff with human-confirmed **`load.js` deployment** for AdOps. Project estimates put the impact at about one hour of DEN engineering time per week and one to two days less waiting for routine deployments
- Built a **Google Apps Script self-service tagging portal** and a **WordPress Admin publishing plugin**. Architected an **AWS-hosted client onboarding portal** and CI/CD pipeline. Prior records report a 62.5% reduction in ticket turnaround time for the AWS portal
- Led an **Azure-to-AWS and CloudFront migration** of customer-facing code and `load.js` assets serving hundreds of Trader and TRFFK customers. The promotion pitch reports no downtime during cutover
- Implemented **Volvo Cars Canada OEM tracking** across TAdvantage sites using PHP and JavaScript. Shipped Achilles tracking features and fixes with Jest tests, cross-team code review, and production validation
- Implemented and verified **Jaguar and Land Rover** conversion tracking in GTM and Google Ads, and supported a co-op student on the work. The project received a company-wide shout-out
- Migrated the **Trader-to-AutoScout24 GA4 access workflow**, including the Google Form, Sheets, historical records, and Apps Script code. Validated it and handed it over to DEN
- Contributed to **TagPilot** and the **GA4 anomaly alert agent**, helped colleagues adopt AgentCore and Claude Code, and represented the team at Google's Build with AI event

### Emkal Inc
- Upgraded and configured **Unifi LAN/WAN** networking hardware on-site for enterprise clients; provisioned and administered user identities via **Microsoft Azure AD** and Domain Controller
- Conducted **Microsoft Entra (SIEM)** security audits and executed a mass **MFA rollout** to enforce new organizational security policies across client environments
- Provided remote IT support, assisted in **VoIP system deployment**, and maintained incident documentation to optimize ticket resolution workflows

### Sheridan College
- Managed a $150,000+ hardware inventory with full lifecycle tracking; performed daily preventive maintenance across classrooms and printer fleets to proactively reduce ticket volume
- Participated in **Windows 11 UAT** prior to campus-wide rollout (2,000+ users); maintained institutional records in **Microsoft Azure Active Directory**
- Designed the student/faculty Help Desk interaction flow, authored knowledge base articles to accelerate onboarding, and presented IT portal redesign recommendations directly to the Director of IT

### NEWSLY (Capstone, 2024)
- Built a **Chrome extension** for real-time fake news detection, training and integrating a **BERT NLP model** to classify news articles directly in the browser
- Applied product and analytics knowledge from AutoTrader to design a **freemium monetization model** for long-term sustainability

### Hack for Good 2022
- Won **1st place ($2,500)** as a solo participant; built an ADHD assistance app combining a focus-training game with passive **behavioral click tracking** to give doctors longitudinal patient data outside of clinic visits

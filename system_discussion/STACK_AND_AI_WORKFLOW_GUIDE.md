# Trip Mo, Trip Ko — Technology Stack, Development Tools, and AI-Assisted Workflow Guide (`v1.0.0`)

> **Scope Guarantee**: Per project instructions, this guide includes **only** the programming languages, frameworks, libraries, databases, developer applications, online services, and AI tools **actually used in Trip Mo, Trip Ko (`Edselrenz/Itinerary-App`)**. Unused third-party frameworks, competing cloud platforms, and unrelated desktop software have been intentionally excluded so beginners can focus 100% on the exact ecosystem powering this system.

---

## Table of Contents

- [Introduction: Purpose and How to Use This Guide](#introduction-purpose-and-how-to-use-this-guide)
- [I. Dictionary and Brief Descriptions](#i-dictionary-and-brief-descriptions)
  - [A. General Software Development Terminology](#a-general-software-development-terminology)
  - [B. Programming Terminology](#b-programming-terminology)
  - [C. Web Development Terminology](#c-web-development-terminology)
  - [D. Mobile and Desktop Application Terminology](#d-mobile-and-desktop-application-terminology)
  - [E. Database Terminology](#e-database-terminology)
  - [F. Infrastructure, Tunneling, and Server Terminology](#f-infrastructure-tunneling-and-server-terminology)
  - [G. Security Terminology](#g-security-terminology)
  - [H. Artificial Intelligence and Agent Terminology](#h-artificial-intelligence-and-agent-terminology)
  - [I. Developer Application and Website Terminology](#i-developer-application-and-website-terminology)
- [II. Language Stack and Development Applications](#ii-language-stack-and-development-applications)
  - [A. Programming Languages Used in This Project](#a-programming-languages-used-in-this-project)
  - [B. Frontend Technology Stack (`Project/`)](#b-frontend-technology-stack-project)
  - [C. Backend Technology Stack (`backend/`)](#c-backend-technology-stack-backend)
  - [D. Database Technology Stack](#d-database-technology-stack)
  - [E. Native & Hybrid Application Stack (Android APK & Windows Desktop)](#e-native--hybrid-application-stack-android-apk--windows-desktop)
  - [F. Code Editor & AI Development Environment (VS Code + Google Antigravity)](#f-code-editor--ai-development-environment-vs-code--google-antigravity)
  - [G. Database Systems & Management Clients (PostgreSQL 16, SQLite 3, DBeaver & `db_query.py`)](#g-database-systems--management-clients-postgresql-16-sqlite-3-dbeaver--db_querypy)
  - [H. Package Managers, Runtimes, and Build Tools](#h-package-managers-runtimes-and-build-tools)
  - [I. Terminal, Command-Line, and Automation Scripts (`scripts/` & `scratch/`)](#i-terminal-command-line-and-automation-scripts-scripts--scratch)
  - [J. Version Control & Repository Management (Git & GitHub)](#j-version-control--repository-management-git--github)
  - [K. API Inspection & Testing Tools (Swagger UI, OpenAPI, PowerShell & Pytest)](#k-api-inspection--testing-tools-swagger-ui-openapi-powershell--pytest)
  - [L. UI/UX Design & Diagramming Tools (Figma & Mermaid)](#l-uiux-design--diagramming-tools-figma--mermaid)
  - [M. Local Development & Containers (Docker Desktop & Docker Compose)](#m-local-development--containers-docker-desktop--docker-compose)
  - [N. Browser & Web Inspection Tools (Chromium / Playwright)](#n-browser--web-inspection-tools-chromium--playwright)
  - [O. Hosting, Tunneling, and Edge Infrastructure](#o-hosting-tunneling-and-edge-infrastructure)
  - [P. AI Development Platforms Used (Google Antigravity & Gemini)](#p-ai-development-platforms-used-google-antigravity--gemini)
  - [Q. Project Directory of Official Websites and Online Resources](#q-project-directory-of-official-websites-and-online-resources)
  - [R. Actual Project Technology and Development Environment Inventory](#r-actual-project-technology-and-development-environment-inventory)
  - [S. Practical Example: How All Tools Fit Together in Trip Mo, Trip Ko](#s-practical-example-how-all-tools-fit-together-in-trip-mo-trip-ko)
- [III. Frontend Design](#iii-frontend-design)
  - [A. Understanding the Frontend](#a-understanding-the-frontend)
  - [B. Frontend Fundamentals](#b-frontend-fundamentals)
  - [C. UI/UX Design Principles (Figma `Travel.fig` to Code)](#c-uiux-design-principles-figma-travelfig-to-code)
  - [D. Frontend Architecture](#d-frontend-architecture)
  - [E. Frontend-to-Backend Communication](#e-frontend-to-backend-communication)
  - [F. Frontend Development Applications & Websites Used](#f-frontend-development-applications--websites-used)
  - [G. Actual Project Frontend Deep Dive (`Project/` & `desktop_client/`)](#g-actual-project-frontend-deep-dive-project--desktop_client)
- [IV. Back End](#iv-back-end)
  - [A. Understanding the Backend](#a-understanding-the-backend)
  - [B. Backend Architecture](#b-backend-architecture)
  - [C. APIs and Communication](#c-apis-and-communication)
  - [D. Database Integration](#d-database-integration)
  - [E. Authentication and Authorization](#e-authentication-and-authorization)
  - [F. Backend Architecture Pattern Used](#f-backend-architecture-pattern-used)
  - [G. Backend Development & API Tools Used](#g-backend-development--api-tools-used)
  - [H. Actual Project Backend Deep Dive (`backend/`)](#h-actual-project-backend-deep-dive-backend)
- [V. Servers and Deployment](#v-servers-and-deployment)
  - [A. Understanding Servers & Client-Server Architecture](#a-understanding-servers--client-server-architecture)
  - [B. Server Types Used in This System](#b-server-types-used-in-this-system)
  - [C. Hosting, Networking, Reverse Proxies & Tunneling](#c-hosting-networking-reverse-proxies--tunneling)
  - [D. Platforms Used (GitHub Pages, Cloudflare Workers & Docker)](#d-platforms-used-github-pages-cloudflare-workers--docker)
  - [E. End-to-End Deployment Workflow](#e-end-to-end-deployment-workflow)
  - [F. Native Application Distribution (Android APK & Windows Setup.exe)](#f-native-application-distribution-android-apk--windows-setupexe)
  - [G. CI/CD Automation (GitHub Actions)](#g-cicd-automation-github-actions)
  - [H. Container & Local Server Tools Used](#h-container--local-server-tools-used)
  - [I. Actual Project Infrastructure Audit](#i-actual-project-infrastructure-audit)
- [VI. Security](#vi-security)
  - [A. Security Fundamentals](#a-security-fundamentals)
  - [B. Application Security Controls](#b-application-security-controls)
  - [C. Common Vulnerabilities & How This System Prevents Them](#c-common-vulnerabilities--how-this-system-prevents-them)
  - [D. Database & Server Security](#d-database--server-security)
  - [E. Mobile & Desktop Application Security](#e-mobile--desktop-application-security)
  - [F. Secure Development & Verification Practices Used](#f-secure-development--verification-practices-used)
  - [G. Actual Project Security Review](#g-actual-project-security-review)
- [VII. AI, Agents, and Workflow](#vii-ai-agents-and-workflow)
  - [A. Understanding AI in Software Development](#a-understanding-ai-in-software-development)
  - [B. AI Tools Used in This Project (Google Antigravity & Gemini)](#b-ai-tools-used-in-this-project-google-antigravity--gemini)
  - [C. How AI Agents Work](#c-how-ai-agents-work)
  - [D. Prompt Engineering for Software Development](#d-prompt-engineering-for-software-development)
  - [E. AI-Assisted Software Development Life Cycle (8 Stages)](#e-ai-assisted-software-development-life-cycle-8-stages)
  - [F. Multi-Agent Development Workflow](#f-multi-agent-development-workflow)
  - [G. Practical AI Development Workflow (Empty Folder to Multi-Platform Release)](#g-practical-ai-development-workflow-empty-folder-to-multi-platform-release)
  - [H. AI Agent Project Management and Safety](#h-ai-agent-project-management-and-safety)
  - [I. Actual Project AI Workflow](#i-actual-project-ai-workflow)
- [Beginner's Learning Roadmap (Levels 1–10)](#beginners-learning-roadmap-levels-110)
- [Official Documentation & Project References](#official-documentation--project-references)
- [Conclusion: How Everything Connects](#conclusion-how-everything-connects)

---

## Introduction: Purpose and How to Use This Guide

Building a modern software product like **Trip Mo, Trip Ko** — a multi-platform travel itinerary planner for **Nueva Ecija Province, Philippines** — requires connecting three distinct layers:

1. **Technologies**: Programming languages (`Python`, `TypeScript`, `JavaScript`, `HTML`, `SCSS`, `SQL`), frameworks (`Angular 22`, `Ionic 9`, `Capacitor 8`, `Flet 1.1.2`, `FastAPI`), databases (`PostgreSQL 16`, `SQLite 3`, `IndexedDB`, `Cloudflare KV`), and APIs (`REST`, `OpenStreetMap Overpass`, `OSRM`, `Google Places/Routes`).
2. **Development Applications and Tools**: Desktop software developers open every day — **Visual Studio Code**, **Google Antigravity** (running inside VS Code as an AI agent), **DBeaver**, **Figma**, **Docker Desktop**, **Windows Terminal / PowerShell**, **FastAPI Swagger UI**, and **Inno Setup 6**.
3. **Online Resources and Services**: Websites and cloud services that host code, deliver packages, and bridge networks — **GitHub**, **GitHub Pages**, **GitHub Actions**, **Cloudflare Workers**, **`cloudflared`**, **`ngrok`**, **npmjs.com**, **PyPI**, and **Gemini**.

This guide is written for someone just starting their journey in software engineering. Every unfamiliar term is introduced gently with real-world analogies and immediately grounded in real file paths from this repository (`Project/`, `desktop_client/`, `backend/`, `cloudflare-worker/`, `scripts/`, `installer/`, and `.github/workflows/`).

---

# I. Dictionary and Brief Descriptions

## A. General Software Development Terminology

| Term | Simple Definition | Technical Explanation | Practical Example in This Project | Relationship to Other Terms |
|---|---|---|---|---|
| **Software / Application / System** | **Software** is computer instructions; an **Application** is a program users interact with; a **System** is the whole family of connected apps, servers, and databases working together. | A coordinated set of client runtimes, network proxies, API services, and persistent data stores designed to fulfill a domain goal. | **Trip Mo, Trip Ko** is a *system* composed of 3 client *applications* (Web PWA, Android APK, Windows Desktop EXE), a FastAPI backend, a Cloudflare Worker proxy, and a PostgreSQL/SQLite database. | Encompasses Frontend, Backend, Database, and Infrastructure. |
| **Software Development Life Cycle (SDLC)** | The step-by-step journey of building software from an initial idea all the way to launching and maintaining it. | Structured phases: Planning → Architecture → UI/UX Design → Implementation → Testing (QA/QC) → Documentation → Deployment → Maintenance. | This project progressed through 62 documented development phases (`docs/DEVELOPMENT_LOG.md`), ending in `v1.0.0` release verification (`488` automated tests passing). | Guided by Agile sprints, Requirements, and CI/CD pipelines. |
| **Software Architecture** | The high-level blueprint showing all major rooms of a building and how the hallways connect them. | The structural organization of subsystems, communication protocols, data boundaries, and failover paths. | Documented in [`docs/SYSTEM_ARCHITECTURE.md`](../docs/SYSTEM_ARCHITECTURE.md) and [`02-System-Architecture.md`](./02-System-Architecture.md): 4 runtime tiers communicating via REST JSON over a Cloudflare Worker reverse proxy. | Visualized with Mermaid diagrams and ERDs. |
| **Source Code** | The human-readable text files written by developers (or AI agents) that tell computers what to do. | Textual instructions written in programming languages (`*.ts`, `*.py`, `*.js`, `*.scss`, `*.html`, `*.sql`) before compilation or execution. | All code inside `Project/src/`, `backend/app/`, `desktop_client/`, `cloudflare-worker/worker.js`, and `scripts/`. | Tracked inside a Repository using Version Control (Git). |
| **Repository (Repo)** | A master project folder that stores both your source code and its complete history of every change ever made. | A Git-tracked directory (`.git/`) hosted locally and synchronized to a remote platform (**GitHub**). | `https://github.com/Edselrenz/Itinerary-App` cloned locally at `c:\Users\Edward\Desktop\CaseStudy`. | Contains Branches, Commits, Pull Requests, and Releases. |
| **Version Control, Git & GitHub** | **Version Control** is an "infinite undo button" with timestamps. **Git** is the local tool that saves snapshots; **GitHub** is the website where the repository is stored online. | Distributed source-code management (Git) paired with cloud repository hosting, issue tracking, GitHub Pages, and GitHub Actions (GitHub). | Commits like `8443a94` are saved locally via `git commit` and pushed to `origin/main` on GitHub, triggering `.github/workflows/deploy.yml`. | Powers Branches, Merges, Pull Requests, and CI/CD. |
| **Branch, Commit, Merge & Pull Request (PR)** | A **Branch** is a safe side-copy of the project to test a new feature; a **Commit** is a saved checkpoint; a **Merge** combines your side-copy back into the main project; a **PR** asks teammates to review before merging. | `git branch` isolates work; `git commit` records an immutable SHA-1/SHA-256 snapshot; `git merge` integrates history; GitHub PRs enforce review and automated CI checks. | Creating `feat/desktop-splash` to fix `SplashOverlay`, committing `TC-39`, verifying tests pass, and merging into `main`. | Essential for AI Agent Safety (Section VII.H). |
| **Debugging, Refactoring & Technical Debt** | **Debugging** is finding and fixing mistakes; **Refactoring** is cleaning up messy code without changing what it does; **Technical Debt** is the future cleanup cost of quick shortcuts. | Systematic root-cause isolation (`Traceback` / DevTools), structural code cleanup, and tracked architectural trade-offs. | Fixing `FileNotFoundError: icons.json` during PyInstaller builds (`scripts/build_standalone_exe.py`) and tracking open items in [`16-Technical-Debt-and-Roadmap.md`](./16-Technical-Debt-and-Roadmap.md). | Reduced by Automated Testing and Linters. |
| **Environment (Dev, Test, Prod)** | Separate "modes" the app runs in: **Development** (on your laptop while coding), **Testing** (running automated tests), and **Production** (live for real travelers). | Controlled by `APP_ENV` (`development` vs. `production`) and Angular `environment.ts` vs. `environment.prod.ts`. | In `development`, FastAPI enables `/docs` Swagger UI; in `production`, `/docs` is disabled and `JWT_SECRET_KEY` must be ≥32 random characters (`backend/app/core/config.py`). | Configured via Environment Variables (`.env`). |
| **Requirements, User Stories & Acceptance Criteria** | **Functional Requirements** say *what* the app must do; **Nonfunctional Requirements** say *how well* (speed, security, offline); **Acceptance Criteria** are the pass/fail checklist proving it works. | Traceable engineering specifications converted into automated test cases (`TC-01`–`TC-40`). | Functional: "Generate a 1–14 day clustered itinerary." Nonfunctional: "Work offline in rural Nueva Ecija." Verified by `scripts/verify_acceptance_gate.py` (24 checks). | Drives Sprint planning and QA testing. |
| **Issue & Bug** | An **Issue** is any tracked task or feature request; a **Bug** is an unintended defect where the app behaves incorrectly. | Tracked defect reports with reproduction steps, expected vs. actual behavior, and regression test IDs. | `BUG-14` / `TC-38`: Horizontal modal overflow in Desktop `Off-Grid Venue` dialog, fixed using `expand=True` on paired `ft.Row` fields. | Closed once a regression test passes. |

## B. Programming Terminology

| Term | Simple Definition | Technical Explanation | Practical Example in This Project | Relationship to Other Terms |
|---|---|---|---|---|
| **Programming Language & Syntax** | A **Programming Language** is a formal language for giving computers instructions; **Syntax** is its grammar rules. | Standardized vocabulary and grammar compiled or interpreted into executable machine operations. | Python (`backend/`, `desktop_client/`) uses indentation-based syntax; TypeScript (`Project/`) uses curly-brace `{}` syntax with static type annotations. | Executed by a Compiler or Interpreter inside a Runtime. |
| **Variable & Data Type** | A **Variable** is a labeled storage box; its **Data Type** defines what kind of value fits inside (text, whole number, decimal, true/false, list). | Named memory bindings typed as `str`/`string`, `int`/`number`, `float`, `bool`/`boolean`, `UUID`, `date`, or `list`/`Array`. | `daily_budget: float = 2500.0`, `is_active: bool = True`, `preferences: list[str] = ["nature", "food"]` in `backend/app/schemas/itinerary.py`. | Validated by Pydantic v2 (Python) and TypeScript (`tsc`). |
| **Function, Method, Class & Object (OOP)** | A **Function** is a reusable recipe; a **Class** is a blueprint (like "Place"); an **Object** is a real item built from that blueprint (like "Minalungao Park"); a **Method** is a function attached to a Class. | **Object-Oriented Programming (OOP)** encapsulates state (attributes) and behavior (methods) inside classes. | `class Place(Base)` in `backend/app/models/entities.py` defines the blueprint; `GoogleMapsService.compute_route()` is a method on the service object. | Core structure of Angular Components, SQLAlchemy Models, and Flet Views. |
| **Data Structure & Algorithm** | A **Data Structure** is how data is organized in memory (lists, dictionaries, sets, trees); an **Algorithm** is the step-by-step math recipe that solves a problem. | Specialized memory layouts and deterministic computational procedures with measurable time/space complexity. | `backend/app/algorithms/itinerary_generator.py` uses Haversine distance, Bayesian rating, fuzzy deduplication sets, and 2-Opt TSP permutation ordering (`itertools.permutations`). | Implemented inside Backend Services and Utilities. |
| **API, Library & Framework** | An **API** is a menu of commands one piece of software exposes to another; a **Library** is a toolbox you call when needed; a **Framework** is the skeleton of the whole house that calls *your* code. | **Inversion of Control** separates frameworks (Angular, FastAPI, Flet) from utility libraries (`Leaflet`, `httpx`, `pwdlib`, `PyJWT`). | Angular (framework) manages page lifecycles; Leaflet (library) renders map tiles when `MapPage` calls `L.map()`; FastAPI exposes our `/api/v1` REST API. | Installed as Packages/Dependencies via a Package Manager. |
| **Package, Dependency & Package Manager** | A **Package** is a downloadable code library; a **Dependency** is a package your project needs to run; a **Package Manager** downloads and tracks them. | `npm` manages JavaScript/TypeScript packages (`Project/package.json` + `package-lock.json`); `pip` manages Python packages (`requirements.txt`). | Running `npm ci` in `Project/` installs exact Angular 22.2.3 & Ionic 9 versions; `pip install -r backend/requirements.txt` installs FastAPI and SQLAlchemy. | Prevents "works on my machine" mismatches via lockfiles. |
| **Compiler, Interpreter & Runtime** | A **Compiler** translates all code before running it; an **Interpreter** reads and runs code line by line; a **Runtime** is the engine where code executes. | TypeScript is compiled to JavaScript via `@angular/build` (`esbuild`); Python runs in the CPython 3.12+ interpreter; JavaScript runs in the browser V8 engine or Cloudflare Workers V8 isolates. | `ng build` compiles `Project/src/` into `Project/www/`; Python 3.12 runs `uvicorn app.main:app`; Node.js 22 runs Angular CLI and Vitest. | Paired with Build Tools and Bundlers. |
| **SDK, CLI, Build Tool & Bundler** | An **SDK** is a platform developer kit; a **CLI** is a text-command tool; a **Build Tool / Bundler** packs hundreds of source files into optimized files ready for users. | **Android SDK** + **Gradle 8.13** build `.apk` files; **Angular CLI (`ng`)** + **`esbuild`** bundle `Project/www/`; **PyInstaller** bundles `desktop_client/` into `NuevaEcijaTravel.exe`. | `npx ng build --configuration production --no-service-worker` followed by `npx cap sync android` and `./gradlew assembleRelease`. | Run via Terminal / PowerShell or GitHub Actions CI. |
| **Linter, Formatter & Debugger** | A **Linter** spots likely bugs and bad habits; a **Formatter** automatically fixes spacing and quotes; a **Debugger** lets you pause running code to inspect variables. | Static analysis (**ESLint**, **Ruff**, **Mypy**), deterministic code formatting (**Prettier**), and breakpoint inspection (VS Code Debugger / Chrome DevTools). | `npm run lint` in `Project/` executes `ng lint --max-warnings 0`, `tsc -p tsconfig.e2e.json`, and `prettier --check`. | Keeps code clean before committing to Git. |

## C. Web Development Terminology

| Term | Simple Definition | Technical Explanation | Practical Example in This Project | Relationship to Other Terms |
|---|---|---|---|---|
| **Frontend, Backend & Full Stack** | **Frontend** is the dining room customers see; **Backend** is the kitchen processing orders; **Full Stack** means building both plus the database. | Client-side UI presentation (`Project/`, `desktop_client/`) separated from server-side business logic (`backend/`) and data persistence (`PostgreSQL`/`SQLite`). | `SuggestedWizardPage` (Frontend) sends user preferences to `POST /api/v1/itineraries/suggest` (Backend), which queries `places` (Database). | Connected over HTTP/HTTPS REST APIs. |
| **Client & Server** | A **Client** asks for information (your phone, browser, or laptop app); a **Server** listens for requests and sends back answers. | Request-response network architecture where clients initiate TCP/HTTP connections to listening server sockets. | Web Browser, Android APK, and Windows Desktop EXE are *Clients*; Uvicorn (`:8000`) and Cloudflare Worker are *Servers*. | Communicates via HTTP/HTTPS and JSON. |
| **Client-Side Rendering (CSR) & Responsive Design** | **CSR** means the browser downloads JavaScript and draws the screens locally; **Responsive Design** means layouts adapt smoothly from narrow phones to wide desktop monitors. | Angular 22 renders views dynamically inside `index.html` using zoneless change detection; SCSS flexbox/grid and Ionic breakpoints adapt UI across viewports. | `Project/src/index.html` boots `AppComponent`; `MapPage` adapts from Pixel 7 (`412px`) to widescreen desktop (`1280px+`). | Tested via Browser DevTools Responsive Mode & Playwright. |
| **DOM, HTML, CSS/SCSS, JavaScript & TypeScript** | **HTML** is the page's skeleton; **CSS/SCSS** is the paint and layout; **JavaScript** makes buttons interactive; **TypeScript** adds strict type-checking to JavaScript; the **DOM** is the live tree of elements in the browser. | Browser rendering pipeline parsing HTML/CSS into the Document Object Model, manipulated by compiled TypeScript (`~6.0.0`). | `Project/src/theme/variables.scss` defines Azure Blue (`#2563eb`) and Dark Mode (`#0b0f19`) CSS variables; `*.page.html` and `*.page.ts` define Ionic screens. | Core languages of `Project/`. |
| **HTTP, HTTPS, REST API & JSON** | **HTTP** is the language browsers and servers speak; **HTTPS** locks that conversation with encryption; **REST** uses standard URLs + verbs (`GET`, `POST`, `PATCH`, `DELETE`); **JSON** is the structured text format for data. | Stateless RFC 9110 protocol over TLS (`HTTPS`) exchanging `application/json` payloads across resource URLs (`/api/v1/places`, `/api/v1/itineraries`). | `GET /api/v1/health` returns `{"status":"ok","province_scope":"Nueva Ecija"}`. | Inspected via Browser Network Tab and Swagger UI. |
| **Local Storage, Session Storage, IndexedDB & Cache** | Places inside your browser or app to save small data locally so it survives page refreshes or works offline. | `localStorage` (persists across restarts), `sessionStorage` (clears when tab closes), `IndexedDB` (structured local object store via `@ionic/storage-angular`), and HTTP/Service Worker **Cache**. | `ne_theme_mode` and `ne_favorite_places_v1` live in `localStorage`; `ne_splash_seen_v1` lives in `sessionStorage`; Guest Mode trips live in IndexedDB (`GuestStorageService`). | Powers offline resilience alongside `ngsw-config.json`. |
| **CORS (Cross-Origin Resource Sharing)** | A browser security guard that blocks a website on Domain A (`github.io`) from calling an API on Domain B (`workers.dev`) unless Domain B explicitly sends permission headers. | HTTP headers (`Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`) negotiated via `OPTIONS` preflight requests. | Configured in `backend/app/main.py` (`CORSMiddleware`) and `cloudflare-worker/worker.js` (`ALLOWED_ORIGINS`). | Essential for GitHub Pages → Cloudflare Worker communication. |
| **PWA (Progressive Web App) & Service Worker** | A website that saves its own files and map tiles onto your device so it feels like an installed app and keeps working when rural mobile data drops. | Web App Manifest + Angular Service Worker (`ngsw-worker.js`, `Project/ngsw-config.json`) intercepting `fetch` requests to serve cached API data and OSM tiles. | Caches `/api/v1/municipalities` (7d), `/api/v1/places` (3d), and up to `1,500` OpenStreetMap tiles (14d) on GitHub Pages. | Disabled (`--no-service-worker`) inside the native Android APK. |

## D. Mobile and Desktop Application Terminology

| Term | Simple Definition | Technical Explanation | Practical Example in This Project | Relationship to Other Terms |
|---|---|---|---|---|
| **Hybrid Mobile Application (`Ionic` + `Capacitor`)** | A mobile app built using web technologies (HTML/SCSS/Angular) wrapped inside a native Android shell so it can be installed as an `.apk` and use phone hardware. | **Capacitor 8.6.0** hosts `Project/www/` inside an Android `WebView` (`https://localhost`) and bridges JS calls to native Android Java APIs. | `TripMoTripKo-release.apk` (`29.72 MB`) shares 100% of its UI codebase with the Web PWA while accessing Android GPS and Keystore. | Contrasts with pure Web Apps (no hardware Keystore/BackBtn hooks). |
| **Desktop Application (`Python Flet`)** | A standalone program installed directly on Windows that opens in its own native window without needing a web browser. | `desktop_client/` uses **Flet 1.1.2+** (Python driving a bundled Flutter desktop renderer `flet.exe`), frozen by **PyInstaller** and packaged by **Inno Setup 6**. | `NuevaEcijaTravel_Setup_v1.0.0.exe` (`156.58 MB`) and `NuevaEcijaTravel_Portable_Installer_v1.0.0.zip` (`232.64 MB`). | Connects to the exact same FastAPI backend as Web and Android. |
| **WebView, Native Plugin & Device API** | A **WebView** is a mini browser engine embedded inside an Android app; a **Native Plugin** is a bridge letting web code talk to **Device APIs** like GPS or hardware encryption. | Capacitor plugins (`@capacitor/geolocation`, `capacitor-secure-storage-plugin`, `@capacitor/app`, `@capacitor/status-bar`, `@capacitor/haptics`, `@capacitor/keyboard`). | `RouteTrackingService` calls `Geolocation.watchPosition()` for live GPS route snapping (`50m` arrival, `100m` off-route). | Requires Android Device Permissions (`ACCESS_FINE_LOCATION`). |
| **APK & App Signing (RSA-2048 Keystore)** | An **APK** is an Android installer file (like `.exe` on Windows). **App Signing** stamps it with an unforgeable cryptographic seal proving who built it. | **Android Package (`.apk`)** signed via Gradle with an RSA-2048 `.jks` keystore using Android Signature Schemes v1/v2/v3, verified by `apksigner`. | `dist_apk/TripMoTripKo-release.apk` verified with `CN=Trip Mo Trip Ko, O=Nueva Ecija Travel` (SHA-256 checksum recorded in Phase 62). | Built by `scripts/build_android_apk.ps1` and GitHub Actions. |
| **Deep Link & Application Lifecycle** | A **Deep Link** jumps straight to a specific screen with parameters; **Lifecycle** tracks when an app launches, pauses, resumes, or handles the hardware Back button. | Hash routes with query parameters (`/#/tabs/map?itineraryId=...&followRoute=true`) and Capacitor `App.addListener('backButton')`. | Tapping "Start Navigation" on `ItineraryDetailPage` deep-links into `MapPage` with the active day route loaded. | Mirrored on Desktop via `_launch_in_app_nav()` (`TC-36`). |

## E. Database Terminology

| Term | Simple Definition | Technical Explanation | Practical Example in This Project | Relationship to Other Terms |
|---|---|---|---|---|
| **Database, DBMS & Database Server** | A **Database** is an organized digital filing cabinet; a **DBMS** is the software managing it; a **Database Server** is the running process listening for connections. | **PostgreSQL 16** (client-server RDBMS in Docker on port `5432`) and **SQLite 3** (embedded single-file RDBMS at `nueva_ecija_travel.db`). | `backend/app/core/database.py` connects to PostgreSQL first (`connect_timeout=2s`) and falls back automatically to SQLite if Docker is stopped. | Inspected using **DBeaver** or **`scripts/db_query.py`**. |
| **Database Client / Management Application** | A visual or command-line tool developers open to peek inside database tables, run SQL queries, and inspect relationships — it is *not* the database itself. | External GUI client (**DBeaver**) or CLI tool (`psql`, `sqlite3`, `scripts/db_query.py`) connecting to the DBMS over TCP (`5432`) or file handle. | Opening **DBeaver** to inspect all 8 tables in `nueva_ecija_travel` or running `python scripts/db_query.py --tables`. | Separate from the PostgreSQL server engine. |
| **Relational Database, SQL, Table, Row & Column** | A **Relational Database** stores data in linked spreadsheets (**Tables**) made of horizontal **Rows** and vertical **Columns**, queried using **SQL** (Structured Query Language). | ACID-compliant schema with strict data types (`UUID`, `VARCHAR`, `NUMERIC`, `TIMESTAMPTZ`, `JSONB`/`JSON`). | 8 tables (`users`, `auth_identities`, `municipalities`, `places`, `itineraries`, `itinerary_days`, `itinerary_items`, `geospatial_cache`) totaling **109 columns**. | Mapped visually in the **ERD** (`17-ERD-Explanation-and-Discussion.md`). |
| **Primary Key (PK), Foreign Key (FK) & Unique Key (UK)** | A **PK** is a row's unique ID badge (`UUID`); an **FK** links a child row to a parent row; a **UK** forbids duplicates (like duplicate emails or town names). | Enforces entity identity and **Referential Integrity** (`ON DELETE CASCADE` vs. `ON DELETE SET NULL`). | `itinerary_days.itinerary_id` (FK) points to `itineraries.id` (PK) with `ON DELETE CASCADE`; `municipalities.name` has `unique=True` (UK). | Prevents orphaned rows and duplicate records. |
| **Schema, Migration & ORM** | A **Schema** is the blueprint of all tables; a **Migration** is a numbered upgrade step for the schema; an **ORM** translates Python objects into SQL queries automatically. | **SQLAlchemy 2.0 ORM** (`backend/app/models/entities.py`) + **Alembic** (`backend/alembic/versions/0001`–`0005`). | Running `alembic upgrade head` applies migrations `0001` through `0005` (adding `ix_places_lat_lng_active`). | Keeps SQLite and PostgreSQL schemas in sync. |
| **Index, Transaction, Connection Pooling, Backup & Restore** | An **Index** is a book's back-page index for fast searching; a **Transaction** is an "all-or-nothing" save; **Connection Pooling** reuses open DB links; **Backup/Restore** saves and recovers snapshots. | B-Tree indexes (`ix_places_lat_lng`), ACID `db.commit()`/`db.rollback()`, SQLAlchemy `pool_pre_ping=True`, and `pg_dump`/`sqlite3.iterdump()`. | `python scripts/db_backup_restore.py backup` exports a full database snapshot before migrations or OSM imports. | Protects performance and data durability. |

## F. Infrastructure, Tunneling, and Server Terminology

| Term | Simple Definition | Technical Explanation | Practical Example in This Project | Relationship to Other Terms |
|---|---|---|---|---|
| **Hosting, Domain, DNS, IP Address & Port** | **Hosting** is where files live online; a **Domain** is a human-friendly name; **DNS** is the internet's phonebook converting domains to **IP Addresses**; a **Port** is a numbered door on a computer. | Static frontend hosting (**GitHub Pages** at `edselrenz.github.io`), edge proxy domain (`*.workers.dev`), local loopback IP (`127.0.0.1`), and ports (`8000` FastAPI, `5432` PostgreSQL, `4200`/`8100` Angular). | `http://127.0.0.1:8000/api/v1/health` hits port `8000` on the local machine. | Connected to remote users via Reverse Proxy & Tunnels. |
| **Container, Docker & Docker Compose** | A **Container** is a lightweight, pre-packed shipping box containing a program and everything it needs to run; **Docker** runs containers; **Docker Compose** launches multiple containers together with one command. | OS-level process isolation defined by `backend/Dockerfile` (multi-stage `python:3.12-slim`) and orchestrated by `docker-compose.yml` / `docker-compose.prod.yml`. | `docker compose up -d` starts PostgreSQL `16-alpine` locally with persistent volume `ne_postgres_data`. | Eliminates manual PostgreSQL installation headaches. |
| **Reverse Proxy & Tunneling (`Cloudflare Worker`, `cloudflared`, `ngrok`)** | A **Tunnel** opens a secure outbound link from your private laptop to the internet; a **Reverse Proxy** sits at a permanent public address and forwards requests to whichever tunnel is currently active. | `cloudflare-worker/worker.js` + `TUNNEL_KV` proxies HTTPS requests to `cfUrl` (`*.trycloudflare.com`), fails over to `ngrokUrl` (`*.ngrok-free.dev`), and serves 24h cached JSON if both are offline. | `start_server.bat` boots Uvicorn + both tunnels and registers them at `POST /__sync_tunnel`. | Solves dynamic tunnel URL rotation for GitHub Pages and Android APK. |
| **CI/CD, Deployment, Environment Variables & Logging** | **CI/CD** is an automated robot that tests and publishes code on every push; **Environment Variables** store secret settings outside source code; **Logging** records runtime events. | **GitHub Actions** (`.github/workflows/deploy.yml`, `release-builds.yml`), `.env` loaded by `pydantic-settings`, and Python `logging.getLogger(...)`. | Pushing to `main` automatically runs 21 Backend Pytest + 348 Web Vitest tests and deploys to GitHub Pages. | Keeps secrets out of Git while automating releases. |

## G. Security Terminology

| Term | Simple Definition | Technical Explanation | Practical Example in This Project | Relationship to Other Terms |
|---|---|---|---|---|
| **Confidentiality, Integrity & Availability (CIA Triad)** | The three pillars of security: keeping secrets private (**Confidentiality**), preventing unauthorized tampering (**Integrity**), and keeping the app working (**Availability**). | Enforced via HTTPS/Argon2id/Keystore (Confidentiality), BOLA checks/JWT signatures/APK signing (Integrity), and multi-tier offline fallbacks/rate limiting (Availability). | Even if the host laptop goes offline, Availability is preserved via Cloudflare 24h KV cache + bundled 2,673-POI `osm_places.json`. | Foundation of Section VI. |
| **Authentication vs. Authorization (BOLA/IDOR)** | **Authentication** proves *who you are* (checking your ID card); **Authorization** checks *what you are allowed to touch* (making sure you can only open your own locker). | Authentication uses Argon2id + HS256 JWT (`get_current_user`); Authorization enforces **Broken Object Level Authorization (BOLA)** ownership checks (`Itinerary.user_id == current_user.id`). | If User A tries to `DELETE /api/v1/itineraries/{user_b_trip_id}`, the backend returns `404 Not Found`. | Protects private user itineraries. |
| **Hashing, Salt & Argon2id** | **Hashing** scrambles a password one way so it can never be unscrambled; a **Salt** adds random text before scrambling so identical passwords look completely different. | Memory-hard **Argon2id** (`pwdlib[argon2]`) automatically generates a unique cryptographic salt per user and stores PHC hash strings in `users.password_hash`. | `hash_password()` and `verify_password()` in `backend/app/services/auth_service.py`. | Different from Encryption (which is reversible with a key). |
| **JWT, Refresh Token, OAuth & API Key** | A **JWT** is a tamper-proof digital pass (30 min); a **Refresh Token** renews expired passes (7 days); **OAuth** lets you sign in via Google; an **API Key** identifies our server to Google Maps. | `PyJWT` signs `HS256` tokens with `type: "access"` or `"refresh"`; `google-auth` verifies Google ID tokens server-side; `GOOGLE_MAPS_API_KEY` stays strictly server-side behind a photo proxy. | `authInterceptor` (Web) and `ApiClient` (Desktop) queue concurrent `401` calls behind a single `POST /api/v1/auth/refresh`. | Stored in Android Keystore on mobile (`SecureTokenStorageService`). |
| **Input Validation, Rate Limiting, SQL Injection, XSS & SSRF** | **Input Validation** rejects bad data at the door; **Rate Limiting** blocks flood attacks; **SQL Injection** tries to sneak DB commands into search boxes; **XSS** injects scripts; **SSRF** tricks a server into calling bad URLs. | Pydantic v2 schemas, SlowAPI (`120/min` global, `30/min` auth, `10/min` refresh, `5/min` OAuth), SQLAlchemy parameterized queries + `escape_like()`, and strict regex validation on `/places/photos/{photo_name:path}`. | `get_place_photo()` rejects `../../etc/passwd` with HTTP `400 Bad Request` (`backend/app/api/v1/places.py`). | Verified in `backend/tests/test_auth.py` and Section VI. |

## H. Artificial Intelligence and Agent Terminology

| Term | Simple Definition | Technical Explanation | Practical Example in This Project | Relationship to Other Terms |
|---|---|---|---|---|
| **AI, Generative AI & Large Language Model (LLM)** | **AI** is software that performs tasks requiring human-like reasoning; **Generative AI** creates new text/code/diagrams; an **LLM** is a neural network trained on vast text and code to predict and reason. | Transformer-based foundation models (such as **Gemini**) capable of code synthesis, architectural analysis, debugging, and QA review. | **Gemini** is used in this project for QA, QC, and test verification, while **Google Antigravity** powers agentic coding inside VS Code. | Powers AI Coding Assistants and AI Agents. |
| **AI Agent & Agentic Workflow** | Unlike a basic chatbot that only gives text advice, an **AI Agent** can read your project files, edit code, run terminal commands, execute tests, see errors, and fix them in a loop under your supervision. | An LLM equipped with **Tool Calling** (`read_file`, `edit_file`, `write_file`, `run_command`) executing an iterative Plan → Act → Observe → Verify loop. | **Google Antigravity** inside VS Code audited all 17 `system_discussion/` files, fixed `SplashOverlay` (`TC-39`) and `WelcomeView` (`TC-40`), rebuilt `Setup.exe`, and verified tests. | Supervised via Human-in-the-Loop approval and Git checkpoints. |
| **Prompt Engineering, System Prompt, Context Window & Tokens** | A **Prompt** is your instruction to the AI; **Tokens** are word-pieces the AI counts; the **Context Window** is the AI's working memory limit; a **System Prompt** sets its core rules. | Structuring role, context, constraints, and acceptance criteria to maximize accuracy within the model's token budget. | [`STACK_AND_AI_WORKFLOW_GUIDE_PROMPT.md`](../STACK_AND_AI_WORKFLOW_GUIDE_PROMPT.md) and `/coding-and-system-development` skill prompts. | Directly affects output precision and prevents Hallucinations. |
| **AI Skill, Tool Calling, Hallucination & Human-in-the-Loop** | An **AI Skill** is a reusable instruction manual (`SKILL.md`); **Tool Calling** lets the AI run real commands; a **Hallucination** is when AI invents false facts; **Human-in-the-Loop** means *you* review and approve critical decisions. | Structured tool invocation schemas paired with verification gates (`pytest`, `vitest`, `eslint`) so AI claims are verified against real execution rather than assumed. | Invoking `/coding-and-system-development` to update `docs/PROJECT_OVERVIEW.md` and verifying every claim against actual repo files. | Core safety principle in Section VII.H. |

## I. Developer Application and Website Terminology

| Term | Simple Definition | Technical Explanation | Practical Example in This Project | Relationship to Other Terms |
|---|---|---|---|---|
| **Code Editor, Extension & AI Agentic IDE** | A **Code Editor** is where you write code (like **VS Code**); **Extensions** add extra superpowers; an **AI Agentic IDE** embeds an autonomous coding agent directly inside the editor. | **Visual Studio Code** configured via `.vscode/extensions.json` (`ESLint`, `Prettier`, `Angular Language Service`) paired with **Google Antigravity** running as the integrated AI agent. | Developers open `c:\Users\Edward\Desktop\CaseStudy` in VS Code with Antigravity for editing, terminal commands, and QA. | Connects to Git, Terminal, and Linters. |
| **Terminal, Shell & Automation Script** | The **Terminal** is the text window (**Windows Terminal**); the **Shell** is the command interpreter inside it (**PowerShell** / **CMD**); a **Script** is a saved list of terminal commands. | Executes CLI tools (`python`, `npm`, `git`, `docker`, `gradlew`, `ISCC`) interactively or via automated `.ps1`, `.bat`, and `.py` scripts. | `start_server.bat` → `scripts/start_server.ps1`; `scripts/build_desktop_installer.ps1`; `scripts/build_android_apk.ps1`. | Essential for running local servers, tests, and builds. |
| **UI/UX Design Tool, Wireframe, Mockup & Prototype** | A design app (**Figma**) used to draw screens before writing code: **Wireframes** (rough boxes), **Mockups** (polished colors/fonts), and **Prototypes** (clickable demos). | Vector interface design file (`Travel.fig`) defining color tokens (`#2563eb`, `#0f172a`), typography (`Inter`), spacing, and mobile screen flows. | `Travel.fig` in the project root guided both `Project/src/theme/variables.scss` and `desktop_client/config/settings.py`. | Handed off to Frontend Developers to implement in code. |
| **Diagramming Tool, Package Registry & Official Documentation** | **Diagramming Tools** (**Mermaid**) draw architecture/ERD charts from text; **Package Registries** (**npmjs.com**, **PyPI**) host libraries; **Official Documentation** is the authoritative manual from a tool's creators. | Text-as-diagram rendering in Markdown (`mermaid` blocks), public package mirrors, and vendor reference sites. | Mermaid diagrams in `docs/SYSTEM_ARCHITECTURE.md` and `system_discussion/17-ERD-Explanation-and-Discussion.md`. | Listed in Section II.Q and Official References. |

---

# II. Language Stack and Development Applications

A **technology stack** is the complete set of programming languages, frameworks, databases, desktop tools, and cloud services layered together to build and run an application. No single language or tool does everything well: browsers natively execute HTML/CSS/JavaScript (compiled from TypeScript), Python excels at rapid REST APIs, data ETL scripts, and Flet desktop apps, and PostgreSQL excels at ACID-compliant relational storage.

### Diagram 4: Technology Stack Relationship (Trip Mo, Trip Ko)

```mermaid
flowchart TB
    subgraph DevTools["Developer Applications & AI Tools (Used on Workstation)"]
        VSC["Visual Studio Code\n+ Extensions"]
        AGY["Google Antigravity\n(AI Agent in VS Code)"]
        GEM["Gemini\n(QA, QC & Testing)"]
        FIG["Figma (Travel.fig)\n& Mermaid Diagrams"]
        DBV["DBeaver & scripts/db_query.py\n(DB Clients)"]
        TERM["Windows Terminal / PowerShell\n+ Docker Desktop"]
    end

    subgraph Languages["Programming Languages"]
        TS["TypeScript / HTML / SCSS"]
        PY["Python 3.12+"]
        JS["JavaScript (ES Modules)"]
        SQL["SQL"]
    end

    subgraph Frameworks["Frameworks, Runtimes & Libraries"]
        ANG["Angular 22.2 + Ionic 9\n+ Leaflet + Capacitor 8.6"]
        FLET["Python Flet 1.1.2\n+ SlippyMapCanvas + PyInstaller"]
        FAST["FastAPI + Uvicorn\n+ SQLAlchemy 2.0 + Alembic"]
        CFW["Cloudflare Workers Runtime\n(worker.js + Wrangler)"]
    end

    subgraph DataInfra["Databases, Packaging & Hosting"]
        DB[("PostgreSQL 16 (Docker)\n& SQLite 3 Fallback")]
        EDGE[("Cloudflare KV (TUNNEL_KV)\n+ cloudflared & ngrok")]
        DIST["GitHub Pages (PWA)\nAndroid APK (Gradle/JDK 21)\nWindows Setup.exe (Inno Setup 6)"]
    end

    DevTools --> Languages
    TS --> ANG --> DIST
    PY --> FLET --> DIST
    PY --> FAST --> DB
    SQL --> DB
    JS --> CFW --> EDGE --> FAST
```

*Beginner Explanation*: You use **Developer Applications** (top box) to write **Programming Languages** (second box), which plug into **Frameworks & Runtimes** (third box), which finally run on **Databases, Edge Proxies, and Distribution Targets** (bottom box).

---

## A. Programming Languages Used in This Project

| Language | What It Is & Where It Operates | Role in Trip Mo, Trip Ko | Strengths & Limitations | Frameworks / Tools Paired With It |
|---|---|---|---|---|
| **HTML** | HyperText Markup Language — structures every web/mobile screen (`Project/src/**/*.html`). | Defines Ionic UI templates (`<ion-content>`, `<ion-card>`, `<ion-tabs>`), forms, and modals. | Universal browser structure; cannot style or compute logic alone. | Angular 22 templates, Ionic 9 components. |
| **CSS / SCSS** | Cascading Style Sheets / Sass — controls colors, typography, spacing, and dark mode (`Project/src/**/*.scss`). | Implements Figma color tokens (`#2563eb`, `#0f172a`, `#0b0f19`), responsive layouts, and `body.dark` theming. | SCSS adds variables and nesting; compiled to CSS by Angular CLI. | `Project/src/theme/variables.scss`, `global.scss`. |
| **TypeScript (`~6.0.0`)** | Strongly typed superset of JavaScript compiled down to JS (`Project/src/**/*.ts`, `Project/e2e/`). | Powers all Angular pages, services, HTTP interceptor, Leaflet map logic, and Vitest/Playwright tests. | Catches type/null bugs before runtime; requires compilation (`tsc`/`esbuild`). | Angular 22.2.3, Ionic 9, Capacitor 8.6, RxJS 7.8, Vitest, Playwright. |
| **JavaScript (ES Modules)** | Native scripting language of browsers and Cloudflare Workers (`cloudflare-worker/worker.js`, `Project/custom_itinerary_qa.mjs`). | Powers the Cloudflare Worker edge reverse proxy and standalone Node.js QA verification script. | Zero build step on Workers/Node; lacks compile-time type safety without TypeScript. | Cloudflare Workers runtime, Node.js 22, Wrangler. |
| **Python (`3.12+`)** | High-level, readable general-purpose language (`backend/`, `desktop_client/`, `scripts/`). | Powers the entire FastAPI REST backend, itinerary generator algorithm, Flet Windows Desktop app, OSM ETL pipeline, DB query CLI, and PyInstaller builder. | Rapid development and unified backend/desktop/scripting codebase; needs PyInstaller to ship to non-Python Windows users. | FastAPI, Uvicorn, SQLAlchemy 2.0, Alembic, Pydantic v2, Flet 1.1.2, Pytest. |
| **SQL** | Structured Query Language — language for querying and modifying relational databases. | Executed via SQLAlchemy ORM, Alembic migrations (`0001`–`0005`), **DBeaver**, and `scripts/db_query.py`. | Declarative, ACID-safe relational querying; dialect nuances exist between PostgreSQL (`JSONB`) and SQLite (`JSON`). | PostgreSQL 16, SQLite 3, SQLAlchemy, DBeaver. |
| **PowerShell / Batch / Inno Setup / Gradle** | Automation & build scripting languages (`scripts/*.ps1`, `*.bat`, `installer/NuevaEcijaTravel.iss`, `Project/android/app/build.gradle`). | Starts/stops servers & tunnels, compiles Android APKs, and builds Windows `Setup.exe`. | Ideal for OS and packaging automation; platform-specific (Windows for `.ps1`/`.iss`). | Windows Terminal, Inno Setup 6 (`ISCC.exe`), Gradle 8.13 (JDK 21). |

## B. Frontend Technology Stack (`Project/`)
- **Angular `22.2.3` (Zoneless Standalone)**: Core web application framework using `provideZonelessChangeDetection()` (no `Zone.js` overhead), lazy-loaded standalone components, Reactive Forms (`FormGroup`), and `HttpClient`.
- **Ionic Angular `^9.0.0` + Ionicons `^8.1.0`**: Mobile-first UI component library providing native-feeling headers, 4-tab bottom navigation (`<ion-tabs>`), modals, bottom sheets, and toast alerts.
- **RxJS `~7.8.0`**: Reactive stream library powering service state (`BehaviorSubject`) and the concurrent `401` JWT refresh queue in `auth.interceptor.ts`.
- **Leaflet `^1.9.4` + `leaflet.markercluster ^1.5.3`**: Interactive slippy tile mapping and spatial marker clustering for 2,673 Nueva Ecija POIs, guarded by a `window.L` wrapper in `Project/src/main.ts`.
- **`@ionic/storage-angular ^4.0.0`**: Offline IndexedDB / LocalStorage wrapper storing Guest Mode itineraries (`GuestStorageService`).
- **`@angular/service-worker` (`ngsw-config.json`)**: PWA caching engine for GitHub Pages (`municipalities-api` 7d, `places-api` 3d, `osm-tiles-nueva-ecija` 14d / 1,500 tiles).

## C. Backend Technology Stack (`backend/`)
- **FastAPI `>=0.115.0` + Uvicorn `[standard]`**: High-performance Python ASGI REST API framework and web server (`0.0.0.0:8000`) with automatic OpenAPI/Swagger documentation (dev-only) and dependency injection (`Depends`).
- **Pydantic v2 + `pydantic-settings`**: Validates and normalizes JSON request/response payloads (`backend/app/schemas/`) and loads `.env` configuration with production secret enforcement (`backend/app/core/config.py`).
- **SQLAlchemy `2.0+` + `psycopg[binary]` + Alembic**: Type-annotated ORM (`Mapped[...]`), PostgreSQL v3 driver, and 5 sequential schema migrations (`0001`–`0005`).
- **`pwdlib[argon2]` + `PyJWT` + `google-auth` + `SlowAPI`**: Argon2id password hashing, HS256 JWT tokens (`30m` access / `7d` refresh), server-side Google OAuth ID token verification, and loopback-aware IP rate limiting.
- **`httpx` & `requests`**: HTTP clients used for Google Places API (New), Google Routes API v2, OSRM routing, photo proxying, and OSM Overpass fetching.

## D. Database Technology Stack
- **PostgreSQL `16-alpine` (Primary Relational DBMS)**: Runs inside Docker (`docker-compose.yml` / `docker-compose.prod.yml`) on port `5432`, using binary `JSONB`, `UUID`, `NUMERIC(10,2)`, and B-Tree composite indexes.
- **SQLite 3 (Automatic Local Fallback & Test DBMS)**: Single-file relational database (`nueva_ecija_travel.db`) activated automatically by `backend/app/core/database.py` if PostgreSQL fails to connect within `2` seconds; also runs in-memory (`sqlite:///:memory:`) with `StaticPool` for fast backend Pytest runs.
- **Client & Edge Stores**: Browser **IndexedDB / `localStorage` / `sessionStorage`** (`Project/`), **Android Keystore** (`capacitor-secure-storage-plugin`), Desktop atomic **JSON files** (`%LOCALAPPDATA%\NuevaEcijaTravel\storage`), and **Cloudflare KV** (`TUNNEL_KV`) for tunnel registry + 24h edge cache.

## E. Native & Hybrid Application Stack (Android APK & Windows Desktop)
- **Android Hybrid Native (`Project/android/`)**: **Capacitor `8.6.0`** wraps the compiled Angular `Project/www/` bundle (built with `--no-service-worker`) into an Android WebView (`ph.nuevaecijatravel.app`), bridging `@capacitor/geolocation`, `capacitor-secure-storage-plugin`, `@capacitor/app` (hardware Back button), `@capacitor/status-bar`, `@capacitor/haptics`, and `@capacitor/keyboard`. Compiled via **Gradle `8.13`** + **Eclipse Temurin JDK `21`** + **Android SDK** (`android.builder.sdkDownload=true`) into `TripMoTripKo-debug.apk` (`30.88 MB`) and RSA-2048 signed `TripMoTripKo-release.apk` (`29.72 MB`).
- **Windows Native Desktop (`desktop_client/`)**: **Python Flet `>=1.1.2`** (Flutter desktop renderer) + **`flet-map`** + custom 1,618-line **`SlippyMapCanvas`** (with bundled zoom 9–13 tiles and `%LOCALAPPDATA%` `.write_probe` relocation). Packaged via **PyInstaller** (`scripts/build_standalone_exe.py` with `build_temp/dist_stage` NTFS hot-swap) and **Inno Setup 6** (`installer/NuevaEcijaTravel.iss`, LZMA2/ultra64) into `NuevaEcijaTravel_Setup_v1.0.0.exe` (`156.58 MB`) and `NuevaEcijaTravel_Portable_Installer_v1.0.0.zip` (`232.64 MB`).

| App Type Used Here | How It Works | What Is Reused vs. Platform-Specific |
|---|---|---|
| **Web App / PWA (`GitHub Pages`)** | Runs in any browser with `ngsw-worker.js` offline caching. | Reuses 100% of `Project/src/` UI and FastAPI backend. |
| **Hybrid Android APK (`Capacitor 8`)** | Wraps `Project/www/` in Android WebView with native plugins. | Reuses 100% of `Project/src/` UI + backend; adds native Android Keystore, GPS chip, StatusBar, and Back button. |
| **Windows Desktop App (`Flet`)** | Native Python/Flutter window (`NuevaEcijaTravel.exe`). | Reuses 100% of FastAPI backend, database, and `osm_places.json`; implements dedicated Python Flet views (`desktop_client/views/`) and `SlippyMapCanvas`. |

## F. Code Editor & AI Development Environment (VS Code + Google Antigravity)
- **Visual Studio Code (VS Code)** *(Confirmed — `.vscode/settings.json`, `.vscode/extensions.json`, user-confirmed)*: A lightweight, extensible code editor supporting TypeScript, Python, SCSS, HTML, SQL, PowerShell, and Markdown. Project-recommended extensions include `dbaeumer.vscode-eslint`, `esbenp.prettier-vscode`, `Angular.ng-template`, and `Webnative.webnative`. Free and open-source.
- **Google Antigravity (AI Coding Agent inside VS Code)** *(Confirmed — user-confirmed)*: An agentic AI environment embedded inside VS Code that reads repository files, edits code across `Project/`, `desktop_client/`, and `backend/`, executes terminal commands and test suites, inspects screenshots/logs, and verifies changes under human supervision.
- **Distinction**: VS Code is the *code editor* where files are viewed and edited; Google Antigravity is the *AI agent* operating inside VS Code; Python and TypeScript are the *programming languages* being edited.

## G. Database Systems & Management Clients (PostgreSQL 16, SQLite 3, DBeaver & `db_query.py`)

It is critical for beginners not to confuse a **Database Server** with a **Database Management Client**:
- **PostgreSQL 16** (running in Docker) and **SQLite 3** (`nueva_ecija_travel.db`) are the **Database Systems (DBMS)** that actually store rows on disk and execute SQL.
- **DBeaver** *(Confirmed — user-confirmed)* and **`scripts/db_query.py`** *(Confirmed — in repository)* are **Database Management Clients** — visual or terminal windows you open to connect *to* PostgreSQL or SQLite so you can browse tables, inspect ERDs, run queries, and export data.

### Practical Walkthrough: Using PostgreSQL 16 with DBeaver (and `db_query.py`) in This Project
1. **Start the PostgreSQL 16 Server (Docker)**: Run `docker compose up -d` in Windows Terminal. Docker starts container `ne_postgres` listening on `127.0.0.1:5432`.
2. **Initialize Schema & Seed Data**: Run `python scripts/setup_postgres.py` (executes `alembic upgrade head` for migrations `0001`–`0005` and seeds 12 municipalities + 18 featured places).
3. **Connect via DBeaver**: Open **DBeaver** → *New Database Connection* → select **PostgreSQL** → enter Host `127.0.0.1`, Port `5432`, Database `nueva_ecija_travel`, and the username/password from your local `.env` → click **Test Connection** → **Finish**.
4. **Browse Tables & Relationships**: Expand `nueva_ecija_travel → Schemas → public → Tables` in DBeaver to view all 8 tables (`users`, `places`, `itineraries`, etc.) and click the **ER Diagram** tab to inspect foreign keys visually.
5. **Run SQL Queries (in DBeaver SQL Editor or `scripts/db_query.py`)**:
   ```sql
   SELECT m.name AS town, COUNT(p.id) AS poi_count
   FROM municipalities m
   LEFT JOIN places p ON p.municipality_id = m.id
   GROUP BY m.name
   ORDER BY poi_count DESC;
   ```
   *(Terminal equivalent: `python scripts/db_query.py --tables` or `python scripts/db_query.py --postgres "SELECT name, category FROM places WHERE is_featured = true"`.)*
6. **Back Up & Restore**: Run `python scripts/db_backup_restore.py backup` (wraps `pg_dump` for PostgreSQL or `iterdump()` for SQLite) and `python scripts/db_backup_restore.py restore backups/<file>`.

## H. Package Managers, Runtimes, and Build Tools
- **Node.js `22.x` + `npm` (`Project/package-lock.json`)**: Runs Angular CLI (`ng`), installs locked frontend packages via `npm ci`, and executes Vitest (`npm run test:unit`) and ESLint (`npm run lint`).
- **Python `3.12+` + `pip` + `.venv`**: Isolates backend (`backend/requirements.txt`) and desktop (`desktop_client/requirements.txt`) packages inside a virtual environment.
- **Angular Build (`@angular/build` / `esbuild`)**: Compiles TypeScript and SCSS into optimized static web bundles (`Project/www/`).
- **Gradle `8.13` (`gradlew`) + JDK `21`**: Compiles the Capacitor Android project into signed `.apk` files.
- **PyInstaller + Inno Setup 6 (`ISCC.exe`)**: Bundles Python + Flet into `dist/NuevaEcijaTravel/NuevaEcijaTravel.exe` and compiles the LZMA2 `Setup.exe` Windows installer.

## I. Terminal, Command-Line, and Automation Scripts (`scripts/` & `scratch/`)
- **Windows Terminal & PowerShell / CMD**: The primary command-line environment used on Windows to run `uvicorn`, `ng serve`, `pytest`, `git`, `docker compose`, and project automation scripts.
- **Project Automation Scripts (`scripts/`)**:
  - *Server & Tunnels*: `start_server.ps1` (`start_server.bat`), `stop_server.ps1` (`stop_server.bat`), `run_daemon.py`.
  - *Database & OSM ETL*: `setup_postgres.py`, `start_postgres.ps1`, `db_query.py`, `db_backup_restore.py`, `fetch_osm_places.py`, `import_osm.py`, `seed_featured_places.py`, `export_osm_to_client_asset.py`.
  - *Builds & QA*: `build_standalone_exe.py`, `build_desktop_installer.ps1`, `build_android_apk.ps1`, `verify_acceptance_gate.py`.
- **Scratch Utilities (`scratch/`)**: Holds temporary operational outputs (e.g., `scratch/active_tunnel.txt`) and one-off helper scripts during local debugging.

## J. Version Control & Repository Management (Git & GitHub)
- **Git** tracks every source edit locally; **GitHub** (`https://github.com/Edselrenz/Itinerary-App`) hosts the remote repository, triggers **GitHub Actions** CI/CD, serves **GitHub Pages**, and publishes **GitHub Releases** (`v1.0.0`).
- **Standard Feature Branch Workflow**:
  ```powershell
  git checkout -b feat/new-filter       # 1. Create isolated branch
  # ... edit code & run pytest / vitest / eslint ...
  git status                            # 2. Verify no secrets (.env, *.jks) or binaries (dist/)
  git add backend/ Project/             # 3. Stage changes
  git commit -m "feat: add new filter"  # 4. Save checkpoint
  git push -u origin feat/new-filter    # 5. Push to GitHub for review & merge
  ```

## K. API Inspection & Testing Tools (Swagger UI, OpenAPI, PowerShell & Pytest)
- **FastAPI Swagger UI (`/docs`) & ReDoc (`/redoc`)**: Automatically generated from FastAPI's **OpenAPI** schema when `APP_ENV=development` (`http://127.0.0.1:8000/docs`). Allows clicking **Try it out** to test `POST /api/v1/auth/login`, copy the returned `access_token`, click **Authorize**, and test protected endpoints like `GET /api/v1/itineraries`.
- **PowerShell (`curl` / `Invoke-RestMethod`)**: Used in Windows Terminal to probe health (`curl http://127.0.0.1:8000/api/v1/health`) and Cloudflare Worker status (`curl https://ne-itinerary-api.edselrenz0.workers.dev/__status`).
- **Automated API Tests**: `backend/tests/` (FastAPI `TestClient` + Pytest) and `scripts/verify_acceptance_gate.py` (24-point end-to-end API gate).

## L. UI/UX Design & Diagramming Tools (Figma & Mermaid)
- **Figma (`Travel.fig`)**: Used to design mobile wireframes, mockups, color palette tokens (`#2563eb` Azure Blue, `#0f172a` Deep Slate, `#0d9488` Scenic Teal), `Inter` typography, and screen user flows before translating them into Ionic Angular (`Project/src/theme/variables.scss`) and Python Flet (`desktop_client/config/settings.py`).
- **Mermaid**: Text-based diagramming syntax embedded directly inside Markdown files (`docs/SYSTEM_ARCHITECTURE.md`, `system_discussion/02-System-Architecture.md`, `17-ERD-Explanation-and-Discussion.md`) to render flowcharts, sequence diagrams, and the 8-table Database ERD.

## M. Local Development & Containers (Docker Desktop & Docker Compose)
- **Docker Desktop** (running **Docker Engine** and **Docker Compose** on Windows) runs our local **PostgreSQL 16** database (`docker-compose.yml`) and can run the full production container stack (`docker-compose.prod.yml` + `backend/Dockerfile`) without polluting the Windows host with manual PostgreSQL installations.
- **Why Containers vs. Full VMs**: Containers share the host OS kernel and start in seconds using minimal RAM, whereas Virtual Machines emulate an entire guest operating system.

## N. Browser & Web Inspection Tools (Chromium / Playwright)
- **Chromium / Mobile Chrome (via Playwright & DevTools)**: Used to inspect the live Angular DOM, check Console errors, monitor API calls in the **Network** tab (verifying `Authorization: Bearer` headers and HTTP status codes), inspect `localStorage`/`IndexedDB` in the **Application** tab, and run automated Mobile Chrome (`Pixel 7`) end-to-end tests (`Project/e2e/app.spec.ts`).

## O. Hosting, Tunneling, and Edge Infrastructure
- **GitHub Pages**: Hosts the static production Web/PWA bundle (`Project/www/` → `https://edselrenz.github.io/Itinerary-App/`).
- **Cloudflare Workers + Cloudflare KV (`TUNNEL_KV`)**: Provides the permanent HTTPS API gateway (`https://ne-itinerary-api.edselrenz0.workers.dev/api/v1`) and 24-hour offline edge cache (`cloudflare-worker/worker.js`, deployed via `npx wrangler deploy`).
- **Cloudflare Quick Tunnel (`cloudflared`) & `ngrok`**: Secure outbound tunnels launched by `scripts/start_server.ps1` / `scripts/run_daemon.py` exposing local Uvicorn (`127.0.0.1:8000`) to the Cloudflare Worker with automatic primary → secondary failover.

## P. AI Development Platforms Used (Google Antigravity & Gemini)
- **Google Antigravity (inside VS Code)**: An **AI Coding Agent** environment with direct file editing, codebase search, terminal execution, and multi-step planning/verification tools. Used for architecture analysis, feature implementation across Web/Desktop/Backend, bug remediation, packaging scripts, and documentation generation.
- **Gemini**: Google's multimodal **Large Language Model (LLM)** family, used in this project specifically for **QA, QC, and testing review** (auditing parity plans, verifying acceptance checklists, and reviewing UI/UX consistency).

## Q. Project Directory of Official Websites and Online Resources

| Website / Service | Official URL | Category | Free / Paid | Practical Example of When Used in This Project |
|---|---|---|---|---|
| **GitHub** | `https://github.com` | Code Hosting & CI/CD | Free (public repos) / Paid tiers | Hosting `Edselrenz/Itinerary-App`, running GitHub Actions (`deploy.yml`, `release-builds.yml`), and serving GitHub Pages. |
| **Angular Official Docs** | `https://angular.dev` | Official Documentation | Free | Verifying Angular 22 `provideZonelessChangeDetection()`, standalone routing, and `--no-service-worker` CLI flags. |
| **Ionic Framework Docs** | `https://ionicframework.com/docs` | Official Documentation | Free | Configuring Ionic 9 `<ion-tabs>`, `<ion-modal>`, `<ion-refresher>`, and CSS variables. |
| **Capacitor Official Docs** | `https://capacitorjs.com/docs` | Official Documentation | Free | Configuring `capacitor.config.ts`, `npx cap sync android`, and native Geolocation/StatusBar plugins. |
| **FastAPI Official Docs** | `https://fastapi.tiangolo.com` | Official Documentation | Free | Designing `/api/v1` routers, `Depends(get_db)`, Pydantic v2 schemas, and OpenAPI `/docs`. |
| **SQLAlchemy & Alembic Docs** | `https://docs.sqlalchemy.org` | Official Documentation | Free | Defining SQLAlchemy 2.0 `Mapped[...]` ORM models, `selectinload`, and Alembic migrations `0001`–`0005`. |
| **Flet Official Docs** | `https://flet.dev/docs` | Official Documentation | Free | Building Python Flet 1.1.2 desktop views, `ft.Stack` overlays, and `flet_desktop` packaging. |
| **PostgreSQL & SQLite Docs** | `https://www.postgresql.org/docs` & `https://www.sqlite.org/docs.html` | Official Documentation | Free | Verifying `JSONB` vs `JSON`, `pg_dump`/`psql`, and composite B-Tree indexes. |
| **Cloudflare Workers Docs** | `https://developers.cloudflare.com/workers` | Cloud / Edge Platform | Free tier / Paid | Writing `cloudflare-worker/worker.js`, `TUNNEL_KV` bindings, and `wrangler` deployment. |
| **OpenStreetMap / Overpass / OSRM** | `https://wiki.openstreetmap.org` & `https://project-osrm.org` | Mapping & GIS Services | Free (Open Data) | Fetching 2,673 Nueva Ecija POIs (`fetch_osm_places.py`), loading raster tiles, and computing free road polylines. |
| **Google Maps Platform Docs** | `https://developers.google.com/maps` | External GIS API (Optional) | Pay-as-you-go (Free tier credit) | Integrating optional Google Places API (New) FieldMasks and Google Routes API v2. |
| **npmjs.com & PyPI** | `https://www.npmjs.com` & `https://pypi.org` | Package Registries | Free | Downloading all packages listed in `Project/package.json` and `requirements.txt`. |
| **Playwright & Vitest Docs** | `https://playwright.dev` & `https://vitest.dev` | Testing Documentation | Free | Configuring Mobile Chrome (`Pixel 7`) E2E tests and 348 Angular unit tests. |
| **OWASP** | `https://owasp.org` | Security Resource | Free | Guiding BOLA/IDOR enforcement, Argon2id hashing, and rate-limiting defenses. |
| **Figma** | `https://www.figma.com` | UI/UX Design Platform | Free tier / Paid | Creating and inspecting `Travel.fig` UI specifications. |
| **DBeaver** | `https://dbeaver.io` | Database Client | Free (Community) / Paid | Visually inspecting PostgreSQL 16 and SQLite tables during development. |
| **Docker** | `https://docs.docker.com` | Containerization | Free (Personal) / Paid | Running `docker-compose.yml` (`postgres:16-alpine`) and building `backend/Dockerfile`. |

## R. Actual Project Technology and Development Environment Inventory

| Category | Name | Status | Role & Project Usage | Evidence |
|---|---|---|---|---|
| **Code Editor** | Visual Studio Code | **Confirmed** | Primary editor for TypeScript, Python, SCSS, HTML, and Markdown | `.vscode/settings.json`, `.vscode/extensions.json`, user confirmation |
| **AI Coding Agent** | Google Antigravity (inside VS Code) | **Confirmed** | Agentic coding, debugging, refactoring, builds, and documentation | User confirmation & session workflows |
| **AI QA/QC Assistant** | Gemini | **Confirmed** | QA, QC, parity audits, and testing verification | User confirmation |
| **Languages** | Python 3.12+, TypeScript ~6.0, JavaScript, HTML, SCSS, SQL, PowerShell | **Confirmed** | Full-stack web, mobile, desktop, edge proxy, and scripts | `backend/`, `Project/`, `desktop_client/`, `cloudflare-worker/`, `scripts/` |
| **Frontend Frameworks** | Angular 22.2.3 + Ionic 9 + Leaflet 1.9.4 + RxJS 7.8 | **Confirmed** | Web/PWA & Android UI, mapping, state management | `Project/package.json`, `Project/src/` |
| **Mobile Wrapper** | Capacitor 8.6.0 + Gradle 8.13 + JDK 21 + Android SDK | **Confirmed** | Compiles `Project/www/` into `TripMoTripKo-debug/release.apk` | `Project/capacitor.config.ts`, `Project/android/`, `scripts/build_android_apk.ps1` |
| **Desktop Framework** | Python Flet 1.1.2+ + `flet-map` + PyInstaller + Inno Setup 6 | **Confirmed** | Windows Desktop GUI (`NuevaEcijaTravel_Setup_v1.0.0.exe`) | `desktop_client/requirements.txt`, `scripts/build_standalone_exe.py`, `installer/NuevaEcijaTravel.iss` |
| **Backend Framework** | FastAPI 0.115+ + Uvicorn + SQLAlchemy 2.0 + Alembic + Pydantic v2 + SlowAPI | **Confirmed** | 27 REST API endpoints, ORM, migrations (`0001`–`0005`), rate limiting | `backend/requirements.txt`, `backend/app/` |
| **Database Systems** | PostgreSQL 16 (`postgres:16-alpine`) & SQLite 3 (`nueva_ecija_travel.db`) | **Confirmed** | Primary relational DB with 2-second automatic SQLite fallback | `docker-compose.yml`, `backend/app/core/database.py` |
| **Database Clients** | DBeaver & `scripts/db_query.py` (`sqlite3`/`psql`) | **Confirmed** | GUI & CLI database inspection and querying | `scripts/db_query.py`, user confirmation |
| **API Testing Tools** | FastAPI Swagger UI (`/docs`), PowerShell (`curl`), Pytest `TestClient` | **Confirmed** | Interactive and automated REST API verification | `backend/app/main.py`, `backend/tests/`, user confirmation |
| **UI/UX & Diagramming** | Figma (`Travel.fig`) & Mermaid | **Confirmed** | UI design source and Markdown architecture/ERD diagrams | `Travel.fig`, `docs/SYSTEM_ARCHITECTURE.md`, `system_discussion/` |
| **Containers & Terminal** | Docker Desktop (Compose v2) & Windows Terminal / PowerShell | **Confirmed** | Local PostgreSQL container & running `scripts/` + `scratch/` | `docker-compose.yml`, `scripts/*.ps1`, `*.bat`, user confirmation |
| **Testing & Linting** | Pytest (140 tests), Vitest (348 tests), Playwright (E2E), ESLint, Prettier, Ruff, Mypy | **Confirmed** | Automated quality gates (**488 unit/integration tests passing**) | `Project/vitest.config.mts`, `playwright.config.ts`, `backend/tests/`, `desktop_client/tests/` |
| **Hosting, Proxy & CI/CD** | GitHub Pages, GitHub Actions, Cloudflare Workers (`TUNNEL_KV`), `cloudflared`, `ngrok` | **Confirmed** | Live PWA hosting, automated builds/releases, dynamic tunnel proxy | `.github/workflows/`, `cloudflare-worker/worker.js`, `scripts/start_server.ps1` |
| **External GIS APIs** | OSM Overpass, OSRM, OSM Tiles (Confirmed); Google Places/Routes & Google OAuth (Referenced/Optional) | **Confirmed / Optional** | 2,673 POIs, map tiles, routing; optional paid Google enrichment | `backend/app/services/google_maps_service.py`, `osm-overpass.service.ts` |

## S. Practical Example: How All Tools Fit Together in Trip Mo, Trip Ko

### Diagram 8: Developer Tools and Websites Workflow

```mermaid
flowchart LR
    Design["1. Figma (Travel.fig)\n& Mermaid Diagrams"] --> Code["2. VS Code +\nGoogle Antigravity Agent"]
    Code --> Term["3. Windows Terminal\n& scripts/ + scratch/"]
    Term --> DB["4. Docker Desktop\n(PostgreSQL 16)"]
    DB <--> DBeaver["5. DBeaver &\nscripts/db_query.py\n(DB Clients)"]
    Term --> API["6. FastAPI (:8000)\n& Swagger UI (/docs)"]
    Term --> QA["7. Pytest, Vitest,\nPlaywright & Gemini QA/QC"]
    Code --> Git["8. Git & GitHub\n(Actions CI/CD)"]
    Git --> Deploy["9. GitHub Pages (PWA)\nCloudflare Worker\nAndroid APK & Setup.exe"]
```

*Why tools are not substitutes for one another*: **Figma** designs visuals; **VS Code + Google Antigravity** writes and refactors the code; **Docker Desktop** runs the **PostgreSQL 16** database server; **DBeaver** and **`db_query.py`** are *clients* that inspect PostgreSQL (they do not store the data themselves); **Swagger UI** tests API endpoints interactively; **Gemini + Pytest/Vitest/Playwright** verify quality; and **GitHub Actions + Cloudflare Workers** deliver the finished apps to travelers.

---

# III. Frontend Design

## A. Understanding the Frontend
The **frontend** is everything the traveler sees, taps, clicks, and scrolls — the buttons, search bars, interactive map pins, day timelines, and dark/light themes.
- **User Interface (UI)**: The visual layout, colors, icons, and controls.
- **User Experience (UX)**: How smooth, honest, and frustration-free the journey feels (for example, letting travelers plan in Guest Mode without forcing registration, warning before discarding unsaved edits, and staying usable offline).

### Diagram 1: General Web Application Architecture (Trip Mo, Trip Ko)

```mermaid
flowchart LR
    User(["Traveler"]) --> FE["Frontend\n(Ionic Angular 22 PWA\nor Desktop Flet App)"]
    FE -->|HTTPS JSON| Edge["Edge Proxy\n(Cloudflare Worker\n+ TUNNEL_KV)"]
    Edge -->|Tunnel| BE["Backend API\n(FastAPI :8000)"]
    BE -->|SQLAlchemy ORM| DB[("Database\n(PostgreSQL 16\n/ SQLite 3)")]
    BE -.->|Optional / Fallback| Ext["External GIS APIs\n(Google Places/Routes,\nOSRM, Overpass)"]
```

## B. Frontend Fundamentals (With Project Examples)
- **Components & Pages**: Reusable building blocks (`PlaceDetailSheetComponent`, `ItineraryRouteMapComponent`) composed into full screens (`HomePage`, `MapPage`, `SuggestedWizardPage`).
- **Routing & Navigation**: Maps URL paths (`/#/tabs/home`, `/#/tabs/map`, `/#/itinerary/:id`) to lazy-loaded screens (`Project/src/app/app.routes.ts`), protected by `pendingChangesGuard` so unsaved edits aren't lost.
- **Forms & Validation**: Angular Reactive Forms (`FormGroup`, `Validators.required`, `Validators.minLength(8)`) validate signup/login inputs before sending requests.
- **State Management & Data Binding**: Services expose RxJS `BehaviorSubject` observables (`AuthService.currentUser$`, `ConnectivityService.isHostOffline$`) so all screens stay synchronized automatically.

## C. UI/UX Design Principles (Figma `Travel.fig` to Code)
1. **Design Tokens**: Extracted from `Travel.fig` into CSS custom properties in `Project/src/theme/variables.scss` and Python constants in `desktop_client/config/settings.py`:
   - Primary Azure Blue (`#2563eb` / `#0084ff`), Deep Slate (`#0f172a`), Scenic Teal (`#0d9488`), Light Surface (`#f8fafc`), Dark Surface (`#0b0f19`).
2. **Visual Hierarchy & Honest UX**: Clear 4-tab bottom navigation (`Home`, `Map`, `Saved`, `Profile`), honest cost ranges (displaying *"Fee not listed"* instead of fake `₱0`), and non-blocking offline banners.
3. **Cross-Platform Parity**: The Desktop `WelcomeView` (`desktop_client/views/welcome_view.py`) was explicitly aligned with the Web App's boxless layout and full-width seamless mirrored cityscape (`welcome_hero_buildings_wide.png`, `1848 × 336`, verified by `TC-40`).

## D. Frontend Architecture (`Project/src/app/`)
```text
Project/src/app/
├── core/
│   ├── data/          # commute-guide.data.ts, offline-places.data.ts
│   ├── guards/        # pending-changes.guard.ts (unsaved edit protection)
│   ├── interceptors/  # auth.interceptor.ts (Bearer JWT + 401 refresh queue)
│   ├── models/        # TypeScript interfaces (auth, place, itinerary)
│   ├── services/      # 10 singleton services (Auth, Place, Itinerary, Connectivity, etc.)
│   └── utils/         # date.utils.ts, polyline.util.ts, itinerary-export.util.ts
├── features/          # Feature pages: auth/ (welcome, login, signup, guest) & itinerary/
├── shared/components/ # Reusable widgets: destination-autocomplete, itinerary-route-map, place-detail-sheet
└── tabs/              # Persistent 4-tab shell: home/, map/, history/, profile/
```

## E. Frontend-to-Backend Communication

### Diagram 2: Web Application Request Lifecycle (Searching Places)

```mermaid
sequenceDiagram
    autonumber
    participant U as Traveler
    participant UI as HomePage / MapPage (Angular)
    participant Int as authInterceptor (HttpClient)
    participant Edge as Cloudflare Worker
    participant API as FastAPI (/api/v1/places)
    participant DB as PostgreSQL 16 / SQLite 3

    U->>UI: Types "Bongabon" & taps "Cafe" filter
    UI->>Int: GET /api/v1/places?q=Bongabon&categories=cafe
    Int->>Edge: Attaches Bearer JWT + ngrok-skip-browser-warning
    Edge->>API: Forwards via active tunnel (or returns 24h KV cache)
    API->>DB: Parameterized SQLAlchemy query (escaped ILIKE + BBox index)
    DB-->>API: Matching Place rows
    API-->>Edge: 200 OK PaginatedPlacesOut JSON
    Edge-->>Int: 200 OK JSON (CORS headers attached)
    Int-->>UI: Emits Place[] observable -> cdr.detectChanges()
    UI-->>U: Renders Cafe cards & Leaflet map markers
```

## F. Frontend Development Applications & Websites Used
- **Confirmed in This Project**: **Visual Studio Code** (with Angular Language Service, ESLint, and Prettier extensions), **Google Antigravity** (AI coding agent), **Figma** (`Travel.fig`), **Chromium / Playwright** (Mobile Chrome Pixel 7 E2E testing & DevTools), **Vitest** (`348` unit tests), and official docs (`angular.dev`, `ionicframework.com`, `capacitorjs.com`, `flet.dev`).

## G. Actual Project Frontend Deep Dive (`Project/` & `desktop_client/`)
Below is a simplified excerpt of how `Project/src/app/core/interceptors/auth.interceptor.ts` automatically attaches login tokens without forcing every page to write auth code:

```typescript
// File: Project/src/app/core/interceptors/auth.interceptor.ts (Simplified Educational Excerpt)
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const tokenStorage = inject(SecureTokenStorageService);
  const connectivity = inject(ConnectivityService);

  // Only attach the secret Bearer token to requests going to OUR trusted backend API
  const isBackendRequest = req.url.startsWith(connectivity.activeApiBaseUrl);
  const token = tokenStorage.getAccessToken();

  const authReq = isBackendRequest && token
    ? req.clone({ setHeaders: { Authorization: `Bearer ${token}`, 'ngrok-skip-browser-warning': 'true' } })
    : req;

  return next(authReq); // On HTTP 401, queues concurrent calls behind one /auth/refresh request
};
```

- **What this accomplishes**: Centralizes security (never leaks our JWT to external OpenStreetMap URLs), bypasses free `ngrok` HTML warning pages automatically, and seamlessly refreshes expired 30-minute access tokens.
- **Desktop Parity (`desktop_client/`)**: Mirrors the exact same architecture in Python (`desktop_client/core/api_client.py` with `asyncio.Lock` refresh gating, 11 Flet views in `desktop_client/views/`, 1,618-line `SlippyMapCanvas`, and `%LOCALAPPDATA%` `.write_probe` storage fallback verified by `119` Pytest tests).

---

# IV. Back End

## A. Understanding the Backend
If the frontend is the dining room where travelers browse menus and place orders, the **backend** (`backend/`) is the **secured kitchen** behind the counter:
- It enforces **business logic** (for example, preventing trips longer than 14 days, scoring destinations with Bayesian ratings, and ordering stops with 2-Opt TSP).
- It protects **private user data** (hashing passwords with Argon2id, verifying JWT signatures, and ensuring User A can never view or delete User B's itineraries).
- It hides **secret API keys** (keeping `GOOGLE_MAPS_API_KEY` and `JWT_SECRET_KEY` strictly on the server, never inside the browser or mobile APK).

## B. Backend Architecture (`backend/app/`)
The FastAPI backend uses a clean **Layered Modular Architecture**:
- **Entry Point & Middleware (`backend/app/main.py`)**: Initializes FastAPI, `SlowAPIMiddleware` (rate limiting), `CORSMiddleware`, `/api/v1/health`, and mounts routers.
- **Core Configuration (`backend/app/core/`)**: `config.py` (Pydantic `BaseSettings` + production JWT validator), `database.py` (SQLAlchemy engine + 2-second PostgreSQL → SQLite fallback + `get_db()`), `limiter.py` (loopback-aware `CF-Connecting-IP` rate limiter).
- **Routes / Controllers (`backend/app/api/v1/`)**: Thin HTTP handlers (`auth.py`, `places.py`, `itineraries.py`) that validate inputs, check BOLA ownership, invoke services/algorithms, and return typed responses.
- **Schemas / DTOs (`backend/app/schemas/`)**: Pydantic v2 validation contracts (`auth.py`, `place.py`, `itinerary.py`).
- **Services & Algorithms (`backend/app/services/`, `backend/app/algorithms/`)**: `auth_service.py` (Argon2id + PyJWT), `google_maps_service.py` (Places v1, Routes v2, OSRM, Haversine, `GeospatialCache`), and `itinerary_generator.py`.
- **ORM Models (`backend/app/models/entities.py`)**: 8 SQLAlchemy 2.0 tables (`109` columns).

## C. APIs and Communication
All 27 backend endpoints live under `/api/v1` using **REST over HTTP/HTTPS with JSON**:
- `GET /api/v1/health` — Server liveness check.
- `/api/v1/auth/*` (7 routes) — Register (`201`), Login (`200`), Refresh (`200`), Profile `GET/PATCH /me`, Google OAuth (`200`), Apple OAuth (`501`).
- `/api/v1/municipalities` & `/api/v1/places/*` (6 routes) — Paginated POI search, bounding-box filter, live discovery, and regex-validated photo proxy.
- `/api/v1/itineraries/*` (13 routes) — Deterministic `/suggest`, BOLA-protected CRUD, stop reorder, stateless `/compute-day-route`, and persistent `/{id}/days/{day_id}/compute-route`.

## D. Database Integration
The backend communicates with **PostgreSQL 16** (or **SQLite 3** fallback) through **SQLAlchemy 2.0 ORM** and **Alembic** migrations (`0001`–`0005`):
- **CRUD Operations**: Create (`db.add()` + `db.commit()`), Read (`db.scalars(select(...))` with `selectinload` to prevent $N+1$ queries), Update (mutate ORM attributes + `db.commit()`), Delete (`db.delete()` triggering `ON DELETE CASCADE` on days/items and `ON DELETE SET NULL` on catalog places).
- **Inspecting with DBeaver & `db_query.py`**: Developers open **DBeaver** or run `python scripts/db_query.py --tables` to verify rows created by FastAPI without altering application code.

## E. Authentication and Authorization
- **Authentication (Who are you?)**: `POST /api/v1/auth/login` verifies the user's password against the Argon2id hash in `users.password_hash` and issues a **30-minute HS256 JWT `access_token`** + **7-day `refresh_token`**.
- **Authorization (What can you touch?)**: Protected endpoints inject `current_user: User = Depends(get_current_user)` and enforce **Broken Object Level Authorization (BOLA)**:

```python
# File: backend/app/api/v1/itineraries.py (Simplified Educational Excerpt)
@router.get("/{itinerary_id}", response_model=ItineraryOut)
def get_itinerary(
    itinerary_id: uuid.UUID,
    current_user: User = Depends(get_current_user),  # 1. Verifies JWT Bearer token
    db: Session = Depends(get_db),                   # 2. Opens scoped SQLAlchemy session
) -> ItineraryOut:
    # 3. Enforces BOLA: queries ONLY itineraries owned by current_user.id
    itinerary = db.scalar(get_eager_itinerary_stmt(itinerary_id, current_user.id))
    if not itinerary:
        raise HTTPException(status_code=404, detail="Itinerary not found")
    return serialize_itinerary(itinerary)
```

## F. Backend Architecture Pattern Used
Trip Mo, Trip Ko uses a **Layered Modular Monolith** inside `backend/` paired with an **Edge Reverse Proxy** (`cloudflare-worker/worker.js`). Keeping auth, places, routing, and itinerary generation in one well-structured FastAPI service avoids distributed-system complexity while maintaining strict module separation and zero-latency SQL transactions.

## G. Backend Development & API Tools Used
- **VS Code + Google Antigravity**: Authoring and refactoring Python 3.12 code.
- **FastAPI Swagger UI (`/docs`)**: Interactive OpenAPI browser testing in `development` mode.
- **DBeaver & `scripts/db_query.py`**: Inspecting PostgreSQL 16 and SQLite 3 schemas and rows.
- **Windows Terminal / PowerShell (`curl`, `pytest`, `alembic`)**: Running Uvicorn, migrations, `scripts/verify_acceptance_gate.py`, and the 21 backend Pytest tests.

## H. Actual Project Backend Deep Dive: End-to-End Representative Journey
When a traveler taps **"Find Itinerary"** in the Suggested Wizard (`Project/` or `desktop_client/`):
1. Client sends `POST /api/v1/itineraries/suggest` with `{"destination": "Bongabon", "start_date": "2026-12-05", "end_date": "2026-12-06", "daily_budget": 2500, "preferences": ["nature", "food"]}`.
2. **Cloudflare Worker** forwards the request to Uvicorn `:8000`; **SlowAPI** checks IP rate limits; **Pydantic v2** validates `SuggestedItineraryRequest`.
3. **`itinerary_generator.py`** resolves Bongabon's coordinates from `municipalities`, runs a `25 km + 10 km` SQL bounding-box pre-filter on `places`, scores candidates (Bayesian rating, preference match, opening-hours gate, budget fit, mountain/lodging guards), orders stops with **2-Opt TSP**, and computes road polylines via **`google_maps_service.py`** (Google Routes v2 → OSRM → Haversine fallback, cached 14 days in `geospatial_cache`).
4. FastAPI serializes `ItineraryOut` as JSON and returns `200 OK` back through the Cloudflare Worker to render the day-by-day timeline and route map.

---

# V. Servers and Deployment

## A. Understanding Servers & Client-Server Architecture
A **server** is simply a computer program listening on a network port waiting to answer requests from **clients**.
- **Development Server**: Runs locally on your laptop with auto-reload (`uvicorn app.main:app --reload`, `ng serve`) and Swagger `/docs` enabled.
- **Production Environment**: Hardened configuration (`APP_ENV=production`) where `/docs` is disabled, strong `JWT_SECRET_KEY` (≥32 chars) is enforced, and optimized static bundles (`Project/www/`) are served over HTTPS.

### Diagram 3: Native & Hybrid Application Architecture (Shared Backend)

```mermaid
flowchart TB
    subgraph Devices["Client Code Running on User Devices"]
        Phone["Android Phone\nTripMoTripKo-release.apk\n(Capacitor WebView + GPS + Keystore)"]
        PC["Windows PC\nNuevaEcijaTravel.exe\n(Python Flet + SlippyMapCanvas + %LOCALAPPDATA%)"]
        Browser["Web Browser\nGitHub Pages PWA\n(Angular 22 + Service Worker + IndexedDB)"]
    end

    subgraph CloudEdge["Edge & Tunnel Bridge"]
        CFW["Cloudflare Worker\n(https://ne-itinerary-api.edselrenz0.workers.dev)\n+ TUNNEL_KV (24h Edge Cache)"]
        Tunnels["cloudflared (Primary) / ngrok (Failover)"]
    end

    subgraph ServerHost["Backend Server & Database"]
        API["FastAPI + Uvicorn (:8000)"]
        DB[("PostgreSQL 16 (Docker :5432)\nor SQLite 3 (nueva_ecija_travel.db)")]
    end

    Phone & PC & Browser -->|HTTPS JSON| CFW
    PC -.->|Local Dev HTTP| API
    CFW --> Tunnels --> API --> DB
```

*Beginner Explanation*: Notice the clear boundary! Everything inside the top box runs **directly on the traveler's phone or PC** (and stays usable offline via bundled `osm_places.json` and local storage). Everything in the bottom box runs on the **server host** so all three platforms share one central user database.

## B. Server Types Used in This System
- **Static File Host (`GitHub Pages`)**: Serves the compiled Angular PWA (`Project/www/`) over HTTPS.
- **Edge Reverse Proxy (`Cloudflare Worker`)**: Routes API traffic globally, attaches CORS headers, fails over between tunnels, and caches read responses for 24 hours in `TUNNEL_KV`.
- **Application Server (`Uvicorn` ASGI on `:8000`)**: Executes Python FastAPI business logic.
- **Database Server (`PostgreSQL 16` container on `127.0.0.1:5432`)**: Stores relational data inside Docker.

## C. Hosting, Networking, Reverse Proxies & Tunneling
When hosting the FastAPI backend on a local Windows host machine (`start_server.bat` → `scripts/start_server.ps1`), home routers block incoming internet traffic and free tunnel URLs change on every restart. This project solves that with a **3-piece networking bridge**:
1. **`cloudflared`** opens a primary encrypted tunnel (`*.trycloudflare.com`) to `127.0.0.1:8000`.
2. **`ngrok`** opens a secondary failover tunnel (`*.ngrok-free.dev`) to `127.0.0.1:8000`.
3. **`scripts/start_server.ps1` / `scripts/run_daemon.py`** POSTs both URLs to `POST /__sync_tunnel` on the **Cloudflare Worker**, which saves them in `TUNNEL_KV` so all clients permanently connect to `https://ne-itinerary-api.edselrenz0.workers.dev/api/v1`.

## D. Platforms Used (GitHub Pages, Cloudflare Workers & Docker)
- **GitHub Pages**: Free static HTTPS hosting for the Angular Web/PWA client (`https://edselrenz.github.io/Itinerary-App/`). Cannot run Python backends or PostgreSQL.
- **Cloudflare Workers + KV**: Serverless JavaScript edge proxy (`cloudflare-worker/worker.js`) deployed via `npx wrangler deploy`. Handles HTTPS termination, CORS, tunnel failover, and 24-hour KV caching.
- **Docker (`backend/Dockerfile` & `docker-compose.prod.yml`)**: Packages the FastAPI backend (multi-stage `python:3.12-slim`) and PostgreSQL 16 into portable containers ready for any container host.

## E. End-to-End Deployment Workflow
1. Write code & verify locally (`pytest`, `npm run lint`, `npm run test:unit`).
2. Configure secrets in `.env` (locally) or GitHub Repository Secrets / `wrangler secret put` (never commit secrets).
3. Run database migrations (`alembic upgrade head`) and take a pre-release backup (`scripts/db_backup_restore.py backup`).
4. Push to `main` → `.github/workflows/deploy.yml` runs 21 Backend + 348 Web tests, builds `Project/www/` with `--base-href /Itinerary-App/`, adds `.nojekyll` and `404.html`, and deploys to GitHub Pages.
5. Tag release (`v1.0.0`) → `.github/workflows/release-builds.yml` builds Android APKs and Windows Desktop installers and publishes `SHA256SUMS.txt` on GitHub Releases.

## F. Native Application Distribution (Android APK & Windows Setup.exe)
Deploying a website updates instantly for everyone when GitHub Pages refreshes, whereas native/hybrid apps must be **compiled, signed, packaged, and installed** on devices:
- **Android APK (`scripts/build_android_apk.ps1`)**: Runs `npx ng build --configuration production --no-service-worker` → `npx cap sync android` → Gradle 8.13 (`assembleDebug` / `assembleRelease` with JDK 21 and RSA-2048 `.jks` signing, verified via `apksigner` v1/v2/v3). Produces `TripMoTripKo-release.apk` (`29.72 MB`) and `TripMoTripKo-debug.apk` (`30.88 MB`).
- **Windows Desktop Installer (`scripts/build_desktop_installer.ps1`)**: Runs `scripts/build_standalone_exe.py` (stages PyInstaller + Flet engine + `icons.json` in `build_temp/dist_stage` with NTFS `.old` hot-swap) → Inno Setup 6 (`ISCC.exe installer/NuevaEcijaTravel.iss`, LZMA2/ultra64, `PrivilegesRequired=lowest`) → `NuevaEcijaTravel_Setup_v1.0.0.exe` (`156.58 MB`) + Python `zipfile` `NuevaEcijaTravel_Portable_Installer_v1.0.0.zip` (`232.64 MB`).

## G. CI/CD Automation (GitHub Actions)
- **`.github/workflows/deploy.yml`**: Runs on every push to `main` — executes Backend Pytest (`21` tests) + Web Vitest (`348` tests) → builds PWA → deploys to GitHub Pages.
- **`.github/workflows/release-builds.yml`**: Runs on `v*` version tags — builds Android Debug & Signed Release APKs (using encrypted GitHub Secrets for keystore credentials), builds Windows `Setup.exe` & Portable `.zip`, generates `SHA256SUMS.txt`, and publishes a GitHub Release.

## H. Container & Local Server Tools Used
- **Docker Desktop + Docker Compose (`docker-compose.yml`, `docker-compose.prod.yml`)**: Runs PostgreSQL 16 locally (`docker compose up -d`) and defines the containerized production stack.
- **Windows Launchers (`start_server.bat`, `stop_server.bat`, `run_desktop_app.bat`, `Run_NuevaEcijaTravel_EXE.bat`)**: One-click wrappers around PowerShell and Python scripts in `scripts/`.

## I. Actual Project Infrastructure Audit
- **Verified & Active**: GitHub Pages (Web/PWA), GitHub Actions (CI/CD + Releases), Cloudflare Worker + `TUNNEL_KV`, `cloudflared` + `ngrok` dual tunnels, Docker PostgreSQL 16 + automatic SQLite 3 fallback, Inno Setup 6 Windows Installer, and Gradle 8.13 Android APK signing.
- **Not Yet Provisioned (Clearly Separated)**: 24/7 managed cloud backend hosting and managed cloud PostgreSQL (the current pilot uses a tunneled host workstation; `backend/Dockerfile` and `docker-compose.prod.yml` are ready when cloud hosting is provisioned).

---

# VI. Security

## A. Security Fundamentals
Every security control in Trip Mo, Trip Ko maps to the **CIA Triad** plus **Defense in Depth** (multiple independent layers of protection) and **Least Privilege** (each user and component gets only the minimum access required):
- **Confidentiality**: Argon2id password hashing, HTTPS/TLS encryption in transit, Android Keystore token storage, and server-side `GOOGLE_MAPS_API_KEY` proxying.
- **Integrity**: HS256 JWT cryptographic signatures, BOLA ownership checks, RSA-2048 Android APK signing, and SHA-256 release checksums.
- **Availability**: SlowAPI rate limiting, dual-tunnel failover (`cloudflared` → `ngrok`), 24h Cloudflare KV edge cache, and offline client bundles.

## B. Application Security Controls
- **Input Validation**: Pydantic v2 schemas (`backend/app/schemas/`) reject malformed payloads with `422 Unprocessable Entity`; Angular Reactive Forms validate inputs before submission.
- **Password Hashing**: `pwdlib[argon2]` (`Argon2id`) automatically salts and hashes passwords (`backend/app/services/auth_service.py`). Plaintext passwords are never stored.
- **Token Management**: Short-lived `30-minute` access tokens + `7-day` refresh tokens with strict `type` verification (`"access"` vs. `"refresh"`).
- **Rate Limiting**: `SlowAPIMiddleware` (`120/min` global, `30/min` register/login, `10/min` refresh, `5/min` Google OAuth) keyed by real client IP (`CF-Connecting-IP` trusted *only* on loopback sockets).

## C. Common Vulnerabilities & How This System Prevents Them

| Vulnerability | What It Is & How It Happens | How Trip Mo, Trip Ko Prevents It |
|---|---|---|
| **SQL Injection** | Attacker types SQL syntax (e.g., `' OR 1=1 --`) into a search box to hijack database queries. | SQLAlchemy 2.0 binds all inputs as parameterized statements; `escape_like()` in `backend/app/api/v1/places.py` escapes `\`, `%`, and `_` before `ILIKE`. |
| **Broken Access Control / BOLA (IDOR)** | User A guesses User B's itinerary UUID and tries to view, edit, or delete User B's trip. | Every itinerary endpoint enforces `where(Itinerary.id == id, Itinerary.user_id == current_user.id)` and returns `404 Not Found` on mismatch. |
| **User Enumeration** | Login page reveals whether an email exists vs. wrong password, allowing attackers to scrape accounts. | `authenticate_user()` always returns the same generic `401 "Invalid email or password"` message. |
| **Path Traversal / SSRF** | Attacker passes `../../` into `/api/v1/places/photos/{photo_name:path}` to manipulate the upstream Google API URL. | Strict regex validation (`^places/[A-Za-z0-9_-]+/photos/[A-Za-z0-9_-]+$`) in `places.py` rejects invalid paths with `400 Bad Request`; `isTrustedApiHostname()` restricts custom API URLs on the client. |
| **XSS & Token Exfiltration** | Malicious script reads tokens or sends them to an attacker's domain. | Angular auto-escapes template bindings; `authInterceptor` attaches `Authorization: Bearer` **only** to trusted API base URLs; Android stores tokens in hardware Keystore. |
| **Security Misconfiguration** | Production server boots with a weak default JWT secret or exposed Swagger `/docs`. | `Settings.validate_secrets()` aborts startup if `APP_ENV != "development"` and `JWT_SECRET_KEY` is blank, `< 32` chars, or a placeholder; `/docs` and `/redoc` are set to `None` outside `development`. |

## D. Database & Server Security
- Local Docker PostgreSQL binds strictly to `127.0.0.1:5432` (`docker-compose.yml`).
- Secrets (`.env`, `*.jks`, `keystore.properties`) are excluded via `.gitignore` and never committed.
- Backups are verified via `scripts/db_backup_restore.py` and tested in `backend/tests/test_backup_restore.py`.

## E. Mobile & Desktop Application Security
- **Android APK**: Tokens encrypted in hardware-backed Android Keystore via `capacitor-secure-storage-plugin` (`SecureTokenStorageService`); APK signed with RSA-2048 keystore (`apksigner` v1/v2/v3); `GOOGLE_MAPS_API_KEY` is never bundled into the APK.
- **Windows Desktop**: Installed without admin rights (`PrivilegesRequired=lowest`) into `%LOCALAPPDATA%\Programs\NuevaEcijaTravel`, with `.write_probe` isolating user storage in `%LOCALAPPDATA%\NuevaEcijaTravel\storage`.

## F. Secure Development & Verification Practices Used
- **Automated Security & Regression Tests**: `backend/tests/test_auth.py` (rate limits, Cloudflare IP spoofing protection, JWT secret validator, Google OAuth verification), `test_itineraries.py` (BOLA isolation), and `scripts/verify_acceptance_gate.py`.
- **Static Quality Checks**: `ESLint --max-warnings 0`, `tsc`, `Ruff`, and `Mypy`.
- **OWASP Reference**: Controls follow the **OWASP Top 10** and **OWASP API Security Top 10** (specifically API1:2023 BOLA and API4:2023 Unrestricted Resource Consumption).

## G. Actual Project Security Review

| Status | Findings (Verified Against Current `v1.0.0` Codebase) |
|---|---|
| **Verified Security Controls** | Argon2id password hashing; HS256 JWT type enforcement; production secret validator & `/docs` lockdown; strict BOLA ownership isolation; loopback-scoped SlowAPI rate limiting; SQLAlchemy parameterization + `escape_like()`; regex-validated Google photo proxy (`places.py`); Android Keystore token storage; `isTrustedApiHostname()` allowlist; CORS allowlisting. |
| **Known Remaining Weaknesses (Open Items)** | 1) Default fallback `ADMIN_SYNC_KEY` in `scripts/run_daemon.py` and `cloudflare-worker/wrangler.toml` (rotate via `wrangler secret put` before public hosting).<br>2) `docker-compose.prod.yml` exposes port `5432` and uses fallback password defaults (tighten before cloud deployment).<br>3) Plaintext `session.json` on Desktop and `localStorage` on Web (OS keyring / CSP recommended). |
| **Missing Controls (Honest Disclosure)** | No server-side JWT revocation (`token_version`) on logout/password change; no backend email-verified Forgot Password flow (currently UI-simulated); no RBAC/admin panel; no `avatar_url` size/MIME cap. |

---

# VII. AI, Agents, and Workflow

## A. Understanding AI in Software Development
Modern developers use two distinct classes of AI tools — and understanding the difference is essential:
1. **AI Chatbot / LLM Reviewer (e.g., Gemini)**: You share text, code snippets, screenshots, or QA plans and receive analysis, test cases, and feedback. It does *not* directly modify your disk.
2. **AI Coding Agent (e.g., Google Antigravity inside VS Code)**: An LLM connected to **tools** (`read_file`, `edit_file`, `write_file`, `run_command`) that can inspect your real repository, plan multi-file changes, edit code, run `pytest`/`vitest`, inspect errors, and verify fixes in an **agentic workflow** while you remain the **Human-in-the-Loop** supervisor.

## B. AI Tools Used in This Project (Google Antigravity & Gemini)

| Tool | Category | How Used in Trip Mo, Trip Ko | Strengths & Limitations |
|---|---|---|---|
| **Google Antigravity (inside VS Code)** | AI Coding Agent & Agentic IDE Integration | Reads repository files, implements features across Angular/Flet/FastAPI, fixes UI/packaging bugs (`TC-35`–`TC-40`, PyInstaller `icons.json` hot-swap), runs automated tests, and generates documentation. | Executes real multi-file edits and verifies via terminal tests; still requires clear prompts, Git checkpoints, and human review of business/security decisions. |
| **Gemini** | Multimodal Large Language Model (LLM) | Used specifically for **QA, QC, and testing** — reviewing parity specifications, validating test plans, and cross-checking visual/UX consistency against Figma designs. | Strong analytical & multimodal review across screenshots and plans; cannot directly edit files or run local commands without an agent harness. |

## C. How AI Agents Work

### Diagram 6: AI Agent Workflow (Google Antigravity in VS Code)

```mermaid
flowchart LR
    Task["1. Receive Task\n& Constraints"] --> Context["2. Inspect Repo\n(read_file / search)"]
    Context --> Plan["3. Create Plan\n& Ask Clarifications"]
    Plan --> Edit["4. Edit / Write Files\n(edit_file / write_file)"]
    Edit --> Test["5. Run Verification\n(pytest / vitest / lint)"]
    Test -->|Error Found| Debug["6. Diagnose Traceback\n& Fix Root Cause"]
    Debug --> Edit
    Test -->|All Checks Pass| Report["7. Report Verified Work\n& File Links to Developer"]
```

*Beginner Explanation*: Notice the **feedback loop** between Step 5 and Step 6! An AI agent does not blindly guess and stop — it runs real commands (`pytest`, `npm run test:unit`, `npm run lint`), reads the actual terminal output, fixes any failures, and only reports completion once verification succeeds.

## D. Prompt Engineering for Software Development
A **weak prompt** says: *"Fix the desktop welcome screen."* (Vague — the AI has to guess what looks wrong.)
A **well-structured prompt** specifies:
- **Context & Files**: Point to exact files (`desktop_client/views/welcome_view.py`, screenshot attachment).
- **Clear Objective & Visual/Technical Constraints**: *"Follow how the webapp looks, do not put everything in a box, and mirror the background buildings horizontally so the edges fit cleanly across widescreen windows."*
- **Verification / Acceptance Criteria**: *"Add a regression test (`TC-40`) and verify all 119 desktop Pytest tests pass."*

## E. AI-Assisted Software Development Life Cycle (8 Stages)

### Diagram 5: Software Development Lifecycle (SDLC)

```mermaid
flowchart LR
    S1["1. Planning\n& Scope"] --> S2["2. Research &\nArchitecture"] --> S3["3. UI/UX Design\n(Figma)"] --> S4["4. Development\n(Code)"]
    S4 --> S5["5. Testing\n(QA & QC)"] --> S6["6. Documentation\n(Markdown/ERD)"] --> S7["7. Deployment\n(Pages/APK/EXE)"] --> S8["8. Maintenance\n& Security"]
    S8 -.->|Next Iteration| S1
```

| SDLC Stage | Developer Responsibility | AI Agent / Gemini Role | Tools & Artifacts Used in This Project | How Developer Verifies |
|---|---|---|---|---|
| **1. Planning** | Define Nueva Ecija scope, budget honesty rules, and user needs. | Structure requirements, acceptance criteria, and phase plans. | `docs/PROJECT_OVERVIEW.md`, `STACK_AND_AI_WORKFLOW_GUIDE_PROMPT.md` | Review scope & sign off before coding. |
| **2. Research & Architecture** | Approve 4-tier architecture, DB schema, and security boundaries. | Design schemas, Alembic migrations, and Mermaid/SVG architecture diagrams. | `docs/SYSTEM_ARCHITECTURE.md`, `17-ERD-Explanation-and-Discussion.md`, DBeaver | Audit diagrams against actual source files. |
| **3. UI/UX Design** | Create visual identity and screen layouts in Figma (`Travel.fig`). | Translate Figma tokens (`#2563eb`, `#0b0f19`) into SCSS and Flet palettes; review dark/light contrast. | Figma (`Travel.fig`), `variables.scss`, `desktop_client/config/settings.py` | Visual inspection on Mobile Chrome & Desktop window. |
| **4. Development** | Guide feature priorities and approve architectural trade-offs. | Implement Angular pages, Flet views, FastAPI endpoints, and packaging scripts. | VS Code + Google Antigravity, Python 3.12, Angular 22, SQLAlchemy 2.0 | `git diff` review & local execution. |
| **5. Testing (QA & QC)** | Define real-world traveler test scenarios and inspect live UX. | Write unit/regression tests (`TC-01`–`TC-40`) with Antigravity; audit QA/QC checklists with Gemini. | Pytest (140 tests), Vitest (348 tests), Playwright, `verify_acceptance_gate.py`, Gemini | Confirm 488/488 tests green + manual smoke test. |
| **6. Documentation** | Validate clarity for both technical and layman readers. | Audit codebase 1-to-1 and write/update technical + layman docs and PDFs. | `system_discussion/` (18 docs + HTML/PDF diagrams), `docs/` | Cross-check file links, counts, and schemas. |
| **7. Deployment** | Manage signing keystores, secrets, and release tags (`v1.0.0`). | Maintain GitHub Actions YAML, PyInstaller/Inno Setup scripts, and Gradle configs. | GitHub Actions, GitHub Pages, Wrangler, `build_android_apk.ps1`, `build_desktop_installer.ps1` | Verify SHA-256 checksums, `apksigner`, and live URLs. |
| **8. Maintenance** | Decide when to pay down technical debt and rotate secrets. | Diagnose bugs, clean up tech debt (e.g., migration `0005`, photo regex), and update logs. | `scripts/db_backup_restore.py`, `scripts/db_query.py`, `16-Technical-Debt-and-Roadmap.md` | Re-run regression suites after every fix. |

## F. Multi-Agent Development Workflow

### Diagram 7: Multi-Agent Workflow with Human Supervision

```mermaid
flowchart TB
    Human(["Human Developer\n(Approves Plans, Reviews Diffs, Owns Secrets)"])
    Coord["Coordinator Agent\n(Google Antigravity in VS Code)"]

    Human <-->|Goals & Approvals| Coord

    subgraph Roles["Specialized Workflow Roles (Single Agent or Subagents)"]
        direction LR
        Arch["Architect & DB\n(Schema, Migrations, ERD)"]
        FE["Frontend & Desktop\n(Angular 22 + Flet 1.1.2)"]
        BE["Backend & Security\n(FastAPI + BOLA + Auth)"]
        QA["QA & QC Reviewer\n(Gemini + Pytest/Vitest)"]
        Docs["Documentation\n(system_discussion/ + docs/)"]
    end

    Coord --> Arch & FE & BE & QA & Docs
    Arch & FE & BE & QA & Docs -->|Verified Results| Coord
```

*Clarification*: These roles are a **workflow pattern** — you do not need five separate paid AI products. In this project, **Google Antigravity** (inside VS Code) switches between implementation, research, and documentation roles (and can invoke read-only research subagents when needed), while **Gemini** acts as an independent QA/QC reviewer, with the **human developer** supervising every milestone.

## G. Practical AI Development Workflow (Empty Folder to Multi-Platform Release)
1. **Start & Plan**: Open an empty folder in **VS Code**, initialize Git (`git init`), and align with **Google Antigravity** on requirements, 8-table database schema, and API contracts.
2. **Design**: Create screens in **Figma** (`Travel.fig`) and map architecture in **Mermaid**.
3. **Database & Backend First**: Start PostgreSQL 16 via **Docker Desktop** (`docker compose up -d`), let Antigravity scaffold FastAPI (`backend/`), SQLAlchemy models, Alembic migrations, and Pytest tests, then inspect tables in **DBeaver** and test endpoints in **Swagger UI (`/docs`)**.
4. **Web & Mobile Frontend**: Scaffold Ionic Angular 22 (`Project/`), implement pages/services/Leaflet map, verify with `npm run lint` + `npm run test:unit` (Vitest) + Playwright E2E, and wrap for Android via **Capacitor 8** + `scripts/build_android_apk.ps1`.
5. **Desktop Client**: Build `desktop_client/` in **Python Flet** reusing the same REST API and `osm_places.json`, verify with `pytest desktop_client/tests/`, and package with `scripts/build_desktop_installer.ps1`.
6. **Edge Proxy & Deployment**: Deploy `cloudflare-worker/worker.js` via Wrangler, push to **GitHub** to trigger GitHub Pages deployment, run QA/QC review with **Gemini**, and cut a `v1.0.0` release.
- **Human Judgment vs. AI Delegation**: Delegate boilerplate scaffolding, multi-file refactors, unit tests, and documentation syncing to AI; keep **human ownership** over product scope, security trade-offs, secret rotation, database backups, and final visual UX approval.

## H. AI Agent Project Management and Safety
1. **Never Work Without Git Checkpoints**: Commit clean baselines before large AI refactors so `git diff` and `git checkout` can instantly inspect or revert changes.
2. **Protect Secrets & Large Binaries**: Keep `.env`, `*.jks`, `keystore.properties`, `dist/`, `dist_apk/`, and `dist_installer/` in `.gitignore`; never paste real passwords or API keys into prompts.
3. **Always Run Automated Verification**: Never trust an AI's claim that code works until `pytest`, `vitest`, `eslint`, and live UI checks actually pass.
4. **Back Up Before Migrations**: Run `python scripts/db_backup_restore.py backup` before applying destructive database schema changes.

## I. Actual Project AI Workflow
- **Observed Resources**: The repository itself does not contain a root `AGENTS.md` or `.cursorrules` file, but relies on structured Markdown context documents (`docs/PROJECT_OVERVIEW.md`, `docs/SYSTEM_ARCHITECTURE.md`, `docs/DEVELOPMENT_LOG.md`, and `system_discussion/README.md` + chapters `01`–`17`) plus Antigravity skills (such as `/coding-and-system-development`).
- **How an AI Agent Should Work on This Repo**:
  1. Read `docs/PROJECT_OVERVIEW.md` and `system_discussion/README.md` first for ground-truth architecture.
  2. Follow exact conventions: Zoneless Angular (`ChangeDetectorRef.detectChanges()`), BOLA checks (`user_id == current_user.id`), portable `JsonType`, and desktop `get_settings().assets_dir` / `storage_dir`.
  3. Verify every change against the **488-test gate** (`pytest backend/tests/`, `pytest desktop_client/tests/`, `cd Project && npm run lint && npm run test:unit`).
  4. Never commit large binaries or secrets, and synchronize documentation whenever APIs, schemas, or UI workflows change.

---

# Beginner's Learning Roadmap (Levels 1–10)

This roadmap is tailored **specifically to the Trip Mo, Trip Ko stack** so a beginner can progress smoothly from zero experience to building and deploying full-stack web, Android, and Windows desktop apps. *(Levels 1–3 are sequential; Levels 4–5 and Levels 6–8 can be studied in parallel once fundamentals click.)*

| Level | What to Learn & Why It Matters | Project Technologies & Tools to Study | Official Docs | Practical Exercise | Ready to Advance When… |
|---|---|---|---|---|---|
| **Level 1: Programming Fundamentals** | Variables, types, loops, functions, classes, and Git basics — the universal building blocks of every app. | Python 3.12, TypeScript basics, VS Code, Windows Terminal / PowerShell, Git & GitHub. | `docs.python.org`, `typescriptlang.org`, `git-scm.com` | Write a small Python script that reads `osm_places.json` and prints the top 5 cafes in Cabanatuan City. | You can write clean functions, run scripts in PowerShell, and make Git commits. |
| **Level 2: Web Development Fundamentals** | How browsers render HTML/CSS, how HTTP/JSON work, and how DevTools inspects network calls. | HTML5, SCSS/CSS, JavaScript/TypeScript, Chromium DevTools. | `developer.mozilla.org` | Build a static 1-page Nueva Ecija destination card with a Light/Dark CSS toggle and inspect it in DevTools. | You can build responsive layouts and read HTTP status codes (`200`, `401`, `404`, `500`). |
| **Level 3: Frontend Development** | Component architecture, routing, reactive forms, RxJS streams, and interactive maps. | Angular 22 (standalone, zoneless), Ionic 9, RxJS, Leaflet + MarkerCluster, Figma (`Travel.fig`). | `angular.dev`, `ionicframework.com/docs`, `leafletjs.com` | Create a new standalone Ionic Angular page that fetches `/api/v1/places` and filters by category. | You can wire a component, service, and route with passing Vitest unit tests. |
| **Level 4: Backend Development** | Building REST APIs, validating payloads, business logic algorithms, and error handling. | FastAPI, Uvicorn, Pydantic v2, Swagger UI (`/docs`), `httpx`, Pytest. | `fastapi.tiangolo.com`, `docs.pydantic.dev` | Add a `GET /api/v1/stats` endpoint returning total places per municipality and test it in Swagger UI and Pytest. | You can design, validate, and test REST endpoints end-to-end. |
| **Level 5: Database Management** | Relational tables, PK/FK/UK constraints, SQL queries, ORM modeling, migrations, and backups. | PostgreSQL 16 (Docker), SQLite 3, SQLAlchemy 2.0, Alembic, DBeaver, `scripts/db_query.py`. | `postgresql.org/docs`, `docs.sqlalchemy.org`, `dbeaver.io` | Connect DBeaver to Docker PostgreSQL, inspect the 8-table ERD, and write a new Alembic migration adding a column. | You can write SQL joins, manage migrations safely, and run backup/restore drills. |
| **Level 6: Servers and Deployment** | Containers, reverse proxies, tunneling, environment variables, and CI/CD automation. | Docker Desktop & Compose, Cloudflare Workers (`wrangler`), `cloudflared`, `ngrok`, GitHub Pages, GitHub Actions. | `docs.docker.com`, `developers.cloudflare.com/workers`, `docs.github.com/actions` | Run `docker compose up -d`, inspect `.github/workflows/deploy.yml`, and probe `/__status` on the Cloudflare Worker. | You can run containerized services locally and explain how CI/CD deploys to production. |
| **Level 7: Application Security** | Protecting passwords, JWT sessions, private objects (BOLA), inputs, and API keys. | Argon2id (`pwdlib`), PyJWT, SlowAPI rate limiting, CORS, Android Keystore, OWASP Top 10. | `owasp.org` | Write a Pytest test proving User A receives `404` when requesting User B's itinerary and `400` on a bad photo path. | You can audit an endpoint for auth, BOLA, validation, and secret leakage. |
| **Level 8: Native & Desktop Applications** | Packaging web apps for Android hardware and building native Windows desktop GUIs. | Capacitor 8, Gradle 8.13, JDK 21, Python Flet 1.1.2, PyInstaller, Inno Setup 6. | `capacitorjs.com/docs`, `flet.dev/docs` | Run `python desktop_client/main.py`, trace `WelcomeView` and `SlippyMapCanvas`, and inspect `build_android_apk.ps1`. | You understand how Android APK and Windows `Setup.exe` bundles share one backend. |
| **Level 9: AI-Assisted Development** | Writing precise prompts, supervising agentic edits, verifying tool outputs, and running AI QA/QC. | Google Antigravity (in VS Code), Gemini (QA/QC), Git branching, automated test gates. | `ai.google.dev` | Use Antigravity on a feature branch to add a small UI improvement + regression test, then review the `git diff` carefully. | You treat AI as a supervised force-multiplier backed by real tests and Git checkpoints. |
| **Level 10: Professional Software Engineering** | Automated testing pyramids, linting, code reviews, technical debt tracking, and clear documentation. | Pytest, Vitest, Playwright, ESLint, Prettier, Ruff, Mypy, Mermaid, `system_discussion/`. | `playwright.dev`, `vitest.dev`, `mermaid.js.org` | Run the full 488-test quality gate, resolve one open item from `16-Technical-Debt-and-Roadmap.md`, and update docs. | You can maintain a multi-platform codebase cleanly and reliably over time. |

---

# Official Documentation & Project References

### Official Technology Documentation
- **Angular**: https://angular.dev
- **Ionic Framework**: https://ionicframework.com/docs
- **Capacitor**: https://capacitorjs.com/docs
- **Leaflet**: https://leafletjs.com/reference.html
- **Python**: https://docs.python.org/3/
- **FastAPI**: https://fastapi.tiangolo.com
- **SQLAlchemy 2.0**: https://docs.sqlalchemy.org/en/20/
- **Alembic**: https://alembic.sqlalchemy.org
- **Pydantic v2**: https://docs.pydantic.dev
- **Flet**: https://flet.dev/docs
- **PostgreSQL 16**: https://www.postgresql.org/docs/16/
- **SQLite 3**: https://www.sqlite.org/docs.html
- **Docker & Compose**: https://docs.docker.com
- **Cloudflare Workers & KV**: https://developers.cloudflare.com/workers/
- **Git & GitHub Actions**: https://git-scm.com/doc · https://docs.github.com/en/actions
- **Playwright & Vitest**: https://playwright.dev · https://vitest.dev
- **DBeaver & Figma**: https://dbeaver.io/docs/ · https://help.figma.com
- **OpenStreetMap & OSRM**: https://wiki.openstreetmap.org · https://project-osrm.org
- **OWASP Security**: https://owasp.org/www-project-api-security/
- **Mermaid Diagrams**: https://mermaid.js.org

### Internal Project Documentation Cross-References
- [System Documentation Index (`README.md`)](./README.md)
- [02 — System Architecture](./02-System-Architecture.md) & [Interactive HTML Architecture Diagram](./trip_mo_trip_ko_full_stack_repository_architecture_diagram.html) & [Printable PDF Diagram](./Trip_Mo_Trip_Ko_System_Architecture_Diagram.pdf)
- [07 — Database Documentation](./07-Database-Documentation.md) & [17 — ERD Explanation and Discussion](./17-ERD-Explanation-and-Discussion.md)
- [09 — Authentication and Security](./09-Authentication-and-Security.md)
- [13 — Testing and QA](./13-Testing-and-QA.md)
- [16 — Technical Debt and Roadmap](./16-Technical-Debt-and-Roadmap.md)

---

# Conclusion: How Everything Connects

Every piece of **Trip Mo, Trip Ko (`v1.0.0`)** plays a clear, non-overlapping role:
- You design screens in **Figma** (`Travel.fig`) and map architecture with **Mermaid**.
- You write and refactor code in **Visual Studio Code** alongside **Google Antigravity** (AI coding agent), and run QA/QC verification with **Gemini** plus **488 automated tests** (Pytest, Vitest, Playwright).
- Your **Ionic Angular 22** frontend serves Web/PWA travelers on **GitHub Pages** and Android travelers via **Capacitor 8** (`TripMoTripKo-release.apk`), while your **Python Flet** client serves Windows users via **PyInstaller + Inno Setup 6** (`NuevaEcijaTravel_Setup_v1.0.0.exe`).
- All three clients communicate securely over HTTPS through the **Cloudflare Worker** (`TUNNEL_KV`) and **`cloudflared`/`ngrok`** tunnels to one **FastAPI** backend, which enforces Argon2id + HS256 JWT + BOLA security and stores all 8 relational tables in **PostgreSQL 16** (inside **Docker Desktop**, inspected via **DBeaver** and **`scripts/db_query.py`**, with automatic **SQLite 3** fallback).

Mastering how these layers fit together gives you the complete mental model of modern full-stack, multi-platform, AI-assisted software engineering.

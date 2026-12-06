# Antigravity Prompt: Create a Beginner-Friendly Guide to the Technology Stack, Development Tools, and AI-Assisted Workflow for Web Systems and Native Applications

## 1. Your Role and Overall Objective

Act as a Senior Full-Stack Software Architect, Web and Native Application Developer, DevOps Engineer, Cybersecurity Specialist, AI Workflow Engineer, and Technical Educator.

Your task is to investigate the **current project folder you are working in** and create a comprehensive educational document explaining the technology stack, applications, development tools, websites, services, architecture, and AI-assisted workflow involved in creating modern web systems and native applications.

The document is intended for someone who has just started learning how to develop applications. Assume the reader may have little or no experience with professional software development. Explain concepts gradually, define unfamiliar terms, and use practical examples. Do not oversimplify technical details to the point of becoming inaccurate.

The guide must explain three connected layers:

1. **Technologies:** programming languages, frameworks, libraries, APIs, databases, protocols, and infrastructure.
2. **Development applications and tools:** IDEs, code editors, database management clients, terminals, API testing applications, design tools, browsers, testing tools, container tools, and mobile development environments.
3. **Online resources and services:** source-code hosting, documentation websites, package registries, cloud platforms, hosting providers, AI services, developer communities, security resources, and other websites used during development.

The reader should understand not only what technologies are used to build an application, but also what applications developers open, what websites they visit, what services they configure, and how everything works together.

**Use the current project folder as your primary practical reference.** Do not write a generic tutorial without first investigating the project. At the same time, do not limit the educational discussion to technologies already used by the project. Explain the wider development ecosystem and clearly distinguish existing project technologies from general alternatives and recommendations.

---

## 2. Project Investigation: Before Writing the Document

Before drafting the guide, investigate the current project folder to understand its actual technologies, architecture, dependencies, configurations, development practices, and implementation.

### 2.1 Investigate the Project Structure

Identify and explain:

- Main project folders and their purposes.
- Source-code directories.
- Frontend and backend directories, if present.
- Database-related files, schemas, migrations, and seed data, if present.
- Configuration files.
- Dependency manifests and lockfiles.
- Documentation files.
- Build, packaging, and deployment configurations.
- Test directories and testing configurations.
- AI instruction files, agent configuration, skills, prompts, or workflow resources.

Explain how the important parts of the project are organized and connected.

### 2.2 Identify Programming Languages and Technologies

Identify all programming languages used in the project, along with:

- Frontend and backend frameworks.
- Libraries and important dependencies.
- Build tools and bundlers.
- Runtime environments.
- Package managers.
- Database systems and database-related tools.
- APIs and communication protocols.
- Authentication and authorization technologies.
- External services and integrations.
- Native application frameworks, SDKs, and build tools, if present.

### 2.3 Understand the Application Architecture

Determine, where the evidence allows:

- How the frontend communicates with the backend.
- What API styles and communication protocols are used.
- What database technology and data-storage approach are used.
- How authentication and authorization are implemented.
- How external services are integrated.
- How application data moves from the user interface to the backend and database, and then back to the user interface.
- Whether the application uses a monolithic, modular, service-based, serverless, or other architecture.

### 2.4 Investigate Development, Testing, and Deployment

Identify:

- How the application is installed, configured, and executed locally.
- The development server and production server arrangements, if known.
- How frontend and backend builds are produced.
- How the database is started and configured.
- How the application is tested.
- How the application is deployed or packaged.
- Hosting platforms and external services referenced by the project.
- CI/CD configurations and automation, if present.
- Mobile and desktop build configurations, if present.

### 2.5 Investigate AI-Assisted Development Resources

Identify any AI-related resources in the project, including:

- AI coding-agent instruction files.
- Project-specific agent rules.
- Skills and reusable workflows.
- MCP configuration files.
- Prompt templates.
- AI-related scripts or integrations.
- Documentation describing how AI agents should work on the project.

Explain what these resources do and how an AI agent should use them.

### 2.6 Investigation Rules

1. Use actual project files as the primary source of project-specific information.
2. Inspect relevant source files, configuration files, dependency manifests, documentation, and environment templates.
3. Do not assume a technology is used just because it is common in similar projects.
4. Distinguish between technologies that are implemented, installed but not confirmed as used, referenced in documentation, planned, or merely recommended.
5. If a configuration or implementation cannot be verified, state that it is unknown or unverified.
6. Do not invent APIs, database structures, services, software installations, or application features.
7. Never expose passwords, API keys, authentication tokens, private keys, connection strings, or other secrets. Explain their role without printing their values.
8. Do not modify, delete, reorganize, or reconfigure existing application files.
9. Do not install dependencies, run destructive commands, deploy the application, or change the project environment as part of this documentation task.
10. Exclude generated folders and unnecessary dependencies—such as `node_modules`, build outputs, caches, and virtual environments—unless a particular file is directly relevant.
11. When discussing the current project, provide relevant file paths and code references so readers can verify the explanations.
12. A project folder may not reveal every application installed on the developer's computer or every website visited during development. Do not claim to know these details without evidence. Mark them as unknown or recommended where appropriate.
13. If machine-level application information is available and access is permitted, inspect only relevant development software. Do not collect unrelated personal information.

---

# 3. Required Document Structure

The final guide MUST contain the following seven major sections in the exact order shown below.

# I. Dictionary and Brief Descriptions

Create a comprehensive technical dictionary of important terms that beginners encounter when developing web systems and native applications. Organize terms into logical categories.

For every term, provide:

1. **Term** — the name of the concept.
2. **Simple Definition** — explain it in everyday language.
3. **Technical Explanation** — explain its actual purpose in software development.
4. **Practical Example** — show how it is used in a real project.
5. **Relationship to Other Terms** — when useful, explain how it connects to other concepts or tools.

Do not merely copy dictionary definitions. Explain each concept so a reader with no technical background can understand it.

### A. General Software Development Terminology

Include, at minimum:

- Software
- Application
- System
- Software Development Life Cycle (SDLC)
- Software Architecture
- Software Engineering
- Source Code
- Repository
- Version Control
- Git
- GitHub
- Branch
- Commit
- Merge
- Pull Request
- Debugging
- Refactoring
- Technical Debt
- Environment
- Development, Testing, Staging, and Production
- Requirement
- Functional Requirement
- Nonfunctional Requirement
- Acceptance Criteria
- User Story
- Agile Development
- Sprint
- Issue and Bug

### B. Programming Terminology

Include, at minimum:

- Programming Language
- Syntax
- Variable
- Data Type
- Function
- Method
- Class
- Object
- Object-Oriented Programming
- Data Structure
- Algorithm
- API
- Library
- Framework
- Package
- Dependency
- Compiler
- Interpreter
- Runtime
- SDK
- CLI
- IDE
- Code Editor
- Package Manager
- Build Tool
- Bundler
- Linter
- Formatter
- Debugger

### C. Web Development Terminology

Include, at minimum:

- Frontend
- Backend
- Full Stack
- Client
- Server
- Client-Side Rendering
- Server-Side Rendering
- Static Site Generation
- Responsive Design
- DOM
- HTML
- CSS
- JavaScript
- TypeScript
- HTTP
- HTTPS
- REST API
- GraphQL
- JSON
- WebSocket
- Cookie
- Session
- Local Storage
- Session Storage
- Cache
- CORS
- CDN
- PWA
- WebView
- Browser DevTools

### D. Mobile and Native Application Terminology

Include, at minimum:

- Native Application
- Hybrid Application
- Cross-Platform Application
- Web Application
- Mobile Application
- Desktop Application
- Progressive Web App
- WebView
- Native SDK
- UI Component
- Device API
- Device Permission
- APK
- AAB
- IPA
- App Signing
- App Store
- Google Play Store
- Application Lifecycle
- Emulator
- Simulator
- Physical Device Testing
- Push Notification
- Deep Link

### E. Database Terminology

Include, at minimum:

- Database
- Database Management System (DBMS)
- Database Server
- Database Client
- Database Management Application
- SQL
- NoSQL
- Relational Database
- Table
- Row
- Column
- Primary Key
- Foreign Key
- Relationship
- Schema
- Query
- Migration
- ORM
- Transaction
- Index
- Backup
- Restore
- Replication
- Connection Pooling
- Normalization
- Entity Relationship Diagram (ERD)

### F. Infrastructure and Server Terminology

Include, at minimum:

- Hosting
- Domain
- DNS
- IP Address
- Port
- Server
- VPS
- Dedicated Server
- Cloud Computing
- Container
- Docker
- Virtual Machine
- Reverse Proxy
- Load Balancer
- Nginx
- Apache
- CI/CD
- Deployment
- Monitoring
- Logging
- Uptime
- Environment Variable
- Secrets Manager
- Region
- Availability Zone

### G. Security Terminology

Include, at minimum:

- Confidentiality
- Integrity
- Availability
- Authentication
- Authorization
- Encryption
- Hashing
- Salt
- SSL/TLS
- Firewall
- Rate Limiting
- Input Validation
- SQL Injection
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- JWT
- OAuth
- API Key
- Secret Management
- Least Privilege
- Vulnerability
- Penetration Testing
- SAST
- DAST
- Dependency Scanning

### H. Artificial Intelligence and Agent Terminology

Include, at minimum:

- Artificial Intelligence
- Machine Learning
- Large Language Model
- Generative AI
- AI Coding Assistant
- AI Agent
- Agentic Workflow
- Prompt Engineering
- Context Window
- Token
- Embedding
- Retrieval-Augmented Generation (RAG)
- Model Context Protocol (MCP)
- Tool Calling
- Multimodal AI
- AI Skill
- System Prompt
- Hallucination
- Human-in-the-Loop
- Multi-Agent System
- Agent Orchestration
- Model
- Inference
- Local Model
- Cloud Model

### I. Developer Application and Website Terminology

Include, at minimum:

- Integrated Development Environment (IDE)
- Code Editor
- Database Management Client
- Terminal
- Shell
- Command Prompt
- API Client
- API Testing Tool
- API Documentation Tool
- UI/UX Design Tool
- Wireframe
- Mockup
- Prototype
- Diagramming Tool
- Containerization Tool
- Browser Automation
- Source-Code Hosting Platform
- Package Registry
- Cloud Platform
- Hosting Provider
- Monitoring Service
- Error Tracking Service
- Developer Community
- Official Documentation
- Plugin
- Extension
- Integration

---

# II. Language Stack and Development Applications

Explain the technologies, applications, websites, and tools involved in creating web systems and native applications.

Begin by explaining what a **technology stack** is and why software projects usually combine multiple programming languages, frameworks, databases, developer applications, and services instead of relying on one tool.

Clearly distinguish programming languages, frameworks, libraries, applications, services, and online platforms. Do not group them together as though they are interchangeable.

## A. Programming Languages

Explain the purpose, strengths, limitations, and common use cases of:

- HTML
- CSS
- JavaScript
- TypeScript
- Python
- Java
- Kotlin
- Swift
- Dart
- C#
- C++
- SQL
- PHP
- Go
- Rust

For each language, explain:

1. What it is.
2. What it is commonly used for.
3. Where it operates in an application.
4. Its strengths and limitations.
5. Which frameworks, runtimes, or tools commonly work with it.
6. When a beginner should consider learning it.

Do not imply that all languages are necessary for every project.

## B. Frontend Technology Stack

Explain important frontend technologies, including:

- HTML, CSS, and JavaScript.
- TypeScript.
- Angular.
- React.
- Vue.
- Svelte.
- Ionic.
- Next.js.
- Vite.
- Tailwind CSS.
- Bootstrap.
- Component libraries.
- State management tools.
- Frontend routing.
- Form-handling libraries.
- API integration tools.

Explain what each technology does, how it relates to the others, and when it is appropriate to use it.

## C. Backend Technology Stack

Explain important backend technologies, including:

- Node.js.
- Express.js.
- NestJS.
- Python.
- FastAPI.
- Django.
- Flask.
- Java Spring Boot.
- PHP Laravel.
- ASP.NET Core.
- Go-based backend frameworks.

Discuss how backend frameworks manage application logic, APIs, authentication, database connections, validation, and business rules.

## D. Database Technology Stack

Explain:

- PostgreSQL.
- MySQL.
- SQLite.
- Microsoft SQL Server.
- MongoDB.
- MariaDB.
- Redis.
- Firebase.
- Supabase.
- Neon.
- MongoDB Atlas.
- Database ORMs.
- Database migration tools.

Explain SQL versus NoSQL, relational versus non-relational databases, self-hosted versus managed databases, and when to use each option.

## E. Native Application Development Stack

Explain how developers create applications specifically for Android, iOS, Windows, macOS, and Linux.

### Android Development

Cover:

- Kotlin.
- Java.
- Android Studio.
- Android SDK.
- Jetpack Compose.
- Gradle.
- Android Emulator.

### iOS Development

Cover:

- Swift.
- Xcode.
- SwiftUI.
- UIKit.
- Apple SDK.
- iOS Simulator.

### Cross-Platform Development

Cover:

- Flutter.
- React Native.
- .NET MAUI.
- Kotlin Multiplatform.

### Desktop Development

Cover:

- Python Flet.
- Electron.
- Tauri.
- .NET MAUI.
- JavaFX.

### Hybrid Application Development

Cover:

- Ionic.
- Capacitor.
- WebView.
- Native plugins.
- Device APIs.

Explain the differences between:

- A website.
- A web application.
- A Progressive Web App.
- A hybrid mobile application.
- A cross-platform application.
- A native application.

Explain how an existing web application can be converted, adapted, or reused as a mobile or desktop application. Clarify what can and cannot be reused, including the frontend, backend, business logic, database, and device-specific functionality.

## F. IDEs and Code Editors

Explain the purpose and differences between an Integrated Development Environment (IDE) and a code editor.

Discuss commonly used tools, including:

- Visual Studio Code.
- Visual Studio.
- JetBrains IntelliJ IDEA.
- JetBrains WebStorm.
- JetBrains PyCharm.
- Android Studio.
- Xcode.
- Cursor.
- Windsurf.
- Google Antigravity.
- Sublime Text.
- Notepad++.

For each application, explain:

1. What it is.
2. What it is used for.
3. Which programming languages it supports.
4. Which frameworks and development environments it works well with.
5. Important built-in features.
6. Useful extensions or plugins, where relevant.
7. Whether it is free, paid, or offers both options, when verified.
8. When a developer should use it.

Explain the difference between a traditional IDE, a code editor, and an AI-powered development environment. Avoid claiming that every listed tool has identical capabilities.

## G. Database Systems and Database Management Applications

Explain the difference between:

- A database system or DBMS.
- A database server.
- A database client.
- A database management application.
- A database hosting provider.

### Database Systems

Cover:

- PostgreSQL.
- MySQL.
- SQLite.
- Microsoft SQL Server.
- MongoDB.
- MariaDB.
- Redis.

### Database Management Applications and Clients

Cover:

- DBeaver.
- pgAdmin.
- MySQL Workbench.
- Beekeeper Studio.
- TablePlus.
- JetBrains DataGrip.
- MongoDB Compass.
- RedisInsight.

For each relevant application, explain:

1. What it is.
2. Which database systems it supports.
3. How developers connect to a database using it.
4. How to browse tables and records.
5. How to execute SQL queries or equivalent database commands.
6. How to create, modify, and delete database structures.
7. How to manage database connections.
8. How to export, import, and back up data.
9. Its strengths and limitations.
10. When it is appropriate to use it.

### Practical Example: PostgreSQL and DBeaver

Provide a beginner-friendly walkthrough explaining how a developer can:

1. Install PostgreSQL from its official source.
2. Start and configure the PostgreSQL database server.
3. Create a database.
4. Connect to the PostgreSQL server through DBeaver.
5. Create tables.
6. Insert sample records.
7. Execute SQL queries.
8. Inspect table structures and relationships.
9. Export database records.
10. Back up and restore a database.

Clearly explain which operations are performed by PostgreSQL and which are performed through DBeaver. Explain that DBeaver is a client/management application and is not itself the PostgreSQL database server.

## H. Package Managers, Runtimes, and Build Tools

Explain:

- npm.
- pnpm.
- Yarn.
- pip.
- Poetry.
- Gradle.
- Maven.
- NuGet.
- Composer.
- pub.
- Vite.
- Webpack.
- esbuild.
- Compilers and bundlers.

Explain how dependencies are installed, locked, updated, removed, audited, and packaged. Explain the purpose of lockfiles and why randomly changing dependencies can break a project.

## I. Terminal, Command-Line, and Development Environment Tools

Explain the tools developers use to interact with their operating systems and execute development commands.

Include:

- Windows Terminal.
- Command Prompt (CMD).
- PowerShell.
- Git Bash.
- Linux Terminal.
- macOS Terminal.
- Bash.
- Zsh.
- Windows Subsystem for Linux (WSL).
- A Linux distribution such as Ubuntu running through WSL.

Explain:

- What a terminal is.
- What a shell is.
- What a command is.
- The difference between a terminal application and a shell.
- How to navigate directories.
- How to execute development servers.
- How to install dependencies.
- How to run scripts.
- How to use Git commands.
- How to execute database commands.
- How to use environment variables.

Provide beginner-friendly examples of common terminal commands for Windows, macOS, and Linux where command syntax differs.

## J. Version Control and Repository Management Applications

Explain the tools used to track changes and collaborate on software projects.

Include:

- Git.
- GitHub.
- GitLab.
- Bitbucket.
- GitHub Desktop.
- Sourcetree.
- GitKraken.

Explain their differences and how they work together.

Cover:

- Creating repositories.
- Cloning projects.
- Creating branches.
- Committing changes.
- Pushing and pulling.
- Merging branches.
- Pull requests or merge requests.
- Resolving conflicts.
- Releases and tags.
- Backups.
- Collaboration between developers.
- Protecting the main branch.

Provide a practical example of a developer working on a separate feature branch before merging changes into the main project.

## K. API Development, Documentation, and Testing Applications

Explain applications developers use to inspect, test, and document APIs.

Include:

- Postman.
- Insomnia.
- Bruno.
- Swagger UI.
- Swagger Editor.
- OpenAPI.
- Hoppscotch.

Explain:

- What API testing means.
- How to send GET, POST, PUT, PATCH, and DELETE requests.
- How to provide request headers.
- How to submit JSON request bodies.
- How to use authentication tokens safely.
- How to inspect API responses.
- How to check HTTP status codes.
- How to organize API collections or request files.
- How to automate API tests.

Include a practical example of testing a login endpoint and a CRUD endpoint. Clearly distinguish API testing clients from API frameworks and API documentation specifications.

## L. UI/UX, Graphic Design, and Prototyping Applications

Explain applications developers and designers use to design interfaces before implementing them.

Include:

- Figma.
- Penpot.
- Adobe Photoshop.
- Adobe Illustrator.
- Canva.
- Excalidraw.
- diagrams.net (Draw.io).
- Lucidchart.

Explain:

- Wireframes.
- Mockups.
- Prototypes.
- User flows.
- Design systems.
- Component libraries.
- Design tokens.
- Interface assets.
- Icons and illustrations.
- Developer handoff.

Explain how a developer translates a Figma or Penpot design into actual HTML, CSS, Angular, React, Ionic, Flutter, or another frontend implementation.

Also explain how diagramming tools are used to create:

- System architecture diagrams.
- Database Entity Relationship Diagrams (ERDs).
- Data flow diagrams.
- Use case diagrams.
- UML diagrams.
- Network diagrams.

## M. Local Development, Containers, and Virtualization Applications

Explain tools developers use to run applications locally and reproduce production environments.

Include:

- Docker Desktop.
- Docker Engine.
- Docker Compose.
- Podman.
- VirtualBox.
- VMware.
- WSL.
- Local database servers.
- Local web servers.

Explain:

- What containers are.
- What virtual machines are.
- How containers differ from virtual machines.
- Why developers use Docker.
- How to run PostgreSQL in Docker.
- How Docker Compose can run multiple services together.
- How local development environments differ from production environments.

Include a simple illustrative example of a web application, backend API, and PostgreSQL database running as separate services. Do not execute or alter the current project's services merely to create the example.

## N. Browser and Web Development Inspection Tools

Explain browsers and browser-based tools used during development.

Include:

- Google Chrome.
- Microsoft Edge.
- Mozilla Firefox.
- Safari.
- Chrome DevTools.
- Firefox Developer Tools.
- Responsive Design Mode.
- Lighthouse.

Explain:

- Inspect Element.
- Console.
- Network tab.
- Application and storage inspection.
- Responsive testing.
- Performance analysis.
- Accessibility inspection.
- Debugging frontend errors.
- Checking API requests through browser developer tools.

Explain why testing an application in multiple browsers and screen sizes matters.

## O. Cloud, Hosting, Deployment, and Infrastructure Platforms

Identify online platforms developers use to host, deploy, and maintain applications.

### Frontend Hosting

Include:

- Vercel.
- Netlify.
- Cloudflare Pages.
- GitHub Pages.

### Backend Hosting

Include:

- Render.
- Railway.
- Fly.io.
- DigitalOcean.
- AWS.
- Google Cloud.
- Microsoft Azure.

### Database and Backend Platforms

Include:

- Supabase.
- Firebase.
- Neon.
- MongoDB Atlas.
- Amazon RDS.

### Infrastructure and Networking

Include:

- Cloudflare.
- AWS.
- Google Cloud.
- Microsoft Azure.
- DigitalOcean.
- Namecheap.
- GoDaddy.

Explain what each platform provides and which application components it can host. Explain the differences between frontend hosting, backend hosting, database hosting, static-file hosting, container hosting, and hosting a complete application. Do not treat providers as interchangeable; explain their actual roles, product differences, and limitations.

## P. AI Development Applications, Websites, and Services

Identify websites and applications developers use to incorporate AI into the development process.

Include:

- Google AI Studio.
- Gemini.
- Google Antigravity.
- ChatGPT.
- Claude.
- Claude Code.
- GitHub Copilot.
- Cursor.
- Windsurf.
- OpenAI Codex.
- Hugging Face.
- Ollama.

Explain:

- What each platform provides.
- Whether it is primarily an AI model, chatbot, coding assistant, agent environment, model platform, or local AI runtime.
- How developers use it.
- What development tasks it can assist with.
- Its advantages and limitations.
- How it can fit into an AI-assisted development workflow.

Also explain relevant technologies and integrations such as:

- Model Context Protocol (MCP).
- AI agent skills.
- Plugins and integrations.
- Tool calling.
- Local language models.
- Cloud-based language models.
- Agent orchestration.

Distinguish between AI models, AI applications, AI coding assistants, AI agents, agent platforms, IDEs, skills, MCP servers, plugins, and integrations. These categories are related but not interchangeable.

Verify current product capabilities and pricing claims against official sources before including them. Do not state that a tool supports a feature unless that feature is verified.

## Q. Other Important Developer Websites and Online Resources

Create a directory of useful websites developers frequently visit when building software. Organize them by purpose.

### Official Documentation and Learning

Include:

- MDN Web Docs.
- W3Schools.
- freeCodeCamp.
- The Odin Project.
- roadmap.sh.
- Official Angular documentation.
- Official React documentation.
- Official Ionic documentation.
- Official Python documentation.
- Official PostgreSQL documentation.

### Code Hosting and Collaboration

Include:

- GitHub.
- GitLab.
- Bitbucket.

### Package and Dependency Registries

Include:

- npmjs.com.
- pypi.org.
- Maven Central.
- NuGet Gallery.
- pub.dev.
- crates.io.

### Programming Help and Community

Include:

- Stack Overflow.
- Relevant Reddit programming communities.
- Dev.to.
- Hashnode.
- GitHub Discussions.

### Design and Assets

Include:

- Figma Community.
- Google Fonts.
- Font Awesome.
- Lucide.
- Icons8.
- Unsplash.
- Pexels.

### Testing and Quality Assurance

Include:

- BrowserStack.
- LambdaTest.
- Playwright documentation.
- Cypress documentation.
- Selenium documentation.
- OWASP.

### Deployment and Monitoring

Include:

- Vercel.
- Netlify.
- Cloudflare.
- Sentry.
- Grafana.
- UptimeRobot.

### Security and Code Quality

Include:

- OWASP.
- Snyk.
- SonarQube.
- GitHub Dependabot.
- npm audit documentation.
- National Vulnerability Database (NVD).

Add other relevant websites discovered during project investigation or external research.

For every website, include:

1. Website or service name.
2. Official URL.
3. Main purpose.
4. What developers use it for.
5. Its category, such as documentation resource, development platform, hosting service, community, testing platform, security resource, or package registry.
6. Whether it is free, paid, or offers both options, when verifiable.
7. A practical example of when a developer would visit it.

Do not simply list URLs. Explain their practical relevance. Use official URLs and verify that they are legitimate and relevant.

## R. Actual Project Technology and Development Environment Inventory

This is a mandatory, project-specific subsection.

After investigating the current project folder and any relevant permitted development-environment information, create an inventory of the actual technologies, applications, services, platforms, and websites associated with the project.

Identify the following categories:

| Category | What to Identify |
|---|---|
| IDE / Code Editor | The actual software used to write and modify code |
| AI Development Environment | AI-powered IDEs, agents, and assistants |
| Programming Languages | Languages found in the source code |
| Frameworks and Libraries | Frameworks and dependencies used |
| Package Managers | Tools used to install and manage dependencies |
| Runtime and Build Tools | Runtimes, compilers, bundlers, and build tools |
| Terminal / Shell | The command-line environment used, if verifiable |
| Version Control | Git and repository hosting platform |
| Database System | PostgreSQL, MySQL, SQLite, or another database |
| Database Management Client | DBeaver, pgAdmin, DataGrip, or equivalent |
| API Testing Tool | Postman, Bruno, Insomnia, or equivalent |
| UI/UX Design Tool | Figma, Penpot, or equivalent |
| Diagramming Tool | Draw.io, Mermaid, Lucidchart, or equivalent |
| Local Server / Container Tool | Docker, local development servers, or equivalent |
| Web Browser | Browser used for testing and inspection, if verifiable |
| Mobile Development Tool | Android Studio, Xcode, or equivalent |
| Desktop Development Tool | Relevant desktop application development tools |
| Testing Tools | Unit, integration, end-to-end, and performance testing tools |
| Hosting Platform | Actual frontend and backend hosting |
| Cloud Database | Actual cloud database provider, if applicable |
| Domain / DNS Provider | Actual domain and DNS services, if configured |
| CI/CD Platform | Actual build and deployment automation |
| Monitoring Tools | Logging, error tracking, and uptime monitoring |
| AI Platforms | Actual AI models, platforms, and agents |
| External Websites | Documentation, APIs, resources, and services referenced by the project |

For each identified item, provide:

1. **Name:** Exact software, service, or website name.
2. **Category:** What type of tool it is.
3. **Purpose:** Why developers use it.
4. **Role in Development:** What part of the development process it supports.
5. **Project Usage:** How it is relevant to the current project.
6. **Evidence:** The configuration file, source code, documentation, or other evidence supporting its identification.
7. **Official Website:** A verified website link where applicable.
8. **Alternatives:** Other tools that can perform similar tasks.
9. **Installation or Access:** How a beginner can obtain or access it, using official sources.

Classify every discovered item using these labels:

- **Confirmed:** Direct evidence shows that the project uses or integrates the tool.
- **Detected:** The tool or its configuration exists in the project, but active usage has not been verified.
- **Referenced:** The tool is mentioned in documentation, instructions, or project files.
- **Recommended:** The tool is not verified as being used but is suggested as a useful addition.
- **Unknown:** Its use cannot be determined from the available evidence.

Do not claim that a developer uses DBeaver, Postman, Figma, Visual Studio Code, Chrome, or any other application merely because the project uses a technology that those applications support. A source-code repository often cannot prove what desktop software is installed or what browser was used.

Clearly disclose these limitations and distinguish verified information from recommendations.

## S. Practical Example: A Complete Developer's Toolkit

Create an example illustrating how a beginner might combine different development applications and websites when building an application.

Use a practical example such as creating a full-stack web application with a native Android version.

Demonstrate how these tools work together:

1. **IDE:** Write application code using Visual Studio Code or another suitable IDE.
2. **AI Agent:** Use Antigravity, Gemini, Claude, or another AI development tool for planning, coding, and testing assistance.
3. **Version Control:** Use Git and GitHub to manage source code.
4. **Database:** Use PostgreSQL to store application data.
5. **Database Client:** Use DBeaver to inspect and manage the PostgreSQL database.
6. **Backend Framework:** Build the API using an appropriate backend technology.
7. **Frontend Framework:** Develop the web interface using an appropriate frontend technology.
8. **API Testing:** Use Postman or Bruno to test backend endpoints.
9. **UI/UX Design:** Use Figma or Penpot to plan the application's interface.
10. **Terminal:** Run commands, install dependencies, and execute the application.
11. **Browser:** Use Chrome DevTools or equivalent tools to inspect and debug the web application.
12. **Containerization:** Use Docker when appropriate to standardize the development environment.
13. **Mobile Development:** Use Android Studio and the appropriate SDK to build and test the Android application.
14. **Hosting:** Deploy the frontend, backend, and database to suitable platforms.
15. **Documentation:** Use official documentation and developer communities when troubleshooting or learning unfamiliar technologies.
16. **QA and Security:** Use automated tests and appropriate security tools before releasing the application.

Explain the exact relationship between these applications and why they are not substitutes for one another. Include a workflow diagram showing how the tools fit into the entire development lifecycle.

---

# III. Frontend Design

Explain how the frontend of modern applications is designed, structured, and implemented. Assume the reader knows nothing about user-interface development.

## A. Understanding the Frontend

Explain:

- What a frontend is.
- What a user interface (UI) is.
- What user experience (UX) means.
- How the frontend communicates with the backend.
- What happens when a user clicks a button, submits a form, or navigates to another page.
- How browsers render and execute frontend code.

## B. Frontend Fundamentals

Explain:

- HTML structure.
- CSS styling.
- JavaScript behavior.
- TypeScript.
- DOM manipulation.
- Components.
- Pages and layouts.
- Routing.
- Navigation.
- Forms.
- Validation.
- Events.
- State management.
- Data binding.
- Responsive design.
- Accessibility.
- Frontend error handling.

Provide simple code examples where appropriate.

## C. UI/UX Design Principles

Explain:

- Visual hierarchy.
- Typography.
- Color systems.
- Spacing.
- Grid and layout systems.
- Consistency.
- Responsive layouts.
- Accessibility.
- Design systems.
- Design tokens.
- Reusable components.
- Mobile-first design.
- Platform-specific design conventions.
- Interaction feedback and loading states.

Explain how to create an interface that looks professionally designed rather than generic or artificially generated.

Explain how design tools such as Figma and Penpot support this work, but distinguish design and prototyping from actual implementation in code.

## D. Frontend Architecture

Explain:

- Component-based architecture.
- Page-based organization.
- Shared components.
- Reusable components.
- Services.
- Models.
- Interfaces.
- Routing modules.
- State management.
- Separation of concerns.
- Feature-based folder organization.
- Environment-specific configuration.

Show a sample frontend folder structure and explain the purpose of each directory.

## E. Frontend-to-Backend Communication

Explain:

- API requests.
- HTTP methods.
- GET, POST, PUT, PATCH, and DELETE.
- Request and response bodies.
- JSON.
- HTTP status codes.
- Authentication headers.
- Error handling.
- Loading states.
- API services.
- CORS at an introductory level.

Provide a practical example showing how a frontend requests data from a backend and displays the result. Explain how the request can be inspected using browser developer tools and an API client such as Postman or Bruno.

## F. Frontend Development Applications and Websites

Explain the practical role of:

- IDEs and code editors.
- Browser developer tools.
- UI/UX design applications.
- Icon and font libraries.
- Frontend documentation websites.
- Browser compatibility testing services.
- Accessibility and performance inspection tools.

Identify which tools are confirmed in the current project and which are general recommendations.

## G. Actual Project Frontend

Analyze the current project's frontend and explain:

- Its framework and language.
- Its folder structure.
- Its component architecture.
- Its routing system.
- Its design approach.
- Its styling system.
- Its state management.
- Its API communication.
- Its reusable components.
- Its frontend conventions.
- Its relevant development and debugging tools, if verifiable.

Select relevant files and explain how they work. Use actual project code as examples, but simplify it for beginners. Cite file paths and avoid exposing secrets.

---

# IV. Back End

Explain how the backend works and why applications need it.

## A. Understanding the Backend

Explain:

- What a backend is.
- Why it exists.
- How it differs from the frontend.
- What business logic means.
- What happens after the frontend sends a request.
- How the backend processes information and sends a response.

Use simple real-world analogies, then connect the analogy to the actual technical process.

## B. Backend Architecture

Explain:

- Controllers.
- Routes.
- Services.
- Models.
- Repositories.
- Middleware.
- DTOs.
- Validators.
- Configuration.
- Error handlers.
- Background jobs.
- Logging.
- Separation of concerns.

Explain how these components work together and why not every backend framework uses exactly the same folder structure.

## C. APIs and Communication

Explain:

- REST APIs.
- GraphQL.
- WebSockets.
- HTTP and HTTPS.
- JSON.
- API endpoints.
- HTTP methods.
- Status codes.
- Request validation.
- Response formatting.
- API versioning.
- API documentation.
- Authentication headers.

Provide examples of frontend-backend communication.

## D. Database Integration

Explain:

- How a backend connects to a database.
- How data is stored and retrieved.
- How CRUD operations work.
- Database relationships.
- Database schemas.
- Database migrations.
- ORM tools.
- Database transactions.
- Connection pooling.
- Data integrity.
- Database access permissions.

Show simple SQL examples and explain them. Explain how a database client such as DBeaver can help developers inspect the database without replacing the backend or database server.

## E. Authentication and Authorization

Explain:

- User registration.
- User login.
- Password storage.
- Password hashing.
- Sessions.
- JWT.
- Refresh tokens.
- OAuth.
- Role-based access control.
- Permissions.
- Protected routes and endpoints.

Explain the difference between authentication and authorization. Include a safe, conceptual example of a login request and response without using real credentials.

## F. Backend Architecture Patterns

Explain:

- Monolithic architecture.
- Modular monolith.
- Microservices.
- Serverless architecture.
- Layered architecture.
- Clean Architecture.

Discuss their advantages, disadvantages, operational complexity, and appropriate use cases.

## G. Backend Development and API Tools

Explain the roles of:

- IDEs and code editors.
- Terminals and command-line tools.
- API clients such as Postman, Insomnia, Bruno, and Hoppscotch.
- API documentation tools such as Swagger UI and OpenAPI.
- Database clients such as DBeaver and pgAdmin.
- Debuggers, logs, and monitoring tools.

Explain which tool is used for which task and why they are not substitutes for one another.

## H. Actual Project Backend

Analyze the current project's backend implementation and explain:

- Backend framework and runtime.
- Main backend modules.
- API routes and endpoints.
- Business logic.
- Database integration.
- Authentication.
- Authorization.
- External services.
- Error handling.
- Data validation.
- Logging.
- Backend development and testing tools, if verifiable.

Show the complete journey of a representative operation from the frontend to the backend, then to the database, and back to the frontend. Use actual files and implementation details.

---

# V. Servers and Deployment

Explain how applications are hosted, served, and made accessible to users.

## A. Understanding Servers

Explain:

- What a server is.
- What a client is.
- How client-server architecture works.
- What happens when someone visits a website.
- The difference between a development server and a production server.
- The difference between a physical server, a virtual server, and a cloud-managed service.

## B. Server Types

Discuss:

- Web servers.
- Application servers.
- Database servers.
- File servers.
- Dedicated servers.
- VPS.
- Shared hosting.
- Cloud servers.
- Local servers.
- On-premises servers.

Explain their differences and use cases.

## C. Hosting and Infrastructure

Explain:

- Domain names.
- DNS.
- IP addresses.
- Ports.
- SSL/TLS certificates.
- HTTPS.
- Reverse proxies.
- Nginx.
- Apache.
- Load balancers.
- CDNs.
- Cloud hosting.
- Serverless hosting.
- Firewalls and network rules.

## D. Cloud Platforms and Hosting Providers

Introduce commonly used platforms, including:

- AWS.
- Google Cloud.
- Microsoft Azure.
- DigitalOcean.
- Cloudflare.
- Vercel.
- Netlify.
- Render.
- Railway.
- Fly.io.
- Firebase.
- Supabase.
- Neon.
- MongoDB Atlas.

Explain what each platform offers and which application components it can host. Distinguish platform categories and product offerings rather than implying that every provider does the same thing.

## E. Deployment Workflow

Explain the entire deployment process:

1. Preparing the application.
2. Reviewing and testing the code.
3. Configuring environment variables and secrets.
4. Building the frontend.
5. Preparing the backend.
6. Setting up and securing the database.
7. Configuring the server or hosting platform.
8. Connecting the domain and DNS.
9. Configuring HTTPS.
10. Deploying the application.
11. Testing the production environment.
12. Monitoring and maintaining the system.

Explain the difference between development, testing, staging, and production environments.

## F. Native Application Distribution

Explain how developers distribute native applications.

Cover:

- Android APK and AAB.
- Google Play Console.
- iOS IPA.
- Apple Developer Program.
- App Store Connect.
- Application signing.
- Certificates.
- Provisioning profiles.
- Desktop installers.
- Application updates.
- Versioning.

Explain why deploying a website is different from publishing a mobile application.

## G. CI/CD and Automation

Explain:

- Continuous Integration.
- Continuous Delivery.
- Continuous Deployment.
- GitHub Actions.
- Automated builds.
- Automated testing.
- Deployment pipelines.
- Secrets in CI/CD.
- Rollbacks.

Show a simple conceptual deployment pipeline.

## H. Server, Container, and Deployment Applications

Explain the roles of:

- Docker Desktop and Docker Engine.
- Docker Compose.
- Podman.
- VirtualBox and VMware.
- Terminal and SSH clients, where relevant.
- Cloud-provider dashboards and command-line tools.
- Hosting-provider dashboards.
- Domain registrars and DNS management dashboards.
- Monitoring and error-tracking tools.

Explain when developers use each application and how it supports server management or deployment.

## I. Actual Project Infrastructure

Analyze how the current project is configured to run and deploy.

Identify, where verifiable:

- Development server.
- Production hosting.
- Backend hosting.
- Database hosting.
- Domain and networking configurations.
- Build process.
- Deployment process.
- CI/CD configurations.
- Container configurations.
- Native build configurations.
- Monitoring or error-tracking services.
- Relevant desktop applications or websites referenced by project files.

Separate verified configurations from assumptions and recommendations. Do not expose server credentials, private URLs, tokens, or secrets.

---

# VI. Security

Explain the fundamental security practices every application developer should understand.

Make this section practical. A beginner should understand not only what a vulnerability is, but also how it happens and how to prevent it.

## A. Security Fundamentals

Explain:

- Confidentiality.
- Integrity.
- Availability.
- Authentication.
- Authorization.
- Least privilege.
- Defense in depth.
- Secure defaults.
- Attack surface.
- Threat modeling.

## B. Application Security

Discuss:

- Input validation.
- Output encoding.
- Password hashing.
- Secure authentication.
- Authorization checks.
- Session management.
- Secure cookies.
- Token management.
- Rate limiting.
- Error handling.
- File upload security.
- API security.
- Secure configuration.

## C. Common Vulnerabilities

Explain with safe, controlled educational examples:

- SQL Injection.
- Cross-Site Scripting (XSS).
- Cross-Site Request Forgery (CSRF).
- Broken Access Control.
- Insecure Direct Object References (IDOR).
- Authentication vulnerabilities.
- Broken session management.
- Sensitive data exposure.
- Server-Side Request Forgery (SSRF).
- Security misconfiguration.
- Dependency vulnerabilities.
- Insecure database access.

For every vulnerability, explain:

1. What it is.
2. How it happens.
3. A simple illustrative example.
4. Why it is dangerous.
5. How developers prevent it.

Do not attack real systems or expose actual project credentials.

## D. Database and Server Security

Explain:

- Database access restrictions.
- Database user permissions.
- Network restrictions.
- Firewall configurations.
- Secure database connections.
- Backups and restore testing.
- Encryption at rest.
- Encryption in transit.
- Secrets management.
- Environment variables.
- Server and dependency updates.
- Logging and monitoring.

## E. Mobile Application Security

Explain:

- Secure local storage.
- Device permissions.
- API communication.
- Certificate validation.
- Application signing.
- Code obfuscation and its limitations.
- Rooted and jailbroken device considerations.
- Secure handling of tokens and sensitive information.
- Risks of embedding secrets in client applications.

## F. Secure Development Practices and Tools

Explain:

- OWASP Top 10.
- OWASP API Security Top 10.
- Dependency scanning.
- Static Application Security Testing (SAST).
- Dynamic Application Security Testing (DAST).
- Software composition analysis.
- Penetration testing.
- Security code reviews.
- Security testing before production.

Discuss relevant tools and websites where appropriate, such as:

- OWASP resources.
- Snyk.
- SonarQube.
- GitHub Dependabot.
- npm audit.
- National Vulnerability Database (NVD).
- Relevant framework and platform security scanners.

Explain the purpose and limitations of each tool. Do not imply that an automated scan proves an application is secure.

## G. Actual Project Security Review

Inspect the current project for existing security implementations and discuss:

- Authentication.
- Authorization.
- Input validation.
- API protection.
- Database security.
- Secrets management.
- CORS configuration.
- Dependency security.
- Error handling.
- Frontend security.
- Backend security.
- Mobile security, if applicable.
- Deployment and infrastructure security.

Identify potential gaps, but do not claim a system is secure just because a particular security feature exists.

Clearly separate:

- Verified security controls.
- Potential weaknesses.
- Missing controls.
- Areas that require further testing.

Never expose actual secrets in the document. Avoid making definitive security claims without sufficient evidence.

---

# VII. AI, Agents, and Workflow

This is one of the most important sections. Explain how modern developers use AI tools, AI coding assistants, and autonomous or semi-autonomous agents to plan, design, develop, test, document, deploy, and maintain web systems and native applications.

Assume the reader is new to AI-assisted software development.

## A. Understanding AI in Software Development

Explain:

- What AI is.
- What generative AI is.
- What Large Language Models (LLMs) are.
- How AI coding assistants work.
- What AI agents are.
- How AI agents differ from ordinary chatbots.
- How AI agents interact with files, terminals, browsers, APIs, and development tools.
- What agentic workflows are.
- What context windows and tokens mean.
- What hallucinations are and why verification matters.
- The difference between using AI for advice and giving an agent permission to execute actions.

## B. AI Development Tools and Platforms

Introduce relevant AI development tools and explain their purposes, capabilities, limitations, and appropriate use cases.

Include:

- Google AI Studio.
- Gemini.
- Google Antigravity.
- ChatGPT.
- Claude.
- Claude Code.
- GitHub Copilot.
- Cursor.
- Windsurf.
- OpenAI Codex.
- Hugging Face.
- Ollama.
- Other relevant tools discovered during research.

Distinguish between:

- AI models.
- AI applications.
- Chatbots.
- AI coding assistants.
- AI agents.
- AI agent platforms.
- IDEs.
- Agent skills.
- MCP servers.
- Plugins and integrations.
- Local AI runtimes and model-hosting platforms.

Explain what each platform provides, how developers use it, what development tasks it can assist with, its advantages and limitations, and how it can fit into a development workflow.

Verify current product capabilities and pricing claims against official documentation. Do not claim a tool has a feature unless that feature is supported by reliable evidence.

## C. How AI Agents Work

Explain the general AI agent workflow:

1. Receive a task.
2. Understand the instructions.
3. Analyze the project context.
4. Create a plan.
5. Select appropriate tools.
6. Execute actions.
7. Inspect the results.
8. Run tests.
9. Identify errors.
10. Correct problems.
11. Verify the final result.
12. Report completed work and limitations.

Explain the differences between planning, tool execution, and verification.

Discuss:

- Agent permissions.
- Tool access.
- File access.
- Terminal execution.
- Browser automation.
- Memory and context.
- Skills.
- Project instructions.
- Human approval.
- Multiple agents.
- Agent handoffs.
- Tool errors and recovery.

## D. Prompt Engineering for Software Development

Explain how to write effective prompts for AI coding agents.

Cover:

- Role and responsibilities.
- Project context.
- Clear objectives.
- Scope and limitations.
- Technical requirements.
- Constraints.
- Acceptance criteria.
- Expected deliverables.
- Testing requirements.
- Documentation requirements.
- Verification instructions.

Provide examples of weak prompts versus well-structured prompts.

Show how to create prompts for:

- Project analysis.
- System architecture.
- UI/UX design.
- Frontend development.
- Backend development.
- Database design.
- API development.
- Security reviews.
- Bug fixing.
- Refactoring.
- QA and QC.
- Documentation.
- Deployment.

## E. AI-Assisted Software Development Life Cycle

Explain how AI can be incorporated into every stage of software development.

### Stage 1: Planning

- Understanding the problem.
- Requirements gathering.
- Defining the system scope.
- Identifying users.
- Creating functional and nonfunctional requirements.
- Creating user stories.
- Defining acceptance criteria.

### Stage 2: Research and Architecture

- Evaluating technology stacks.
- Selecting frameworks.
- Designing system architecture.
- Designing database schemas.
- Planning APIs.
- Identifying infrastructure requirements.

### Stage 3: UI/UX Design

- Creating wireframes.
- Developing design systems.
- Generating interface concepts.
- Reviewing layouts.
- Improving accessibility.
- Checking responsive behavior.

### Stage 4: Development

- Project initialization.
- Frontend implementation.
- Backend implementation.
- Database integration.
- API integration.
- Native application implementation.
- Code review.
- Refactoring.

### Stage 5: Testing

- Unit testing.
- Integration testing.
- System testing.
- End-to-end testing.
- UI testing.
- Compatibility testing.
- Performance testing.
- Security testing.
- Regression testing.
- User acceptance testing.

### Stage 6: Documentation

- Architecture documentation.
- API documentation.
- Database documentation.
- Installation guides.
- User manuals.
- Development logs.
- Troubleshooting guides.

### Stage 7: Deployment

- Preparing production builds.
- Configuring hosting.
- Configuring databases.
- Environment configuration.
- CI/CD.
- Deployment validation.
- Mobile and desktop distribution.

### Stage 8: Maintenance

- Monitoring.
- Bug fixing.
- Security updates.
- Dependency updates.
- Performance improvements.
- Feature enhancements.

For every stage, explain:

1. What the developer is responsible for.
2. What the AI agent can do.
3. What information the AI agent needs.
4. What applications, websites, and tools it may use.
5. What outputs it should produce.
6. How the developer should verify its work.

## F. Multi-Agent Development Workflow

Explain how multiple specialized AI agents can collaborate on one project.

For example:

| Agent | Responsibility |
|---|---|
| Project Analyst | Understands the existing project and requirements |
| System Architect | Plans the architecture and technology stack |
| UI/UX Designer | Plans the user interface and user experience |
| Frontend Developer | Implements the frontend |
| Backend Developer | Implements backend logic and APIs |
| Database Specialist | Designs and manages the database |
| Security Analyst | Reviews application security |
| QA Engineer | Tests functionality and identifies defects |
| Documentation Agent | Creates and maintains documentation |
| Code Reviewer | Reviews implementation quality |

Explain:

- Why specialized agents can be useful.
- How tasks should be divided.
- How shared project context should be maintained.
- How dependencies between agents should be managed.
- How conflicting code changes should be prevented.
- How agents should communicate progress and findings.
- Why human review is still necessary.

Include a realistic example of multiple agents collaborating on a small web application. Clarify that these roles are a workflow pattern and do not require a separate AI product for every role.

## G. Practical AI Development Workflow

Create a complete example of how a developer can use an AI coding agent to develop a web application and its corresponding native applications.

Use this hypothetical scenario:

A developer wants to create a system that has:

- A web application.
- A backend API.
- A database.
- An Android application.
- An iOS application.
- A desktop application.

Demonstrate the workflow from an empty project folder to a tested and deployed system.

Include:

- How the developer starts.
- How the project is analyzed.
- How the stack is selected.
- How the architecture is designed.
- How the database is designed and managed.
- How the frontend and backend are implemented.
- How API requests are tested.
- How native applications are created or adapted.
- How development tools such as the IDE, terminal, database client, browser, and design application fit into the workflow.
- How testing is conducted.
- How deployment is performed.
- How documentation is maintained.

Clearly explain which tasks can be delegated to AI and which decisions require human judgment.

## H. AI Agent Project Management and Safety

Explain how to safely allow AI agents to work on software projects.

Discuss:

- Git branches.
- Feature branches.
- Commits.
- Pull requests.
- Backups.
- Checkpoints.
- Code reviews.
- Testing before merging.
- Avoiding destructive commands.
- Limiting file access.
- Managing credentials.
- Preventing accidental production changes.
- Keeping development logs.
- Reviewing generated code.
- Verifying dependencies and external packages.
- Handling conflicting changes from multiple agents.

Explain why an AI agent should not be blindly trusted to modify an entire project without checkpoints and testing.

## I. Actual Project AI Workflow

Analyze the current project's instructions, configuration files, AI-related resources, and development conventions.

Determine what AI-assisted workflow is currently present or can be inferred from the project.

Explain:

- How an AI agent should understand this project.
- Which files provide important project context.
- Which coding conventions it should follow.
- How it should make changes safely.
- How it should test its work.
- How it should document its changes.
- How it should avoid breaking existing functionality.
- Which development applications and external websites are relevant to its work, based on evidence.

If the project does not contain explicit AI agent instructions, state that clearly and propose a suitable workflow. Do not imply that a proposed workflow is already implemented.

---

# 4. Required Visual Aids and Practical Examples

The document must be educational, not merely a collection of definitions. Use diagrams, tables, flowcharts, code examples, and practical illustrations where they improve understanding.

Include at least the following diagrams:

### Diagram 1: General Web Application Architecture

Show the relationship between:

`User → Frontend → API → Backend → Database`

Include external APIs and other relevant services where appropriate.

### Diagram 2: Web Application Request Lifecycle

Show what happens when a user performs an action in the frontend, how the backend processes the request, how the database responds, and how the result reaches the user interface.

### Diagram 3: Native Application Architecture

Show how a mobile or desktop application communicates with shared backend services and databases. Clearly distinguish application code running on a device from backend code running on a server.

### Diagram 4: Technology Stack Relationship

Show how programming languages, frameworks, libraries, databases, servers, desktop applications, and development tools fit together.

### Diagram 5: Software Development Lifecycle

Show the complete process from planning to deployment and maintenance.

### Diagram 6: AI Agent Workflow

Show how an AI agent receives instructions, analyzes context, plans, uses tools, modifies files, tests results, and reports its work.

### Diagram 7: Multi-Agent Workflow

Show how specialized AI agents collaborate and how a human developer supervises the process.

### Diagram 8: Developer Tools and Websites Workflow

Show where the IDE, AI agent, terminal, Git, GitHub, database server, DBeaver, API client, browser, design tool, hosting platform, and documentation websites fit into the development lifecycle. Use the PostgreSQL and DBeaver relationship as an example, making clear that they perform different roles.

Use Mermaid diagrams when suitable so that they remain editable in Markdown-compatible environments. Ensure all diagrams are syntactically valid and technically accurate. Accompany each diagram with a beginner-friendly explanation.

## Code Examples

When providing code:

- Use simple examples.
- Identify the programming language.
- Explain important lines.
- Explain where the code belongs.
- Explain what the code accomplishes.
- Avoid unexplained abbreviations.
- Avoid unnecessarily complicated examples.
- Use project code when it helps explain the actual architecture.
- Never include real secrets or private credentials.

---

# 5. Teaching and Writing Standards

## A. Beginner-Friendly Explanations

Assume the reader has never developed a complete application.

- Introduce concepts gradually.
- Whenever a technical term appears for the first time, explain it before using it extensively.
- Use real-world analogies where they help clarify difficult concepts.
- For example, explain the frontend as the part of a restaurant that customers interact with, the backend as the kitchen where orders are processed, the database as the system used to store records, and APIs as communication channels between parts of a system.
- Do not overuse analogies. Always connect the analogy back to the actual technical concept.

## B. Technical Accuracy

- Use correct technical terminology.
- Do not confuse languages with frameworks.
- Do not confuse hosting with backend development.
- Do not confuse a database server with a database client such as DBeaver.
- Do not confuse native applications with hybrid applications.
- Do not confuse authentication with authorization.
- Do not confuse AI models with AI agents.
- Do not confuse an IDE with a programming language or framework.
- Do not confuse a website or cloud service with a desktop development application.
- Clearly distinguish what is required from what is optional.
- Explain when there are multiple valid approaches.

## C. Practical Focus

Avoid writing a purely theoretical textbook. Connect explanations to actual software development practices and the current project.

For every major technology or application, explain:

- Why a developer would choose it.
- What alternatives exist.
- What role it plays.
- What it depends on.
- What trade-offs or limitations come with the decision.
- How it connects to the rest of the development environment.

## D. External References and Current Information

Use official documentation whenever possible. Prioritize:

- Official programming language documentation.
- Official framework documentation.
- Official database documentation.
- Official IDE and developer-tool documentation.
- Official cloud-provider documentation.
- Official security documentation.
- Official AI platform documentation.

For current tool capabilities, supported platforms, product names, URLs, and pricing models, verify information against current official sources. Product features and pricing can change.

Include useful reference links at the end of the relevant sections. Check that links are valid and relevant. Do not invent documentation URLs. Clearly identify community resources as community resources rather than official documentation.

---

# 6. Final Deliverable and Documentation Organization

Create a comprehensive Markdown document named:

`STACK_AND_AI_WORKFLOW_GUIDE.md`

Save it in an appropriate documentation folder in the current project.

- If a suitable documentation folder already exists, use it.
- Otherwise, create a dedicated `docs` folder only after confirming that this will not conflict with the existing project structure.
- Do not overwrite an existing document with the same name without first checking it. If one already exists, preserve it and create a safe alternative filename or report the conflict.

The document must have:

1. A proper title.
2. A table of contents with working internal links.
3. An introduction explaining the purpose of the guide.
4. All seven required sections in the exact order specified.
5. Relevant diagrams.
6. Practical examples.
7. Technology comparison tables.
8. Developer application and website directories.
9. A project-specific technology and development-environment inventory.
10. Project-specific analysis supported by file paths or evidence.
11. A glossary cross-reference where useful.
12. A references section containing official documentation links.
13. A beginner's learning roadmap.
14. A conclusion explaining how all the concepts connect.

## Additional Requirement: Beginner's Learning Roadmap

At the end of the document, create a suggested learning sequence for someone who wants to become a developer capable of building web systems and native applications.

Organize it into progressive levels:

- **Level 1: Programming Fundamentals**
- **Level 2: Web Development Fundamentals**
- **Level 3: Frontend Development**
- **Level 4: Backend Development**
- **Level 5: Database Management**
- **Level 6: Servers and Deployment**
- **Level 7: Application Security**
- **Level 8: Native Application Development**
- **Level 9: AI-Assisted Development**
- **Level 10: Professional Software Engineering Practices**

For each level, identify:

- What to learn.
- Why it matters.
- Recommended technologies and applications to study.
- Useful websites and official documentation.
- A practical project or exercise.
- What skills the learner should have before moving to the next level.

Do not make this an unnecessarily rigid learning path. Explain which skills can be learned in parallel and which concepts are prerequisites for others.

---

# 7. Quality Assurance Before Completion

Before considering the documentation complete, perform a quality review.

Check that:

- All seven required sections are present and in the correct order.
- The document is understandable to someone with no software development background.
- Every major concept has an explanation and practical context.
- The current project was actually investigated.
- Project-specific examples match the actual implementation.
- Technologies are correctly categorized.
- Development applications are correctly distinguished from languages, frameworks, databases, and services.
- PostgreSQL and DBeaver are explained as different kinds of tools.
- The actual development environment inventory does not include unsupported assumptions.
- Confirmed, detected, referenced, recommended, and unknown items are clearly distinguished.
- Diagrams accurately represent the architectures they describe.
- Mermaid diagrams render correctly in a compatible Markdown viewer.
- Code examples are syntactically reasonable and properly labeled.
- No credentials or sensitive values have been exposed.
- External links are legitimate and relevant.
- Product capability and pricing claims are appropriately qualified and sourced.
- The document does not contradict itself.
- The learning roadmap follows a sensible progression.
- The distinction between existing project technologies and recommended alternatives is clear.

Do not sacrifice accuracy for document length. The goal is a useful learning resource, not an unnecessarily long list of names.

---

# 8. Final Execution Instructions

Follow this order:

1. Inspect the current project folder.
2. Understand its architecture and technology stack.
3. Gather evidence from relevant files.
4. Identify the development applications, online platforms, and services that can actually be verified.
5. Identify areas where the existing project provides useful examples.
6. Research external technologies and concepts using trustworthy, preferably official, documentation where necessary.
7. Develop the educational content.
8. Create the Markdown document.
9. Review the document for completeness and technical accuracy.
10. Verify that the file was saved successfully and that its internal links and diagrams are valid.

## Important Final Rules

- Do not modify the application's source code.
- Do not install dependencies.
- Do not change project configuration.
- Do not deploy anything.
- Do not assume that the current project's architecture is the only correct architecture.
- Do not limit the educational discussion to technologies already used in the project.
- Use the project as a practical reference while explaining the broader software development ecosystem.
- Clearly label project-specific facts, general technical explanations, and recommendations.
- Do not omit difficult concepts simply because the intended reader is a beginner. Explain them properly instead.
- Do not invent the developer's installed applications or browsing history. If the project folder does not provide evidence, mark the information as unknown and offer clearly labeled examples or recommendations.
- Keep the document organized and navigable. Use tables where they improve comparison, not for long blocks of prose.
- Prefer official sources for technical claims and current product information.

## Final Report to the User

When finished, provide a summary containing:

1. The document created and its exact location.
2. The project technologies identified.
3. The development applications, platforms, and websites that were confirmed or detected.
4. The major topics covered.
5. Any project areas or installed applications that could not be verified.
6. Any limitations encountered during the investigation.

**The final result should feel like a carefully written introductory textbook combined with a practical developer's reference guide—not a generic AI-generated list of technologies.**

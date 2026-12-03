QA API Studio
A client-side API testing and integration workbench for QA
engineers.
QA API Studio is a browser-based workspace for creating, organizing,
executing, validating, and documenting REST and SOAP API requests. It is
designed for GitHub Pages deployment, with no application backend and
local-first data storage.
> **Project status:** Product specification / planned implementation\
> **Version:** 1.0\
> **Deployment target:** GitHub Pages\
> **Primary audience:** QA engineers, automation engineers, application
> integrators, and developers
---
Table of Contents
Vision
Key Features
Technology Stack
Architecture
Modules
Storage and Data Portability
Browser and CORS Limitations
Security and Privacy
Getting Started
Development Commands
GitHub Pages Deployment
Suggested Project Structure
Development Roadmap
Acceptance Criteria
Contributing
License
---
Vision
The goal of QA API Studio is to provide a practical, self-contained
workspace for day-to-day API testing and integration work.
Rather than replacing tools such as Postman or SoapUI in every scenario,
QA API Studio focuses on QA workflows that benefit from being available
in one place:
Reusable API requests and collections.
Environment-based configuration.
REST and SOAP request execution.
JSON and XML inspection and comparison.
Assertions and repeatable test scenarios.
Multi-request workflows and data chaining.
Execution history and shareable test reports.
Local data ownership and portable backups.
Key Features
The following capabilities are planned. Features should be marked as
implemented only after they meet their acceptance criteria.
REST client for GET, POST, PUT, PATCH, DELETE, HEAD, and OPTIONS.
Request parameters, headers, authorization, and body editor.
Response viewer for status, headers, body, size, and timing.
Collections and nested folders.
Environments and reusable variables such as `{{baseUrl}}`.
SOAP client with XML request and response support.
JSON formatter, validator, explorer, and comparison.
XML formatter, validator, and comparison.
JWT payload decoder (without claiming signature verification).
Assertion builder for HTTP status, response time, JSON, XML, and
headers.
Test scenarios and suites.
Request chaining between test steps.
Execution history.
HTML, JSON, CSV, and XLSX reporting/export options.
Code generation for cURL, JavaScript Fetch, Python Requests,
PowerShell, and Java HttpClient.
Import and export, including planned Postman Collection v2.1
compatibility.
Hebrew and English interface, including RTL and LTR layouts.
Dark and light themes.
Future optional integration with a locally hosted Ollama instance.
Technology Stack
The proposed stack is:
Area                          Technology
---
UI framework                  React
Language                      TypeScript
Build tool                    Vite
Styling                       Tailwind CSS
UI components                 shadcn/ui
Icons                         Lucide
State management              Zustand
Small preferences             LocalStorage
Structured application data   IndexedDB
Code editor                   Monaco Editor
JSON comparison               jsondiffpatch (or equivalent)
Charts                        Recharts
Spreadsheet export            SheetJS
Unit/component tests          Vitest
Browser tests                 Playwright
Hosting                       GitHub Pages
Use compatible, maintained package versions and document any
substitutions.
Architecture
QA API Studio is a static single-page application.
No application backend.
No server-side database.
No mandatory cloud service.
No user account system.
API requests are sent directly from the user's browser to the target
API.
Application data is stored in the current browser profile.
The app is built into static assets and deployed to GitHub Pages.
Keep the application modular. Separate presentation components, business
logic, request execution, test execution, and persistence services.
Storage responsibilities
LocalStorage - Theme and language preferences. - UI preferences. -
Small application settings.
IndexedDB - Collections and requests. - Environments and
variables. - Test suites and scenarios. - Execution results and
history. - Larger saved data.
Do not treat browser storage as a secure vault or as a durable backup.
Modules
---
Module                              Responsibility
---
Dashboard                           Activity overview, recent requests,
recent runs, pass/fail summaries
Request Builder                     Compose and send HTTP requests
Collections                         Organize requests into collections
and folders
Environments                        Manage base URLs and reusable
variables
SOAP Client                         Compose and execute SOAP/XML
requests
JSON & XML Tools                    Format, validate, inspect, and
compare payloads
Test Runner                         Execute scenarios and test suites
Assertions                          Validate response status, headers,
timing, and payload values
Request Chaining                    Extract values from one response
and use them in later requests
History                             Review and restore previous request
executions
Reports                             Generate execution summaries and
detailed reports
Code Generator                      Convert requests into common code
examples
Settings & Backup                   Manage preferences, import, export,
and restore
REST Request Builder
Supported methods: - GET - POST - PUT - PATCH - DELETE - HEAD - OPTIONS
Request configuration: - URL and query parameters. - Authorization: No
Auth, Basic, Bearer Token, API Key, and custom headers. - Headers. -
Body: none, JSON, XML, text, form data, and URL-encoded data. -
Environment variable substitution. - Save and reuse requests.
Response information: - HTTP status. - Response duration. - Response
size when available. - Content type. - Accessible response headers. -
Pretty and raw body views. - Error details when the browser exposes
them.
Collections and Environments
Collections organize requests by product, project, service, or business
process. Collections may contain folders and reusable requests.
Environments provide variables such as:
``` text
{{baseUrl}}
{{token}}
{{customerId}}
```
Example:
``` text
{{baseUrl}}/api/customers/{{customerId}}
```
Secret values should be masked in the UI and excluded from exports and
reports by default.
SOAP Client
Planned SOAP capabilities: - SOAP 1.1 and SOAP 1.2 request templates. -
XML request editor. - SOAPAction and custom headers. - XML response
formatting. - SOAP Fault inspection. - Saved request templates. - Future
local WSDL file parsing.
Remote WSDL retrieval is subject to browser CORS restrictions.
JSON and XML Tools
Planned tools: - JSON formatting and minification. - JSON validation. -
JSONPath query exploration. - Structural JSON comparison. - XML
formatting and validation. - XML comparison. - JWT header and payload
decoding.
JWT decoding is informational only. It does not validate token
signatures or establish that a token is trusted.
Test Runner and Assertions
Test suites contain scenarios, and scenarios contain ordered steps.
Supported assertion categories should include: - HTTP status code. -
Response time. - Response headers. - JSON property existence, value,
type, and array length. - XML XPath existence and value.
Each run should record its status, duration, step results, and assertion
results.
Request Chaining
A test step may extract a value from its response and make it available
to later steps.
Example: 1. Create a customer. 2. Extract `customerId` from the
response. 3. Call the customer details endpoint using `{{customerId}}`.
4. Validate the returned customer.
Runtime variables must be scoped to the current run unless the user
explicitly chooses to persist them.
Storage and Data Portability
All application data should remain in the user's browser.
Required capabilities: - Automatic saving after relevant changes. - Full
JSON export. - JSON import with schema validation. - Import preview
before applying changes. - Merge and replace options. - Conflict
handling for duplicate IDs. - Backup before destructive replacement. -
Data schema versioning and migration support. - Clear indication of
storage or quota errors.
Clearing browser site data may permanently remove local application
data. Users should export backups regularly.
No synchronization between browsers, devices, or team members is
provided by this architecture.
Browser and CORS Limitations
Because requests are sent directly from the browser, the target API must
permit the app's origin through its CORS configuration.
A request may fail even when the API is available if: - The server does
not allow the page's origin. - A preflight OPTIONS request is
rejected. - Required headers are not exposed to browser JavaScript. -
The browser blocks mixed-content or otherwise insecure requests. - The
target service requires network access unavailable to the browser.
The application must explain browser-level network failures clearly. It
must not claim that every failure is definitely a CORS issue when the
browser does not expose enough detail.
Do not implement a public proxy or another workaround intended to
bypass CORS. If an API does not support browser access, use an
approved server-side integration or an approved local testing tool
outside this client-only application.
Security and Privacy
Security requirements: - Never hardcode API keys, passwords, or tokens
in source code. - Never commit secrets to Git. - Mask secret values in
the interface. - Exclude secrets from logs, history, reports, and
exports by default. - Warn users before exporting sensitive
configuration. - Do not send application data to analytics or telemetry
services. - Do not transmit data to external AI services. - Render API
responses as text or safely sanitized content; never execute response
HTML or scripts. - Treat imported files and API responses as untrusted
input. - Validate imported data and enforce reasonable size limits. - Do
not use `eval` or `Function` to execute user scripts. - If custom
scripts are introduced later, run them in a properly isolated,
restricted environment with timeouts and no access to browser storage or
application secrets.
Browser-local storage is not encrypted secret storage. Anyone with
access to the same browser profile may be able to inspect it. Do not
store production credentials or sensitive organizational data unless the
organization's security requirements explicitly permit it.
Getting Started
The following commands describe the intended development setup. They
assume Node.js and npm are installed.
1. Clone the repository
``` bash
git clone https://github.com/<YOUR-ORG-OR-USER>/qa-api-studio.git
cd qa-api-studio
```
2. Install dependencies
``` bash
npm install
```
3. Start the development server
``` bash
npm run dev
```
Open the local URL printed by Vite in the terminal.
4. Build for production
``` bash
npm run build
```
5. Preview the production build
``` bash
npm run preview
```
> These commands assume the project has been scaffolded and the
> corresponding npm scripts have been configured. They are not a
> substitute for implementing the application.
Development Commands
Recommended `package.json` scripts:
``` json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:e2e": "playwright test",
    "lint": "eslint ."
  }
}
```
Add or adjust scripts to match the final project configuration.
GitHub Pages Deployment
The application must support deployment under a GitHub Pages project
path, not only at the domain root.
For a repository named `qa-api-studio`, configure Vite's `base` value to
match the published path, for example:
``` ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  base: "/qa-api-studio/"
});
```
For a user or organization site deployed at the root, use `/` instead.
Recommended deployment workflow: 1. Install dependencies. 2. Run type
checking and tests. 3. Build the static application. 4. Publish the
`dist` directory using GitHub Actions. 5. Verify the published site,
refresh behavior, and asset paths.
Use a GitHub Actions workflow with the official Pages deployment
permissions and actions. Do not commit generated secrets or environment
credentials.
Suggested Project Structure
``` text
qa-api-studio/
├── public/
│   └── icons/
├── src/
│   ├── app/
│   │   ├── App.tsx
│   │   └── routes.tsx
│   ├── components/
│   │   ├── layout/
│   │   ├── common/
│   │   ├── editors/
│   │   └── tables/
│   ├── modules/
│   │   ├── dashboard/
│   │   ├── request-builder/
│   │   ├── collections/
│   │   ├── environments/
│   │   ├── soap-client/
│   │   ├── json-tools/
│   │   ├── xml-tools/
│   │   ├── test-runner/
│   │   ├── assertions/
│   │   ├── history/
│   │   ├── reports/
│   │   └── settings/
│   ├── services/
│   │   ├── api/
│   │   ├── storage/
│   │   ├── import-export/
│   │   ├── parser/
│   │   └── test-engine/
│   ├── store/
│   ├── hooks/
│   ├── types/
│   ├── utils/
│   └── styles/
├── tests/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```
Development Roadmap
Phase 1 --- MVP
Deliver a usable REST API client: - Application shell and dashboard. -
Request Builder. - HTTP methods, parameters, headers, authorization, and
body. - Response viewer. - Collections. - Environments and variable
substitution. - JSON formatter and validator. - Local persistence. -
JSON import and export. - Hebrew/English and RTL/LTR support. - GitHub
Pages deployment.
Exit criteria: A user can create, save, send, inspect, and restore a
request after refreshing the browser.
Phase 2 --- Advanced API Testing
SOAP client.
XML tools.
JSON and XML comparison.
Assertions.
Test scenarios and suites.
Test runner.
Request chaining.
Execution history.
Exit criteria: A user can run a multi-request scenario, validate its
results, and review the execution report.
Phase 3 --- QA Automation
Controlled pre-request and test scripts.
Dynamic variables.
Regression test execution.
Code generation.
Advanced reporting.
Postman Collection import.
Exit criteria: A user can build and rerun a reusable test suite and
export its results.
Phase 4 --- Advanced Features
Local WSDL parsing.
Advanced JSONPath.
Environment comparison.
Reusable templates.
Advanced history and storage management.
Optional local Ollama integration.
Exit criteria: The application provides a broader local-first API
and integration testing workspace.
Acceptance Criteria
A release should not be considered complete until the relevant
requirements below pass.
Request Builder
[ ] Create and edit a request.
[ ] Select supported HTTP methods.
[ ] Configure query parameters and headers.
[ ] Configure authorization.
[ ] Send JSON, XML, text, and supported form bodies.
[ ] Display response status, body, and available metadata.
[ ] Save and restore requests.
Collections
[ ] Create, rename, and delete collections.
[ ] Create folders and organize requests.
[ ] Duplicate and move requests.
[ ] Import and export collection data.
Environments
[ ] Create and switch environments.
[ ] Substitute variables in URLs, headers, and bodies.
[ ] Detect missing variables.
[ ] Mask secret values.
Data and Backup
[ ] Data survives a browser refresh.
[ ] Export a valid backup.
[ ] Import a valid backup.
[ ] Reject malformed or unsupported backup files safely.
[ ] Preserve existing data if an import fails.
[ ] Warn users about storage errors and destructive actions.
Test Runner
[ ] Create scenarios and steps.
[ ] Execute steps in order.
[ ] Evaluate assertions.
[ ] Display Passed, Failed, Skipped, and Error states.
[ ] Store execution results.
[ ] Export a report.
Deployment
[ ] Build successfully.
[ ] Deploy to GitHub Pages.
[ ] Load assets under the repository path.
[ ] Refresh supported routes successfully.
[ ] Operate without an application backend.
[ ] Keep secrets out of source code and published assets.
Contributing
Contributions should preserve the client-only architecture and the
security requirements in this document.
Before submitting a change: 1. Keep modules and services separated. 2.
Add or update automated tests. 3. Run linting, tests, and the production
build. 4. Verify RTL and LTR layouts where relevant. 5. Verify data
migration and backup compatibility when changing stored schemas. 6.
Update this README when functionality or setup instructions change.
License
Choose and add a license before distributing the project publicly. Until
a license is added, do not assume that the source is available for
unrestricted reuse.

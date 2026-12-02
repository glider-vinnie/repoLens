# RepoLens

<p align="center">
  <img src="./public/repolens-logo.png" alt="RepoLens logo" width="720" />
</p>

*Turn an unfamiliar public GitHub repository into a practical starting point for contribution.*

[![Next.js 16.3.8](https://img.shields.io/badge/Next.js-16.3.8-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React 19.2.8](https://img.shields.io/badge/React-19.2.8-61DAFB?logo=react&logoColor=111827)](https://react.dev/)
[![TypeScript 5.9.3](https://img.shields.io/badge/TypeScript-5.9.3-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS 4.3.3](https://img.shields.io/badge/Tailwind_CSS-4.3.3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

[Use the live deployment](https://repo-lens-ai-app.vercel.app/) · [Source repository](https://github.com/glider-vinnie/repoLens)

## Overview

RepoLens is a web application for developers approaching a public GitHub project for the first time. Given a repository URL or an <code>owner/repo</code> reference, it gathers repository metadata, selected source context, open issues, and dependency manifests, then presents a focused contributor dashboard.

The dashboard combines repository orientation with actionable contribution signals: an architecture view, generated documentation, starter-task suggestions, lightweight code-quality findings, dependency status, a README audit, and a contributor guide. This keeps the early discovery work—usually scattered across a README, the file tree, issues, and package manifests—in one navigable view.

RepoLens is intentionally an analysis and onboarding aid, not a full code scanner or security product. Its findings are based on repository metadata, a bounded source sample, and lightweight static rules; they should be reviewed alongside the repository itself.

## Why

Open-source contribution has a discovery problem. Before a developer can make a useful change, they need to understand the project’s purpose, locate the relevant code, learn its conventions, and find an issue that is both real and approachable. A well-maintained repository can still make that path time-consuming because the relevant information lives in several places and is written for different audiences.

RepoLens shortens that first pass. It surfaces the project’s shape, likely entry points, maintainer-labelled beginner issues, dependency state, and contributor setup in one workflow. When a repository has sparse documentation or no starter issues, it provides clearly labelled heuristic suggestions rather than pretending to have complete knowledge of the codebase.

## What it does

| Capability | Details |
| --- | --- |
| Repository intake | Accepts <code>owner/repo</code>, a GitHub URL, or a URL ending in <code>.git</code>. The landing page removes query strings, fragments, and a trailing slash before navigating to the analysis view. |
| Repository overview | Displays GitHub metadata such as description, stars, forks, open issues, language, license, topics, default branch, and last-push time. It also derives a technology list from the repository tree. |
| Architecture view | Maps top-level directories to likely responsibilities, identifies likely entry points, provides a request/execution flow, and renders Mermaid diagram output in the browser. |
| Generated documentation | Produces a concise project overview, workflow explanation, module summary, and configuration notes. The rendered Markdown can be copied or downloaded. |
| Contributor discovery | Uses open GitHub issues with contributor-friendly labels when present. If there are fewer than four, it adds labelled heuristic suggestions with files to inspect and step-by-step starting points. |
| Bug and quality signals | Surfaces open issues with bug-like labels and scans fetched source context for TODO/FIXME markers, empty <code>catch</code> blocks, <code>eval</code>, likely hard-coded secrets, and production <code>console.log</code> calls. |
| Dependency audit | Reads <code>package.json</code> and <code>requirements.txt</code>, then checks the first 30 supported dependencies against the npm registry or PyPI. Results distinguish production and development dependencies and flag major/minor version gaps. |
| README audit | Scores eight documented checks, including title, setup, usage examples, badges, visual media, contribution guidance, and license information. It provides targeted suggestions and a copyable starter snippet. |
| Contributor guide | Builds setup commands, verification guidance, task-selection advice, and a pull-request checklist from the analysed repository’s files and package scripts. |
| Exports and recovery | Downloads generated documentation or a combined Markdown report. Individual analysis errors are shown in their own dashboard section so the remaining results can still be used. |

## Architecture

RepoLens is a single Next.js application. It does not contain a separate backend service, database, migration system, authentication flow, or authorization layer.

| Layer | Responsibility | Communication and engineering choice |
| --- | --- | --- |
| App Router UI | The landing page collects a repository reference; the analysis page hosts loading, retry, error, and dashboard states. | Client components use Next.js routing to move from <code>/</code> to <code>/analyze?repo=…</code>. The dashboard is tabbed, so users can focus on one analysis area at a time. |
| Client data layer | Starts the analysis request and manages browser-local results. | <code>useAnalysis</code> sends JSON to the internal API, aborts the client request after 90 seconds, and keeps completed results in <code>sessionStorage</code> for the current browser session. |
| API route | Validates request presence and invokes the server-side analyser. | <code>POST /api/analyze</code> is the only application API route. It accepts <code>repoUrl</code> or <code>url</code> and sets a 60-second route duration. |
| Analysis orchestrator | Normalizes the input, checks the server cache, gathers repository data, and produces independent result sections. | The analyser runs eight generators with <code>Promise.allSettled</code>, allowing one failed section to be reported without discarding the rest of the analysis. |
| GitHub data access | Fetches the repository metadata, README, <code>package.json</code>, <code>requirements.txt</code>, file tree, selected source files, and open issues. | Uses the GitHub REST and raw-content endpoints. A <code>GITHUB_TOKEN</code> is optional, but improves the available GitHub API quota. |
| Enrichment and registries | Builds documentation/architecture insights and checks dependency versions. | An OpenAI-compatible chat-completions endpoint is optional; deterministic fallbacks are returned when it is unavailable. Dependency checks query npm and PyPI directly. |
| Caching | Avoids repeating the same analysis within common use windows. | The server uses an in-memory <code>Map</code> with a one-hour TTL; the browser uses <code>sessionStorage</code>. Neither is persistent shared storage. |

~~~mermaid
flowchart LR
  U[Developer] --> H[Home page]
  H -->|owner/repo or GitHub URL| A[Analysis page]
  A --> C[useAnalysis client hook]
  C -->|POST /api/analyze| R[Next.js route handler]
  R --> O[Analysis orchestrator]
  O --> M{1-hour in-memory cache}
  M -->|hit| R
  M -->|miss| G[GitHub REST and raw-content APIs]
  G --> O
  O --> X[Parallel analysis generators]
  X --> L[Optional OpenAI-compatible API]
  X --> P[npm registry and PyPI]
  X --> R
  R --> C
  C --> D[Dashboard and sessionStorage cache]
~~~

### Analysis boundaries

The GitHub tree is limited to 500 file paths. Raw file content is capped at 12,000 characters, and the analyser fetches at most five candidate source files in addition to the README and dependency manifests. These limits keep each request bounded, but mean the dashboard is a high-level guide rather than a complete repository index.

## Key workflows

### Analyse a repository

1. The developer enters a public repository as <code>owner/repo</code> or a GitHub URL.
2. The landing page normalizes common URL variations and routes to <code>/analyze?repo=&lt;owner&gt;/&lt;repo&gt;</code>.
3. <code>useAnalysis</code> checks the browser’s session cache; if no cached result exists, it posts both <code>url</code> and <code>repoUrl</code> fields to <code>/api/analyze</code>.
4. The API route calls <code>analyzeRepository</code>. The server cache is checked by normalized owner/repository name before any upstream request is made.
5. On a cache miss, RepoLens fetches GitHub metadata, the recursive file tree, README, dependency manifests, open issues, and a small set of candidate source files.
6. Overview, architecture, documentation, starter issues, bug findings, dependencies, README scoring, and contributor guidance run concurrently.
7. The client renders the completed sections. It can still display successful sections when another generator reports an isolated error.

### Build documentation and architecture insight

1. RepoLens derives a baseline view from metadata and the file tree: known technologies, top-level folders, potential entry points, and standard documentation sections.
2. When <code>AI_API_KEY</code> or <code>OPENAI_API_KEY</code> is configured, it sends bounded prompts to the configured OpenAI-compatible <code>/chat/completions</code> endpoint for the overview, architecture, and documentation sections.
3. The response must be JSON. If the API key is absent, the request fails, or the response cannot be parsed, RepoLens keeps the deterministic fallback instead of failing the analysis.
4. The dashboard renders the architecture chart with Mermaid and displays generated documentation as GitHub-flavored Markdown.

### Audit dependencies and quality signals

1. Dependency parsing reads npm dependencies and devDependencies from <code>package.json</code>, plus version-pinned entries from <code>requirements.txt</code>.
2. The first 30 supported dependencies are checked in batches against npm or PyPI. RepoLens compares their numeric version components and categorizes the result as <code>ok</code>, <code>minor-behind</code>, <code>major-behind</code>, or <code>unknown</code>.
3. The quality scan combines GitHub issues labelled with terms such as “bug” or “defect” with lightweight checks over fetched files.
4. Results link back to GitHub where a repository URL and file location are available; they are prompts for review, not verified defects or vulnerability findings.

## Tech stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| Frontend | Next.js 16.3.8, React 19.2.8, TypeScript 5.9.3 | App Router pages, client interactions, typed analysis contracts, and the dashboard. |
| Styling | Tailwind CSS 4.3.3, PostCSS | Responsive application styling. |
| Content and visualization | react-markdown 10.1.0, remark-gfm 4.0.1, Mermaid 12.1.0 | Generated Markdown rendering and client-side architecture diagrams. |
| Interface | Lucide React 1.51.0, clsx 2.1.1 | Icons and conditional class composition. |
| Application API | Next.js route handlers | The internal <code>POST /api/analyze</code> endpoint. |
| External data | GitHub REST API and raw-content URLs | Repository metadata, files, tree data, and issues. |
| Dependency sources | npm registry, PyPI JSON API | Latest package-version lookups. |
| Optional AI | OpenAI-compatible chat-completions API | JSON-formatted enrichment for overview, architecture, and documentation. |
| Storage | In-memory Map, browser sessionStorage | One-hour server cache and per-browser-session result cache; no database is implemented. |
| Deployment | Vercel live deployment | The public application is available at [https://repo-lens-ai-app.vercel.app/](https://repo-lens-ai-app.vercel.app/). |

## Project structure

~~~text
repoLens/
├── app/
│   ├── api/analyze/route.ts    # POST analysis endpoint
│   ├── analyze/page.tsx        # Analysis page and recovery states
│   ├── page.tsx                # Repository intake and feature overview
│   └── layout.tsx              # App metadata and global shell
├── components/
│   ├── Dashboard.tsx           # Tabs, summary cards, and Markdown-report export
│   ├── useAnalysis.ts          # Client request, timeout, and session cache
│   ├── MermaidDiagram.tsx      # Client-side Mermaid renderer
│   └── sections/               # Dashboard views for each analysis result
├── lib/
│   ├── analyzer.ts             # Cache-aware orchestration of analysis generators
│   ├── github.ts               # GitHub input parsing and data collection
│   ├── ai.ts                   # Heuristic, AI, dependency, and audit generators
│   ├── cache.ts                # One-hour in-memory cache
│   ├── types.ts                # Shared analysis response contracts
│   └── mock.ts                 # Built-in Express demo result
├── public/                     # Static Next.js assets
├── .env.example                # Optional GitHub and AI configuration
└── package.json                # npm scripts and dependencies
~~~

## Getting started

### Prerequisites

- Node.js 20.9 or later (required by Next.js 16.3.8)
- npm
- Optional: a GitHub personal access token for greater GitHub API capacity
- Optional: credentials for an OpenAI-compatible chat-completions API

### Local setup

~~~bash
git clone https://github.com/glider-vinnie/repoLens.git
cd repoLens
npm ci
~~~

Create the local environment file:

~~~bash
# macOS/Linux
cp .env.example .env.local

# PowerShell
Copy-Item .env.example .env.local
~~~

Fill in only the optional values you need, then run the development server:

~~~bash
npm run dev
~~~

Open [http://localhost:3000](http://localhost:3000) in a browser.

### npm scripts

| Command | Purpose |
| --- | --- |
| <code>npm run dev</code> | Starts the Next.js development server. |
| <code>npm run lint</code> | Runs ESLint using the repository’s Next.js and TypeScript configuration. |
| <code>npm run build</code> | Creates a production Next.js build. |
| <code>npm run start</code> | Serves a completed production build. |

There is currently no automated test script in <code>package.json</code>.

## Environment variables

| Variable | Description |
| --- | --- |
| <code>GITHUB_TOKEN</code> | Optional GitHub personal access token. When present, RepoLens sends it as a bearer token to GitHub; it is useful for avoiding unauthenticated API rate limits. |
| <code>AI_API_KEY</code> | Optional key for the OpenAI-compatible chat-completions endpoint. Enables AI enrichment for overview, architecture, and generated documentation. |
| <code>OPENAI_API_KEY</code> | Optional alternative to <code>AI_API_KEY</code>; the source checks <code>AI_API_KEY</code> first, then this variable. |
| <code>AI_BASE_URL</code> | Optional OpenAI-compatible API base URL. Defaults to <code>https://api.openai.com/v1</code>. |
| <code>AI_MODEL</code> | Optional chat-completions model name. Defaults to <code>gpt-4o-mini</code>. |

Do not commit <code>.env.local</code> or credential values. The repository ignores local environment files and includes only <code>.env.example</code>.

## API reference

RepoLens exposes one application endpoint. Authentication is not implemented; upstream API access is controlled through optional server-side environment variables.

| Method | Endpoint | Description |
| --- | --- | --- |
| <code>POST</code> | <code>/api/analyze</code> | Creates or returns a cached analysis for a public GitHub repository. Accepts either <code>repoUrl</code> or <code>url</code> in the JSON body. The special value <code>demo</code> returns the built-in Express demonstration result. |

Example request:

~~~bash
curl -X POST http://localhost:3000/api/analyze \
  -H "Content-Type: application/json" \
  -d '{"repoUrl":"vercel/next.js"}'
~~~

The endpoint returns the repository metadata, available analysis sections, an <code>errors</code> object for global or section-specific failures, and a <code>generatedAt</code> timestamp. A missing repository value returns <code>400</code>; unexpected handler errors return <code>500</code>. Repository lookup and rate-limit problems are represented in the normal analysis envelope through <code>errors.global</code>.

## Deployment

The current live deployment is [https://repo-lens-ai-app.vercel.app/](https://repo-lens-ai-app.vercel.app/).

The repository does not include a <code>vercel.json</code>, Dockerfile, Compose file, CI workflow, or other infrastructure-as-code definition. To configure another deployment, use a Next.js-compatible host and set the optional environment variables described above in that host’s secret/environment settings. Production-specific deployment settings are not versioned in this repository.

## Current scope

- Analyses are limited to public GitHub repositories accessible to the configured GitHub API credentials.
- Results are cached only in process memory and the current browser session; there is no persistent history, shared workspace, account, or database.
- The dependency audit supports npm and <code>requirements.txt</code>/PyPI inputs. Other package ecosystems are not parsed by the current implementation.
- Static findings and generated suggestions are assistance for review, not security guarantees, test results, or maintainer-approved issues.

## Contributing

Issues and focused pull requests are welcome. Before opening a pull request, use the repository scripts to inspect the current codebase:

~~~bash
npm run lint
npm run build
~~~

Please include the intent of the change and any relevant repository or issue context in the pull request description.

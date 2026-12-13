# QueryIntel
A multi-interface URL discovery and collection tool powered by search engine queries with Rust.

QueryIntel is a search engine reconnaissance and URL discovery tool designed to collect, validate, deduplicate, and organize URLs discovered through search engine results.

Built with a focus on cybersecurity reconnaissance, research, and web asset discovery, SerpScope aims to provide a unified workflow through three interfaces:

- **Google Apps Script** — Collect and organize search results directly in Google Sheets.
- **CLI** — Run reconnaissance workflows from Linux and Windows terminals.
- **Local Web UI** — Manage queries, monitor collection progress, and explore discovered URLs through a browser-based interface.

> **Project status: Early development / Planning**
>
> The initial Google Apps Script prototype exists. The Rust CLI and local web interface are planned and have not yet been implemented.

---

## Features

### Planned Core Features

- Multiple search queries in one collection project.
- Search engine results collection through supported providers.
- Automatic pagination.
- Exact-hostname filtering.
- URL normalization and validation.
- URL deduplication.
- Discovery source tracking.
- Collection progress tracking.
- Pause, resume, and stop controls.
- Automatic retry for temporary request failures.
- Configurable pagination limits.
- Export results to CSV and JSON.
- Persistent local storage using SQLite.

### Planned Interfaces

| Interface | Description | Status |
|---|---|---|
| Google Apps Script | Google Sheets-based collection workflow | Prototype |
| CLI | Terminal-based collection and management | Planned |
| Local Web UI | Browser-based local dashboard | Planned |

---

## Architecture

SerpScope is planned around a shared Rust core engine with multiple user interfaces.

```text
                    SERPSCOPE
                        |
              Shared Core Engine
                     (Rust)
                        |
       +----------------+----------------+
       |                |                |
      CLI           Local Web       Data / Storage
       |                |                |
    Terminal         Browser          SQLite
       |
   Linux / Windows

       Google Apps Script
       Separate JavaScript implementation
       Compatible data model and workflow
```

The core engine will be responsible for:

- Query management
- Search provider integration
- Pagination management
- URL validation
- Hostname filtering
- Deduplication
- Discovery tracking
- Data persistence
- Export functionality

Google Apps Script will remain a separate implementation because it runs in the Google Apps Script environment rather than the Rust runtime.

---

## Installation

### 1. Google Apps Script

The initial prototype uses Google Apps Script and SerpApi.

Planned setup:

1. Create a Google Spreadsheet.
2. Open **Extensions → Apps Script**.
3. Import the SerpScope Apps Script implementation.
4. Configure your SerpApi API key.
5. Add search queries.
6. Start collecting search results.

### 2. CLI

**Planned**

The Rust CLI is intended to support installation through precompiled binaries and Cargo.

Example of the intended workflow:

```bash
serpscope init
serpscope query add "site:example.com"
serpscope collect
serpscope status
serpscope export --format csv
```

These commands describe the planned interface and are not available yet.

### 3. Local Web UI

**Planned**

The local web interface will run a local Rust server and provide a browser-based dashboard.

Example:

```bash
serpscope web
```

The application will then expose a local interface, for example:

```text
http://127.0.0.1:8080
```

The actual command and port will be defined during implementation.

---

## Search Provider

The initial prototype uses **SerpApi** to retrieve Google Search Engine Results Pages (SERPs).

The provider abstraction is intended to make it possible to integrate additional supported search providers in the future.

Provider availability, API requirements, quotas, and pagination limitations depend on each provider.

---

## Data Management

SerpScope is designed to preserve discovery information rather than simply collecting a list of URLs.

Each discovered URL may contain:

| Field | Description |
|---|---|
| URL | Discovered URL |
| Host | Hostname |
| Path | URL path |
| Title | Search result title |
| Snippet | Search result description |
| First Seen | First discovery timestamp |
| Last Seen | Most recent discovery timestamp |
| Categories | Associated query categories |
| Source Queries | Queries that discovered the URL |
| Discovery Count | Number of recorded discoveries |

Duplicate URLs will be stored once in the inventory while retaining their discovery history and source queries.

---

## Example Use Cases

- Website asset discovery through search engines.
- Passive reconnaissance for authorized security assessments.
- Publicly indexed document discovery.
- Search query management for research projects.
- URL inventory creation.
- Search result monitoring and collection.

---

## Project Roadmap

### Phase 1 — Google Apps Script Prototype

- [x] Multi-query management
- [x] SerpApi integration
- [x] Exact-hostname filtering
- [x] URL deduplication
- [x] Source query tracking
- [x] Collection logging
- [x] Automatic pagination prototype

### Phase 2 — Rust Core Engine

- [ ] Initialize Rust workspace
- [ ] Implement search provider abstraction
- [ ] Implement SerpApi integration
- [ ] Implement pagination engine
- [ ] Implement URL normalization and validation
- [ ] Implement exact-hostname filtering
- [ ] Implement deduplication
- [ ] Implement SQLite storage
- [ ] Implement CSV and JSON exports

### Phase 3 — CLI Application

- [ ] Cross-platform Linux and Windows support
- [ ] Query management commands
- [ ] Automatic collection
- [ ] Progress monitoring
- [ ] Pause and resume
- [ ] Export commands
- [ ] Configuration management

### Phase 4 — Local Web Interface

- [ ] Local Rust web server
- [ ] Dashboard
- [ ] Query management UI
- [ ] Collection progress monitoring
- [ ] URL inventory explorer
- [ ] Search and filtering
- [ ] Export interface

### Phase 5 — Project Maturity

- [ ] Automated tests
- [ ] Documentation
- [ ] CI/CD pipeline
- [ ] Release binaries
- [ ] Installation scripts
- [ ] Additional search providers

---

## Security and Responsible Use

SerpScope is intended for legitimate research, website inventory management, and authorized security reconnaissance.

Users are responsible for ensuring that their search queries and subsequent activities comply with applicable laws, provider terms, and the scope of their authorization.

**Important distinctions:**
- Search engine discovery does not establish that a URL is currently accessible.
- A discovered URL is not evidence of a security vulnerability.
- SERP collection is not equivalent to direct website scanning.
- Active HTTP validation or security testing should be treated as a separate operation and performed only with appropriate authorization.
---

## Contributing

Contributions, bug reports, feature requests, and suggestions are welcome.
Before submitting significant changes, please open an issue to discuss the proposed implementation.
---

## License
License: MIT License.
---

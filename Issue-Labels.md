# Issue Labels

This page documents the GitHub Issue label taxonomy for Pathary. Labels help with triage, prioritization, and searchability.

## Purpose

Labels exist to improve:
- **Triage**: Quickly identify what type of issue this is
- **Prioritization**: Understand urgency and impact
- **Searchability**: Filter issues by area, type, or status

## Label Groups

> **View all labels**: [github.com/benjaminmue/pathary/labels](https://github.com/benjaminmue/pathary/labels)

### Type Labels

| Label | Description |
|-------|-------------|
| [<kbd> <br> bug <br> </kbd>](https://github.com/benjaminmue/pathary/labels/bug) | Something isn't working |
| [<kbd> <br> enhancement <br> </kbd>](https://github.com/benjaminmue/pathary/labels/enhancement) | New feature or request |
| [<kbd> <br> documentation <br> </kbd>](https://github.com/benjaminmue/pathary/labels/documentation) | Improvements or additions to documentation |
| [<kbd> <br> security <br> </kbd>](https://github.com/benjaminmue/pathary/labels/security) | Security issues or implementations |
| [<kbd> <br> performance <br> </kbd>](https://github.com/benjaminmue/pathary/labels/performance) | Performance optimization issues |
| [<kbd> <br> refactor <br> </kbd>](https://github.com/benjaminmue/pathary/labels/refactor) | Code quality improvements without new features |
| [<kbd> <br> chore <br> </kbd>](https://github.com/benjaminmue/pathary/labels/chore) | Maintenance tasks (dependencies, tooling, CI) |

### Priority Labels

| Label | Description |
|-------|-------------|
| [<kbd> <br> priority-p0 <br> </kbd>](https://github.com/benjaminmue/pathary/labels/priority-p0) | Critical/Blocker - Must be fixed immediately |
| [<kbd> <br> priority-p1 <br> </kbd>](https://github.com/benjaminmue/pathary/labels/priority-p1) | High priority - Should be addressed soon |
| [<kbd> <br> priority-p2 <br> </kbd>](https://github.com/benjaminmue/pathary/labels/priority-p2) | Medium priority - Normal timeline |
| [<kbd> <br> priority-p3 <br> </kbd>](https://github.com/benjaminmue/pathary/labels/priority-p3) | Low priority - Nice to have |

### Status Labels

| Label | Description |
|-------|-------------|
| [<kbd> <br> status-triage <br> </kbd>](https://github.com/benjaminmue/pathary/labels/status-triage) | Needs initial review and categorization |
| [<kbd> <br> status-ready <br> </kbd>](https://github.com/benjaminmue/pathary/labels/status-ready) | Ready for development |
| [<kbd> <br> status-in-progress <br> </kbd>](https://github.com/benjaminmue/pathary/labels/status-in-progress) | Currently being worked on |
| [<kbd> <br> status-blocked <br> </kbd>](https://github.com/benjaminmue/pathary/labels/status-blocked) | Blocked by dependencies or external factors |
| [<kbd> <br> status-needs-info <br> </kbd>](https://github.com/benjaminmue/pathary/labels/status-needs-info) | Waiting for more information from reporter |

### Area Labels

| Label | Description |
|-------|-------------|
| [<kbd> <br> area-auth <br> </kbd>](https://github.com/benjaminmue/pathary/labels/area-auth) | Authentication & user management |
| [<kbd> <br> area-2fa <br> </kbd>](https://github.com/benjaminmue/pathary/labels/area-2fa) | Two-factor authentication |
| [<kbd> <br> area-email <br> </kbd>](https://github.com/benjaminmue/pathary/labels/area-email) | Email functionality (SMTP, OAuth, notifications) |
| [<kbd> <br> area-admin <br> </kbd>](https://github.com/benjaminmue/pathary/labels/area-admin) | Admin panel & server management |
| [<kbd> <br> area-ui <br> </kbd>](https://github.com/benjaminmue/pathary/labels/area-ui) | User interface & frontend |
| [<kbd> <br> area-movies <br> </kbd>](https://github.com/benjaminmue/pathary/labels/area-movies) | Movie tracking & ratings |
| [<kbd> <br> area-tmdb <br> </kbd>](https://github.com/benjaminmue/pathary/labels/area-tmdb) | TMDB API integration |
| [<kbd> <br> area-database <br> </kbd>](https://github.com/benjaminmue/pathary/labels/area-database) | Database schema & migrations |
| [<kbd> <br> area-docker <br> </kbd>](https://github.com/benjaminmue/pathary/labels/area-docker) | Docker & containerization |
| [<kbd> <br> area-api <br> </kbd>](https://github.com/benjaminmue/pathary/labels/area-api) | API endpoints & integrations |

### Community & Generic Labels

| Label | Description |
|-------|-------------|
| [<kbd> <br> good first issue <br> </kbd>](https://github.com/benjaminmue/pathary/labels/good%20first%20issue) | Good for newcomers |
| [<kbd> <br> help wanted <br> </kbd>](https://github.com/benjaminmue/pathary/labels/help%20wanted) | Extra attention is needed |
| [<kbd> <br> duplicate <br> </kbd>](https://github.com/benjaminmue/pathary/labels/duplicate) | This issue or pull request already exists |
| [<kbd> <br> invalid <br> </kbd>](https://github.com/benjaminmue/pathary/labels/invalid) | This doesn't seem right |
| [<kbd> <br> question <br> </kbd>](https://github.com/benjaminmue/pathary/labels/question) | Further information is requested |
| [<kbd> <br> wontfix <br> </kbd>](https://github.com/benjaminmue/pathary/labels/wontfix) | This will not be worked on |

## Label Requirements

**Every issue MUST have:**
- Exactly **one Type** label
- Exactly **one Priority** label
- At least **one Area** label

**Optional labels:**
- **Severity** labels for security or high-impact issues
- **Status** labels for workflow tracking

## Label Groups

### Type Labels

Choose exactly one:

- `bug` - Something isn't working correctly
- `enhancement` - New feature or request
- `documentation` - Improvements or additions to documentation
- `security` - Security issues or implementations
- `performance` - Performance optimization issues
- `refactor` - Code quality improvements without new features
- `chore` - Maintenance tasks (dependencies, tooling, CI)

### Priority Labels

Choose exactly one:

- `priority-p0` - Critical/Blocker - Must be fixed immediately
- `priority-p1` - High priority - Should be addressed soon
- `priority-p2` - Medium priority - Normal timeline
- `priority-p3` - Low priority - Nice to have

### Area Labels

Choose one or more:

- `area-auth` - Authentication & user management
- `area-2fa` - Two-factor authentication
- `area-email` - Email functionality (SMTP, OAuth, notifications)
- `area-admin` - Admin panel & server management
- `area-ui` - User interface & frontend
- `area-movies` - Movie tracking & ratings
- `area-tmdb` - TMDB API integration
- `area-database` - Database schema & migrations
- `area-docker` - Docker & containerization
- `area-api` - API endpoints & integrations

### Severity Labels (Optional)

Use for security or high-impact issues:

- `severity-critical`
- `severity-high`
- `severity-medium`
- `severity-low`

### Status Labels (Optional)

Track workflow state:

- `status-triage` - Needs initial review and categorization
- `status-ready` - Ready for development
- `status-in-progress` - Currently being worked on
- `status-blocked` - Blocked by dependencies or external factors
- `status-needs-info` - Waiting for more information from reporter

## When to Use Each Label

### Type Guidance

| Label | When to Use |
|-------|-------------|
| `bug` | Application behavior doesn't match expected/documented behavior |
| `enhancement` | Adding new functionality or improving existing features |
| `documentation` | Updates to wiki, README, code comments, or API docs |
| `security` | Security vulnerabilities, hardening, or security features |
| `performance` | Slow queries, page load times, optimization opportunities |
| `refactor` | Code cleanup, architectural improvements, technical debt |
| `chore` | Dependency updates, build tooling, CI/CD, non-user-facing tasks |

### Priority Guidance

| Priority | When to Use | Examples |
|----------|-------------|----------|
| `priority-p0` | Production down, data loss, auth broken, critical security | Database unavailable, login completely broken, XSS vulnerability |
| `priority-p1` | Major features broken, frequent errors, high-impact security | Admin panel 500 errors, OAuth disconnected, CSRF missing |
| `priority-p2` | Important UX issues, non-critical bugs, valuable improvements | Form validation issues, slow page loads, UI inconsistencies |
| `priority-p3` | Polish, minor docs, low-impact refactors | Typos, small UI tweaks, optional features |

### Area Mapping Examples

| Area | Use When Issue Involves... |
|------|---------------------------|
| `area-auth` | Login, session management, password handling, user roles |
| `area-2fa` | TOTP setup, recovery codes, trusted devices, 2FA flows |
| `area-email` | SMTP configuration, OAuth email, email templates, notifications |
| `area-admin` | Admin dashboard, server settings, system health, user management |
| `area-ui` | Bootstrap styling, dark mode, icons, responsive design, JavaScript |
| `area-movies` | Movie pages, popcorn ratings, search, watchlist |
| `area-tmdb` | TMDB API calls, movie data sync, poster images |
| `area-database` | Schema migrations, SQL queries, MySQL/SQLite compatibility |
| `area-docker` | Docker Compose, containerization, deployment configuration |
| `area-api` | REST API endpoints, Plex/Jellyfin/Trakt integration |

## Triage Checklist

When creating or triaging an issue:

1. **Pick Type** - What kind of issue is this? (bug, enhancement, security, etc.)
2. **Pick Priority** - How urgent? (p0, p1, p2, p3)
3. **Pick Area(s)** - Which part of the codebase? (auth, ui, database, etc.)
4. **Add Severity** - If security-related, how severe? (critical, high, medium, low)
5. **Add Status** - Where in the workflow? (triage, ready, in-progress, blocked, needs-info)
6. **Remove conflicting labels** - Ensure only one Type and one Priority

## Examples

### Example 1: Security Vulnerability

**Issue**: "XSS vulnerability in user profile form"

**Labels**:
- Type: `security`
- Priority: `priority-p0` (critical security issue)
- Area: `area-ui`, `area-auth`
- Severity: `severity-critical`
- Status: `status-triage`

### Example 2: Feature Request

**Issue**: "Add email notifications for new ratings"

**Labels**:
- Type: `enhancement`
- Priority: `priority-p2` (nice to have, not urgent)
- Area: `area-email`, `area-movies`
- Status: `status-triage`

### Example 3: Performance Issue

**Issue**: "Movie list page loads slowly with 1000+ movies"

**Labels**:
- Type: `performance`
- Priority: `priority-p1` (impacts user experience significantly)
- Area: `area-movies`, `area-database`
- Status: `status-ready`

### Example 4: Documentation Update

**Issue**: "Add OAuth setup instructions to wiki"

**Labels**:
- Type: `documentation`
- Priority: `priority-p2` (helpful but not blocking)
- Area: `area-email`
- Status: `status-triage`

## Questions?

If you're unsure which labels to apply, add `status-triage` and a maintainer will review and update the labels during triage.

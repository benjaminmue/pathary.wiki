# Issue Labels

This page documents the GitHub Issue label taxonomy for Pathary. Labels help with triage, prioritization, and searchability.

## Purpose

Labels exist to improve:
- **Triage**: Quickly identify what type of issue this is
- **Prioritization**: Understand urgency and impact
- **Searchability**: Filter issues by area, type, or status

## Label Color Legend

> **Note**: Colors are synced to GitHub labels. Each label group uses a consistent color scheme for easy visual identification.

### Type Labels

| Label | Color | Description |
|-------|-------|-------------|
| ![bug](https://img.shields.io/badge/bug-d73a4a?style=flat-square) | `#d73a4a` | Something isn't working |
| ![enhancement](https://img.shields.io/badge/enhancement-0e8a16?style=flat-square) | `#0e8a16` | New feature or request |
| ![documentation](https://img.shields.io/badge/documentation-0075ca?style=flat-square) | `#0075ca` | Improvements or additions to documentation |
| ![security](https://img.shields.io/badge/security-d93f0b?style=flat-square) | `#d93f0b` | Security issues or implementations |
| ![performance](https://img.shields.io/badge/performance-1d76db?style=flat-square) | `#1d76db` | Performance optimization issues |
| ![refactor](https://img.shields.io/badge/refactor-ededed?style=flat-square) | `#ededed` | Code quality improvements |
| ![chore](https://img.shields.io/badge/chore-fef2c0?style=flat-square) | `#fef2c0` | Maintenance tasks |

### Priority Labels

| Label | Color | Description |
|-------|-------|-------------|
| ![priority-p0](https://img.shields.io/badge/priority--p0-b60205?style=flat-square) | `#b60205` | Critical/Blocker |
| ![priority-p1](https://img.shields.io/badge/priority--p1-d93f0b?style=flat-square) | `#d93f0b` | High priority |
| ![priority-p2](https://img.shields.io/badge/priority--p2-fbca04?style=flat-square) | `#fbca04` | Medium priority |
| ![priority-p3](https://img.shields.io/badge/priority--p3-fef2c0?style=flat-square) | `#fef2c0` | Low priority |

### Status Labels

| Label | Color | Description |
|-------|-------|-------------|
| ![status-triage](https://img.shields.io/badge/status--triage-ededed?style=flat-square) | `#ededed` | Needs initial review |
| ![status-ready](https://img.shields.io/badge/status--ready-0e8a16?style=flat-square) | `#0e8a16` | Ready for development |
| ![status-in-progress](https://img.shields.io/badge/status--in--progress-1d76db?style=flat-square) | `#1d76db` | Currently being worked on |
| ![status-blocked](https://img.shields.io/badge/status--blocked-d93f0b?style=flat-square) | `#d93f0b` | Blocked by dependencies |
| ![status-needs-info](https://img.shields.io/badge/status--needs--info-d876e3?style=flat-square) | `#d876e3` | Waiting for more information |

### Area Labels

| Label | Color | Description |
|-------|-------|-------------|
| ![area-auth](https://img.shields.io/badge/area--auth-c2e0c6?style=flat-square) | `#c2e0c6` | Authentication & user management |
| ![area-2fa](https://img.shields.io/badge/area--2fa-bfd4f2?style=flat-square) | `#bfd4f2` | Two-factor authentication |
| ![area-email](https://img.shields.io/badge/area--email-f9d0c4?style=flat-square) | `#f9d0c4` | Email functionality |
| ![area-admin](https://img.shields.io/badge/area--admin-fef2c0?style=flat-square) | `#fef2c0` | Admin panel & server management |
| ![area-ui](https://img.shields.io/badge/area--ui-d4c5f9?style=flat-square) | `#d4c5f9` | User interface & frontend |
| ![area-movies](https://img.shields.io/badge/area--movies-c5def5?style=flat-square) | `#c5def5` | Movie tracking & ratings |
| ![area-tmdb](https://img.shields.io/badge/area--tmdb-ffc107?style=flat-square) | `#ffc107` | TMDB API integration |
| ![area-database](https://img.shields.io/badge/area--database-d876e3?style=flat-square) | `#d876e3` | Database schema & migrations |
| ![area-docker](https://img.shields.io/badge/area--docker-0db7ed?style=flat-square) | `#0db7ed` | Docker & containerization |
| ![area-api](https://img.shields.io/badge/area--api-bfdadc?style=flat-square) | `#bfdadc` | API endpoints & integrations |

### Community & Generic Labels

| Label | Color | Description |
|-------|-------|-------------|
| ![good first issue](https://img.shields.io/badge/good_first_issue-7057ff?style=flat-square) | `#7057ff` | Good for newcomers |
| ![help wanted](https://img.shields.io/badge/help_wanted-008672?style=flat-square) | `#008672` | Extra attention is needed |
| ![duplicate](https://img.shields.io/badge/duplicate-cfd3d7?style=flat-square) | `#cfd3d7` | This issue or pull request already exists |
| ![invalid](https://img.shields.io/badge/invalid-e4e669?style=flat-square) | `#e4e669` | This doesn't seem right |
| ![question](https://img.shields.io/badge/question-d876e3?style=flat-square) | `#d876e3` | Further information is requested |
| ![wontfix](https://img.shields.io/badge/wontfix-ffffff?style=flat-square) | `#ffffff` | This will not be worked on |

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

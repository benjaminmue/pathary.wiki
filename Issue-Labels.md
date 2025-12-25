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
<span style="background-color: #d73a4a; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">bug</span> <span style="background-color: #0e8a16; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">enhancement</span> <span style="background-color: #0075ca; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">documentation</span> <span style="background-color: #d93f0b; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">security</span> <span style="background-color: #1d76db; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">performance</span> <span style="background-color: #ededed; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px; border: 1px solid #ccc;">refactor</span> <span style="background-color: #fef2c0; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">chore</span>

### Priority Labels
<span style="background-color: #b60205; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">priority-p0</span> <span style="background-color: #d93f0b; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">priority-p1</span> <span style="background-color: #fbca04; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">priority-p2</span> <span style="background-color: #fef2c0; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">priority-p3</span>

### Status Labels
<span style="background-color: #ededed; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px; border: 1px solid #ccc;">status-triage</span> <span style="background-color: #0e8a16; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">status-ready</span> <span style="background-color: #1d76db; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">status-in-progress</span> <span style="background-color: #d93f0b; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">status-blocked</span> <span style="background-color: #d876e3; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">status-needs-info</span>

### Area Labels
<span style="background-color: #c2e0c6; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">area-auth</span> <span style="background-color: #bfd4f2; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">area-2fa</span> <span style="background-color: #f9d0c4; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">area-email</span> <span style="background-color: #fef2c0; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">area-admin</span> <span style="background-color: #d4c5f9; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">area-ui</span> <span style="background-color: #c5def5; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">area-movies</span> <span style="background-color: #ffc107; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">area-tmdb</span> <span style="background-color: #d876e3; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">area-database</span> <span style="background-color: #0db7ed; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">area-docker</span> <span style="background-color: #bfdadc; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">area-api</span>

### Community & Generic Labels
<span style="background-color: #7057ff; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">good first issue</span> <span style="background-color: #008672; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">help wanted</span> <span style="background-color: #cfd3d7; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">duplicate</span> <span style="background-color: #e4e669; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">invalid</span> <span style="background-color: #d876e3; color: white; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px;">question</span> <span style="background-color: #ffffff; color: black; padding: 2px 8px; border-radius: 3px; font-family: monospace; font-size: 12px; border: 1px solid #ccc;">wontfix</span>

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

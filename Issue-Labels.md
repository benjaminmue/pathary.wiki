# Issue Labels

This page documents the GitHub Issue label taxonomy for Pathary.

> **📌 [View actual labels with colors →](https://github.com/benjaminmue/pathary/labels)**

## Label Requirements

**Every issue MUST have:**
- Exactly **one Type** label
- Exactly **one Priority** label
- At least **one Area** label

**Optional labels:**
- Status labels for workflow tracking

## Label Groups

### Type Labels

Choose exactly one:

- [bug](https://github.com/benjaminmue/pathary/labels/bug) - Something isn't working correctly
- [enhancement](https://github.com/benjaminmue/pathary/labels/enhancement) - New feature or request
- [documentation](https://github.com/benjaminmue/pathary/labels/documentation) - Improvements or additions to documentation
- <kbd>security</kbd> - Security issues or implementations
- <kbd>performance</kbd> - Performance optimization issues
- <kbd>refactor</kbd> - Code quality improvements without new features
- <kbd>chore</kbd> - Maintenance tasks (dependencies, tooling, CI)

### Priority Labels

Choose exactly one:

- ![priority-p0](priority-p0.svg) - Critical/Blocker - Must be fixed immediately
- <kbd>priority-p1</kbd> - High priority - Should be addressed soon
- <kbd>priority-p2</kbd> - Medium priority - Normal timeline
- <kbd>priority-p3</kbd> - Low priority - Nice to have

### Area Labels

Choose one or more:

- <kbd>area-auth</kbd> - Authentication & user management
- <kbd>area-2fa</kbd> - Two-factor authentication
- <kbd>area-email</kbd> - Email functionality (SMTP, OAuth, notifications)
- <kbd>area-admin</kbd> - Admin panel & server management
- <kbd>area-ui</kbd> - User interface & frontend
- <kbd>area-movies</kbd> - Movie tracking & ratings
- <kbd>area-tmdb</kbd> - TMDB API integration
- <kbd>area-database</kbd> - Database schema & migrations
- <kbd>area-docker</kbd> - Docker & containerization
- <kbd>area-api</kbd> - API endpoints & integrations

### Status Labels (Optional)

- <kbd>status-triage</kbd> - Needs initial review and categorization
- <kbd>status-ready</kbd> - Ready for development
- <kbd>status-in-progress</kbd> - Currently being worked on
- <kbd>status-blocked</kbd> - Blocked by dependencies or external factors
- <kbd>status-needs-info</kbd> - Waiting for more information from reporter

### Community & Generic Labels

- <kbd>good first issue</kbd> - Good for newcomers
- <kbd>help wanted</kbd> - Extra attention is needed
- <kbd>duplicate</kbd> - This issue or pull request already exists
- <kbd>invalid</kbd> - This doesn't seem right
- <kbd>question</kbd> - Further information is requested
- <kbd>wontfix</kbd> - This will not be worked on

## Triage Checklist

When creating or triaging an issue:

1. **Pick Type** - What kind of issue? (bug, enhancement, security, etc.)
2. **Pick Priority** - How urgent? (p0, p1, p2, p3)
3. **Pick Area(s)** - Which part of codebase? (auth, ui, database, etc.)
4. **Add Status** (optional) - Where in workflow? (triage, ready, in-progress, blocked)

## Examples

### Security Vulnerability

**Issue**: "XSS vulnerability in user profile form"

**Labels**: <kbd>security</kbd>, <kbd>priority-p0</kbd>, <kbd>area-ui</kbd>, <kbd>area-auth</kbd>, <kbd>status-triage</kbd>

### Feature Request

**Issue**: "Add email notifications for new ratings"

**Labels**: <kbd>enhancement</kbd>, <kbd>priority-p2</kbd>, <kbd>area-email</kbd>, <kbd>area-movies</kbd>, <kbd>status-triage</kbd>

### Performance Issue

**Issue**: "Movie list page loads slowly with 1000+ movies"

**Labels**: <kbd>performance</kbd>, <kbd>priority-p1</kbd>, <kbd>area-movies</kbd>, <kbd>area-database</kbd>, <kbd>status-ready</kbd>

### Documentation Update

**Issue**: "Add OAuth setup instructions to wiki"

**Labels**: <kbd>documentation</kbd>, <kbd>priority-p2</kbd>, <kbd>area-email</kbd>, <kbd>status-triage</kbd>

## Questions?

If unsure which labels to apply, add <kbd>status-triage</kbd> and a maintainer will review during triage.

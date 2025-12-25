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

- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(215,58,74,0.18);color:hsl(354,66%,77%);border:1px solid hsla(354,66%,77%,0.3);white-space:nowrap;">bug</span> - Something isn't working correctly
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(14,138,22,0.18);color:hsl(124,82%,49%);border:1px solid hsla(124,82%,49%,0.3);white-space:nowrap;">enhancement</span> - New feature or request
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(0,117,202,0.18);color:hsl(205,100%,61%);border:1px solid hsla(205,100%,61%,0.3);white-space:nowrap;">documentation</span> - Improvements or additions to documentation
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(217,63,11,0.18);color:hsl(15,90%,69%);border:1px solid hsla(15,90%,69%,0.3);white-space:nowrap;">security</span> - Security issues or implementations
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(29,118,219,0.18);color:hsl(212,77%,67%);border:1px solid hsla(212,77%,67%,0.3);white-space:nowrap;">performance</span> - Performance optimization issues
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(237,237,237,0.18);color:hsl(0,0%,93%);border:1px solid hsla(0,0%,93%,0.3);white-space:nowrap;">refactor</span> - Code quality improvements without new features
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(254,242,192,0.18);color:hsl(48,97%,87%);border:1px solid hsla(48,97%,87%,0.3);white-space:nowrap;">chore</span> - Maintenance tasks (dependencies, tooling, CI)

### Priority Labels

Choose exactly one:

- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(182,2,5,0.18);color:hsl(359,98%,80%);border:1px solid hsla(359,98%,80%,0.3);white-space:nowrap;">priority-p0</span> - Critical/Blocker - Must be fixed immediately
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(217,63,11,0.18);color:hsl(15,90%,69%);border:1px solid hsla(15,90%,69%,0.3);white-space:nowrap;">priority-p1</span> - High priority - Should be addressed soon
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(251,202,4,0.18);color:hsl(48,97%,50%);border:1px solid hsla(48,97%,50%,0.3);white-space:nowrap;">priority-p2</span> - Medium priority - Normal timeline
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(254,242,192,0.18);color:hsl(48,97%,87%);border:1px solid hsla(48,97%,87%,0.3);white-space:nowrap;">priority-p3</span> - Low priority - Nice to have

### Area Labels

Choose one or more:

- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(194,224,198,0.18);color:hsl(128,33%,82%);border:1px solid hsla(128,33%,82%,0.3);white-space:nowrap;">area-auth</span> - Authentication & user management
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(191,212,242,0.18);color:hsl(215,66%,85%);border:1px solid hsla(215,66%,85%,0.3);white-space:nowrap;">area-2fa</span> - Two-factor authentication
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(249,208,196,0.18);color:hsl(14,82%,87%);border:1px solid hsla(14,82%,87%,0.3);white-space:nowrap;">area-email</span> - Email functionality (SMTP, OAuth, notifications)
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(254,242,192,0.18);color:hsl(48,97%,87%);border:1px solid hsla(48,97%,87%,0.3);white-space:nowrap;">area-admin</span> - Admin panel & server management
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(212,197,249,0.18);color:hsl(257,81%,87%);border:1px solid hsla(257,81%,87%,0.3);white-space:nowrap;">area-ui</span> - User interface & frontend
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(197,222,245,0.18);color:hsl(209,71%,87%);border:1px solid hsla(209,71%,87%,0.3);white-space:nowrap;">area-movies</span> - Movie tracking & ratings
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(255,193,7,0.18);color:hsl(45,100%,51%);border:1px solid hsla(45,100%,51%,0.3);white-space:nowrap;">area-tmdb</span> - TMDB API integration
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(216,118,227,0.18);color:hsl(294,66%,70%);border:1px solid hsla(294,66%,70%,0.3);white-space:nowrap;">area-database</span> - Database schema & migrations
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(13,183,237,0.18);color:hsl(194,90%,50%);border:1px solid hsla(194,90%,50%,0.3);white-space:nowrap;">area-docker</span> - Docker & containerization
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(191,218,220,0.18);color:hsl(184,29%,81%);border:1px solid hsla(184,29%,81%,0.3);white-space:nowrap;">area-api</span> - API endpoints & integrations

### Status Labels (Optional)

- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(237,237,237,0.18);color:hsl(0,0%,93%);border:1px solid hsla(0,0%,93%,0.3);white-space:nowrap;">status-triage</span> - Needs initial review and categorization
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(14,138,22,0.18);color:hsl(124,82%,49%);border:1px solid hsla(124,82%,49%,0.3);white-space:nowrap;">status-ready</span> - Ready for development
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(29,118,219,0.18);color:hsl(212,77%,67%);border:1px solid hsla(212,77%,67%,0.3);white-space:nowrap;">status-in-progress</span> - Currently being worked on
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(217,63,11,0.18);color:hsl(15,90%,69%);border:1px solid hsla(15,90%,69%,0.3);white-space:nowrap;">status-blocked</span> - Blocked by dependencies or external factors
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(216,118,227,0.18);color:hsl(294,66%,70%);border:1px solid hsla(294,66%,70%,0.3);white-space:nowrap;">status-needs-info</span> - Waiting for more information from reporter

### Community & Generic Labels

- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(112,87,255,0.18);color:hsl(249,100%,86%);border:1px solid hsla(249,100%,86%,0.3);white-space:nowrap;">good first issue</span> - Good for newcomers
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(0,134,114,0.18);color:hsl(171,100%,45%);border:1px solid hsla(171,100%,45%,0.3);white-space:nowrap;">help wanted</span> - Extra attention is needed
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(207,211,215,0.18);color:hsl(210,9%,83%);border:1px solid hsla(210,9%,83%,0.3);white-space:nowrap;">duplicate</span> - This issue or pull request already exists
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(228,230,105,0.18);color:hsl(61,71%,66%);border:1px solid hsla(61,71%,66%,0.3);white-space:nowrap;">invalid</span> - This doesn't seem right
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(216,118,227,0.18);color:hsl(294,66%,70%);border:1px solid hsla(294,66%,70%,0.3);white-space:nowrap;">question</span> - Further information is requested
- <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(255,255,255,0.18);color:hsl(0,0%,100%);border:1px solid hsla(0,0%,100%,0.3);white-space:nowrap;">wontfix</span> - This will not be worked on

## Triage Checklist

When creating or triaging an issue:

1. **Pick Type** - What kind of issue? (bug, enhancement, security, etc.)
2. **Pick Priority** - How urgent? (p0, p1, p2, p3)
3. **Pick Area(s)** - Which part of codebase? (auth, ui, database, etc.)
4. **Add Status** (optional) - Where in workflow? (triage, ready, in-progress, blocked)

## Examples

### Security Vulnerability

**Issue**: "XSS vulnerability in user profile form"

**Labels**: <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(217,63,11,0.18);color:hsl(15,90%,69%);border:1px solid hsla(15,90%,69%,0.3);white-space:nowrap;">security</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(182,2,5,0.18);color:hsl(359,98%,80%);border:1px solid hsla(359,98%,80%,0.3);white-space:nowrap;">priority-p0</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(212,197,249,0.18);color:hsl(257,81%,87%);border:1px solid hsla(257,81%,87%,0.3);white-space:nowrap;">area-ui</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(194,224,198,0.18);color:hsl(128,33%,82%);border:1px solid hsla(128,33%,82%,0.3);white-space:nowrap;">area-auth</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(237,237,237,0.18);color:hsl(0,0%,93%);border:1px solid hsla(0,0%,93%,0.3);white-space:nowrap;">status-triage</span>

### Feature Request

**Issue**: "Add email notifications for new ratings"

**Labels**: <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(14,138,22,0.18);color:hsl(124,82%,49%);border:1px solid hsla(124,82%,49%,0.3);white-space:nowrap;">enhancement</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(251,202,4,0.18);color:hsl(48,97%,50%);border:1px solid hsla(48,97%,50%,0.3);white-space:nowrap;">priority-p2</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(249,208,196,0.18);color:hsl(14,82%,87%);border:1px solid hsla(14,82%,87%,0.3);white-space:nowrap;">area-email</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(197,222,245,0.18);color:hsl(209,71%,87%);border:1px solid hsla(209,71%,87%,0.3);white-space:nowrap;">area-movies</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(237,237,237,0.18);color:hsl(0,0%,93%);border:1px solid hsla(0,0%,93%,0.3);white-space:nowrap;">status-triage</span>

### Performance Issue

**Issue**: "Movie list page loads slowly with 1000+ movies"

**Labels**: <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(29,118,219,0.18);color:hsl(212,77%,67%);border:1px solid hsla(212,77%,67%,0.3);white-space:nowrap;">performance</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(217,63,11,0.18);color:hsl(15,90%,69%);border:1px solid hsla(15,90%,69%,0.3);white-space:nowrap;">priority-p1</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(197,222,245,0.18);color:hsl(209,71%,87%);border:1px solid hsla(209,71%,87%,0.3);white-space:nowrap;">area-movies</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(216,118,227,0.18);color:hsl(294,66%,70%);border:1px solid hsla(294,66%,70%,0.3);white-space:nowrap;">area-database</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(14,138,22,0.18);color:hsl(124,82%,49%);border:1px solid hsla(124,82%,49%,0.3);white-space:nowrap;">status-ready</span>

### Documentation Update

**Issue**: "Add OAuth setup instructions to wiki"

**Labels**: <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(0,117,202,0.18);color:hsl(205,100%,61%);border:1px solid hsla(205,100%,61%,0.3);white-space:nowrap;">documentation</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(251,202,4,0.18);color:hsl(48,97%,50%);border:1px solid hsla(48,97%,50%,0.3);white-space:nowrap;">priority-p2</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(249,208,196,0.18);color:hsl(14,82%,87%);border:1px solid hsla(14,82%,87%,0.3);white-space:nowrap;">area-email</span>, <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(237,237,237,0.18);color:hsl(0,0%,93%);border:1px solid hsla(0,0%,93%,0.3);white-space:nowrap;">status-triage</span>

## Questions?

If unsure which labels to apply, add <span style="display:inline-block;padding:0 8px;font-size:12px;font-weight:600;line-height:20px;border-radius:999px;background:rgba(237,237,237,0.18);color:hsl(0,0%,93%);border:1px solid hsla(0,0%,93%,0.3);white-space:nowrap;">status-triage</span> and a maintainer will review during triage.

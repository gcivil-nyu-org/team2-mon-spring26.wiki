## Sprint Retrospective Summary

### 1. Sprint Forecast

**Sprint Forecast:** 5 issues planned for this sprint, spanning 3 user stories:

- **#14** — Manage Group Communication
  - **#124** — Implemented base chat and group preference setting base logic (persistent group/direct chat, group matchmaking constraints)
- **#101** — Venue Details UI/UX (Users can easily read and access venue details)
- **#115** — Users Can Swipe and View Venues Based on Preferences
  - **#123** — Migrate swipe/match logic to backend with 2/3 majority algorithm
  - **#127** — Add borough filtering to swipe sessions & fix placeholder images

### 2. Points Closed

**Points Closed:** All 5 issues closed this sprint across all 3 user stories. Highlights:
- **#123**: 2,254 lines added, 18 commits, 61+ backend tests passing. Fixed a critical bug where every swipe session incorrectly triggered a match.
- **#124**: 1,515 lines added, 23 files changed. Delivered persistent chat system with a new `chat` app, lazy chat room provisioning, role-based message deletion, and group matchmaking constraints with shared preference tags.

### 3. Lessons Learned (Retrospective Results)

**What Went Well:**
- Team coordination and collaboration improved significantly. Contributions were more balanced across the team.
- Everyone was hands-on — lots of code got pushed (notably #123 with 18 commits and #124 with 1,515 additions).
- Yash's early schema sharing enabled other developers to write correct queries efficiently, unblocking work on multiple fronts.

**What Didn't Go Well:**
- Deployment and testing happened too late in the sprint, leaving very little time for stability checks and fixes.
- High volume of code pushes led to things breaking — not enough test coverage to catch regressions early.
- Pull request reviews remained a bottleneck, slowing down integration.
- Some team members were unable to contribute early in the week, compressing work toward the end.

**Action Items for Next Sprint:**
1. **Plan deployment sooner** — move deployment and testing earlier in the sprint to allow buffer time for fixes.
2. **Create a per-module table field reference doc** — a living document pulled from the schema, tracking how data is handled in each module.
3. **Improve PR review turnaround** — keep communication open and establish expectations for review timelines.
4. **Better testing strategy** — prioritize writing test scripts alongside feature code, not after.
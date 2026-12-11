---
name: github-task
description: Manage GitHub Issues as tasks — list, move between columns, update with comments, and order the Plan tab. Reads GitHub config from .GitHubBoard/github-sync.json in the current project. Use when the user invokes /github-task or asks to "check tasks", "move issue to in-progress", "update task", "what needs testing", "mark done", "sprawdź taski", "przenieś task", "zaktualizuj task", or to order/rank the Plan board: "ułóż plan", "ustaw kolejność w Plan", "uporządkuj plan wg pilności", "przelicz plan", "ustaw kolejność issues", "ułóż issues od najpilniejszych", "order the plan", "set plan order", "reorder phases".
---

# github-task skill

Read and manage GitHub Issues directly via the GitHub API using the project's stored token.

## Setup — read config

The config is `.GitHubBoard/github-sync.json` in the current project (if it is not there:
`find . -name "github-sync.json" -path "*GitHubBoard*" | head -1`). It holds `token`, `owner`, `repo`,
and the optional `labels` (project filter). If token/owner/repo are missing → tell user to configure in the GitHub Issues Board tab (click the ⚙ gear icon).

**Never print the token** (never `cat` the file, never echo `$TOKEN`). Read single fields with a script:

```bash
CFG=.GitHubBoard/github-sync.json
OWNER=$(python3 -c "import json;print(json.load(open('$CFG'))['owner'])")
REPO=$(python3 -c "import json;print(json.load(open('$CFG'))['repo'])")
# Project labels, comma-separated ("" = no filter, whole repo)
PROJECT_LABELS=$(python3 -c "import json;d=json.load(open('$CFG'));l=d.get('labels') or [];l=[l] if isinstance(l,str) else l;print(','.join(x.strip() for x in l if isinstance(x,str) and x.strip()))")
```

### Project label filter (`labels`)

Several projects can share one GitHub repo and tell their issues apart by a **project
label** (e.g. `project-a`, `project-b`). When `labels` is set in `github-sync.json`, this
project owns **only the issues carrying at least one of those labels** (OR, case-insensitive).

When `PROJECT_LABELS` is non-empty, EVERY operation is scoped to the project:
- **List**: show only issues with a project label. Filter client-side (the GitHub
  `labels=` query parameter means AND, not OR):
  ```bash
  curl -s $AUTH "$BASE/repos/$OWNER/$REPO/issues?state=open&per_page=100" | python3 -c "
  import json,sys,os
  want={l.lower() for l in os.environ.get('PROJECT_LABELS','').split(',') if l}
  for i in json.load(sys.stdin):
      if 'pull_request' in i: continue
      names={l['name'].lower() for l in i['labels']}
      if not want or names & want: print(i['number'], i['title'])"
  ```
  (export `PROJECT_LABELS` first). With `gh`: `gh issue list --repo $OWNER/$REPO --label <one-label>` works for a single project label.
- **Move / update / comment**: before touching issue `#N`, check it carries a project
  label. If it doesn't, stop and tell the user it belongs to another project (or to no
  project) — act only if they confirm.
- **Create**: always add the project label(s) to a new issue (`"labels": [...]`, or
  `gh issue create --label <project-label>`).
- **Plan ordering**: rank and write `order` only for the project's issues (see below).
- **Never** add or remove a project label as part of a status move — project labels and
  status labels are separate. Keep every non-status label exactly as it was.
- No `labels` field (or empty) → no filter, the whole repo is the project (old behaviour).

Set shell variables:
```bash
CFG=.GitHubBoard/github-sync.json   # OWNER and REPO come from the setup block above
TOKEN=$(python3 -c "import json;print(json.load(open('$CFG'))['token'])")   # into a variable, never shown
BASE="https://api.github.com"
AUTH="-H \"Authorization: Bearer $TOKEN\" -H \"Accept: application/vnd.github+json\" -H \"X-GitHub-Api-Version: 2022-11-28\""
```

## Status → GitHub mapping

| Column      | GitHub state | Labels to ADD              | Labels to REMOVE (status labels) |
|-------------|-------------|----------------------------|----------------------------------|
| to-do       | open        | *(none)*                   | in-progress, review, blocked, needs-testing |
| in-progress | open        | in-progress                | review, blocked, needs-testing    |
| review      | open        | review, needs-testing       | in-progress, blocked             |
| blocked     | open        | blocked                    | in-progress, review, needs-testing |
| done        | **closed**  | *(none)*                   | *(close the issue)*              |

Status labels (never show in visible label list): `in-progress`, `review`, `blocked`, `needs-testing`

## Operations

### List tasks in a column

Fetch open issues:
```bash
curl -s $AUTH "$BASE/repos/$OWNER/$REPO/issues?state=open&per_page=100"
```

Filter by column:
- **to-do**: open issues with NO status labels
- **in-progress**: has label `in-progress`
- **review / needs-testing**: has label `review` or `needs-testing`
- **blocked**: has label `blocked`

Show as a numbered list: `#123 [priority] Title — assignee`

Closed issues (done): use `?state=closed&per_page=50`

### Move issue to new status

1. Get current issue labels:
```bash
curl -s $AUTH "$BASE/repos/$OWNER/$REPO/issues/$NUMBER" | python3 -c "import json,sys; i=json.load(sys.stdin); print(' '.join(l['name'] for l in i['labels']))"
```

2. Compute new labels: keep non-status labels, add new status label(s)

3. PATCH the issue:
```bash
# For status changes (not done):
curl -s -X PATCH $AUTH -H "Content-Type: application/json" \
  -d "{\"labels\": $NEW_LABELS_JSON}" \
  "$BASE/repos/$OWNER/$REPO/issues/$NUMBER"

# For done (close):
curl -s -X PATCH $AUTH -H "Content-Type: application/json" \
  -d "{\"state\": \"closed\"}" \
  "$BASE/repos/$OWNER/$REPO/issues/$NUMBER"
```

4. Confirm success with issue title and new status.

### Update issue (add comment)

Post a comment to the issue:
```bash
curl -s -X POST $AUTH -H "Content-Type: application/json" \
  -d "{\"body\": \"$COMMENT_TEXT\"}" \
  "$BASE/repos/$OWNER/$REPO/issues/$NUMBER/comments"
```

Include context from the user's update — what changed, what was done, what's next.

## Behavior rules

- **No confirmation needed** for status moves — execute directly and report what was done
- **Do confirm** before closing (done) if the issue has open sub-tasks or the user seems unsure
- When moving to **review**: always add BOTH `review` AND `needs-testing` labels
- When moving to **done**: close the issue (state=closed), do NOT add any labels
- When user asks "what needs testing" → list issues with `needs-testing` label
- When user asks "what's blocking" → list issues with `blocked` label
- When user asks "what's to do" or "sprawdź taski" → list to-do column
- When user asks to **update** a task with a message → post a comment with that message, then confirm

## Response format after each operation

```
✓ #123 — "Issue title"
  Status: in-progress → review
  Labels added: review, needs-testing
  Labels removed: in-progress
```

Or for comment:
```
✓ #123 — "Issue title"
  Comment posted: "your message"
```

Keep responses short. List multiple issues as a compact table. No markdown prose.

## Screenshot pipeline — attach a screen to an issue comment

When the user asks to take a screenshot and attach it to a GitHub issue, follow this pipeline regardless of how the screenshot is captured.

### Step 1 — Get the screenshot file

Use whatever screenshot tool is appropriate for the context:

- `/screen` — generic screenshot skill (saves PNG to `temp-img/` in the current project)
- Project-specific screen command if one exists
- User-provided image path (e.g. they already have the file)

The result is a local PNG/JPG file path, e.g. `temp-img/1234567890_screen.png`.

If the user just says "take a screenshot and add to issue #N" with no further context, ask: **what URL or app should I screenshot?** then use the appropriate tool.

### Step 2 — Upload image to GitHub as release asset

GitHub issue comments don't support direct binary uploads via API. Use a release asset as image host:

```bash
# Read config
TOKEN_FILE=$(find . -name "github-sync.json" -path "*GitHubBoard*" 2>/dev/null | head -1)
OWNER=$(python3 -c "import json; d=json.load(open('$TOKEN_FILE')); print(d['owner'])")
REPO=$(python3 -c "import json; d=json.load(open('$TOKEN_FILE')); print(d['repo'])")

FILE="<path-to-screenshot>"
FNAME=$(basename $FILE)

# Get latest release tag
TAG=$(gh release list --repo $OWNER/$REPO --limit 1 --json tagName --jq '.[0].tagName')

# Upload (--clobber overwrites if name already exists)
gh release upload $TAG $FILE --repo $OWNER/$REPO --clobber

# Get public URL
URL=$(gh release view $TAG --repo $OWNER/$REPO --json assets \
  --jq ".assets[] | select(.name == \"$FNAME\") | .url")
```

### Step 3 — Post comment with image

```bash
gh issue comment <NUMBER> --repo $OWNER/$REPO \
  --body "![screenshot]($URL)"
```

Add context above the image if useful (what was captured, when, etc.).
## Plan tab — phases & ordering

The Plan tab groups issues by **GitHub Milestone** (= phase) and adds a per-issue
**order** that GitHub does not store. Order lives in a plain file the agent edits directly.

### Order store: `.GitHubBoard/plan.json`

```json
{
  "<issue#>": { "order": <int>, "phase": "<milestone title>" },
  "__phaseOrder__": ["<milestone title top-first>", "..."]
}
```
- `order` — position WITHIN a phase. Lower = higher in the list. `phase` = milestone title (informational).
- Issues with no entry sort after ordered ones, by issue number.
- `__phaseOrder__` — reserved key holding the manual order of the PHASES (milestone titles, top-first). Phases not listed keep their GitHub milestone order, after the ranked ones. This is how you move a whole milestone up/down the Plan tab.
- The plugin backend reads this file fresh on every load — just read/write it directly, no API call. Effect shows after the user hits Refresh in the Plan tab.

### Set a task's order (within a phase)
Edit `.GitHubBoard/plan.json`: assign consecutive `order` values (0, 1, 2, …) to the issues
in the phase, in the desired top-to-bottom sequence. Create the file if missing.

### Order a whole phase list "by urgency" (the common request)

With a project filter (`labels`), the Plan tab shows only the project's issues and hides
milestones that hold none of them — so rank only those issues (the script below does it).

When the user asks to "ułóż plan wg pilności" / "order the plan", regenerate the store
deterministically — group every issue by its milestone, sort each group, write `order` 0..n.
A good default ranking (matches the board's Priority sort):

```python
import json, subprocess
R = "OWNER/REPO"   # from github-sync.json
issues = json.loads(subprocess.check_output(
    ["gh","issue","list","--repo",R,"--state","all","--limit","400",
     "--json","number,title,labels,milestone,state"]))
cfg = json.load(open(".GitHubBoard/github-sync.json"))
want = {l.lower() for l in (cfg.get("labels") or [])}       # project filter ([] = whole repo)
if want:
    issues = [i for i in issues if want & {l["name"].lower() for l in i["labels"]}]
PR = {"priority:high":0, "priority:medium":1, "priority:low":2}
def rank(i):
    labs = [l["name"] for l in i["labels"]]
    base = 100 if i["state"] == "closed" else 0          # closed/done sink to bottom
    p = min([PR[l] for l in labs if l in PR], default=3)  # then by priority label
    return (base, p, i["number"])                         # tiebreak: issue number
groups = {}
for i in issues:
    t = (i["milestone"] or {}).get("title")
    if t: groups.setdefault(t, []).append(i)
try: old = json.load(open(".GitHubBoard/plan.json"))
except FileNotFoundError: old = {}
# Keep entries for issues outside the project untouched; rewrite only this project's.
mine = {str(i["number"]) for i in issues}
store = {k: v for k, v in old.items() if k not in mine and k != "__phaseOrder__"}
for title, arr in groups.items():
    arr.sort(key=rank)
    for idx, i in enumerate(arr):
        store[str(i["number"])] = {"order": idx, "phase": title}
if old.get("__phaseOrder__"): store["__phaseOrder__"] = old["__phaseOrder__"]  # keep manual phase order
json.dump(store, open(".GitHubBoard/plan.json","w"), indent=2, ensure_ascii=False)
```

Always back up `plan.json` → `plan.json.bak` before regenerating. To honor a custom
per-issue sequence the user dictates, override `rank` (or just write `order` by hand).
To reorder phases, set `__phaseOrder__` to the milestone titles in the wanted order.

### Set a task's phase (milestone)
```bash
gh issue edit <ISSUE#> --milestone "FAZA L"   # milestone must already exist
```
To create a milestone first:
```bash
gh api repos/$OWNER/$REPO/milestones -f title="FAZA L"
```

### Conventions
- **Milestone = phase** (e.g. "FAZA L"). One milestone per phase.
- **Priority/bug = labels** (`bug`, `P0`..`P5`) — same as the board.
- **Done = closed**, status = labels — unchanged from the board mapping above.

## TaskMaster sync — same project filter

The board also reads `.taskmaster/github-sync.json` as a fallback config, and the
`labels` field works there too. When syncing GitHub issues ↔ TaskMaster tasks:
- **GitHub → TaskMaster**: import/match only issues that carry a project label
  (same OR rule as above). Issues of other projects in a shared repo are skipped.
- **TaskMaster → GitHub**: every issue created for a task gets the project label(s),
  in addition to its type label (`enhancement`, `bug`, …).
- **Status sync** (start / done): only for issues of this project; for an issue without
  a project label, ask before changing it.

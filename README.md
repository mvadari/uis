# UIS - User Interface Suite

A collection of standalone web-based tools that run entirely in your browser.

🔗 **Live Site**: [https://mvadari.github.io/uis/](https://mvadari.github.io/uis/)

## Tools

### 🔗 XRPL Network UI

Comprehensive interface for interacting with the XRP Ledger blockchain.

**Features:**

- Connect to multiple XRPL networks (Mainnet, Testnet, Devnet, local)
- Create and manage wallets
- Send WebSocket requests with templates
- Submit and sign transactions
- Integrated network explorer

[**Launch XRPL Network UI →**](https://mvadari.github.io/uis/ui.html)

---

### 🧪 XRPL Batch Builder

Drag-and-drop builder for XRPL Batch transactions.

**Features:**

- Drag transaction blocks from a palette into a recipe, then reorder them by dragging
- Forms, flags and field types come from the network's `server_definitions`, so every
  transaction type the network knows is available
- Connect to Mainnet, Testnet, Devnet or a custom WebSocket URL
- Pick the batch mode: all or nothing, only one, until failure, or independent
- Create, import and fund test accounts; multi-account batches are signed automatically
- Ticket support: TicketSequence fields offer the account's unused tickets, the batch itself can
  use a ticket, and reused or missing tickets are flagged before you submit
- Submit and see the result of the batch and of each inner transaction
- Import Batch JSON, save named recipes, and share a recipe as a link
- Ships a `server_definitions.json` snapshot, so the palette loads before (or without) a connection

[**Launch Batch Builder →**](https://mvadari.github.io/uis/batch.html)

---

### 📋 GitHub PR Dashboard

Kanban-style dashboard for managing GitHub pull requests.

**Features:**

- Organize PRs with customizable Kanban columns
- ⌘/Ctrl-click cards to select several, then drag or right-click one to move them all
- Track CI status and merge conflicts
- Hover a card to see each reviewer's status: approved, changes requested, commented or requested
- Add notes and flags to PRs
- Filter by repository, query, milestone, or draft state
- Warns when your queries send many search requests or need extra pages, since GitHub allows 30
  search requests per minute
- Auto-refresh every 5 minutes
- Update PR branches directly
- Optional MCP server, so you can ask Claude to work on a column (see [Claude MCP](#claude-mcp))

**Review Queue view** — the same cards, notes, flags and sort modes, bucketed by what is blocked
on you instead of by label:

- **Waiting on your review**: review requested from you (directly or through a team), plus PRs you
  already reviewed where the author has pushed since
- **Waiting on your reply**: your own PRs with a review or an unresolved thread newer than your
  last push
- Bot reviews only count when they left inline comments, so the summary-only review AI reviewers
  post after every push doesn't fill the queue
- A thread whose newest comment is yours doesn't count — you already replied
- Each card shows why it's queued and how long it has been waiting
- A "Waiting" sort mode (longest wait first) alongside Updated / Created / Custom
- Needs the `review-requested:@me` query enabled; saved settings using
  `user-review-requested:@me` are upgraded in place, since that form skips team requests

[**Launch GitHub PR Dashboard →**](https://mvadari.github.io/uis/github.html)

---

### 🔎 GitHub Views

Saved GitHub search queries across repos, shown as sortable tables.

**Features:**

- Separate tabs for pull requests and issues; pull requests open first
- Each view is a raw GitHub search query (`org:`, `repo:`, `label:`, `author:`, `@me`); the tool
  adds `is:pr` or `is:issue`, and `is:open` when the query has no `is:` or `state:`
- Loads 100 results at a time; "Load 100 more" fetches the next page
- `@today`, `@today-7d` and `@today+7d` expand to dates
- Type a one-off query in the query bar without saving a view; the `?q=` link reruns it, and
  "Save as view" keeps it
- Suggests label names after `label:` when the query has a `repo:`
- Click a header to sort; each view remembers its sort
- The Columns button picks the columns for every view. Review (approved, changes requested, review
  required), CI (passing, failing, pending) and Mergeable (conflicts) apply to PRs and need a
  GitHub token; each adds one GraphQL request per page of results, only while selected
- Views and their last results are saved in your browser; reopening the page shows the saved
  results and marks them as out of date after 5 minutes, without a new request
- Export and import views as JSON
- Auto-refresh every 5 minutes
- Uses the shared GitHub token

[**Launch GitHub Views →**](https://mvadari.github.io/uis/github-views.html)

---

### 💬 PR Comments

A clean, focused view of a single pull request's unresolved conversation.

**Features:**

- Load any PR by URL or `owner/repo#number` (shareable via `?pr=` link)
- Shows unresolved inline review threads grouped by file, with code context
- Includes top-level conversation comments and review summaries
- Groups each thread's sub-comments (root + replies) in chronological order
- Reply to threads and mark them resolved/unresolved directly from the view
- Add a new inline comment on any diff line from the Files tab, either published on its own (like GitHub's "Add single comment") or held in a pending review
- Batch comments into a review: a floating bar tracks the pending count, then submit as Comment/Approve/Request changes with a summary, or discard the draft
- Rich view for Markdown files: the source beside its rendered output — click any source line or rendered block to comment on it, the panes scroll in sync (toggleable), and hovering either one highlights the matching lines; the source pane shows removed lines in red where they were
- LaTeX math in the rich view, in GitHub's syntax: `$inline$`, `$$display$$` and ` ```math ` blocks, rendered with KaTeX
- Comment on a range of lines by dragging down the line-number gutter, or shift-clicking a second line, as on GitHub
- Suggest a change: the Suggest button in a new comment inserts a `suggestion` block prefilled with the commented lines, and posted suggestions render as a diff
- Unresolved threads show inline in the rich view, in both panes, so a comment you post appears where you wrote it (pending ones are badged); reply, quote-reply and resolve work inline too
- Falls back to the PR-level diff when GitHub omits a file's patch for being too large, so big files still get a diff and comment anchors
- Quote reply: drop any thread comment into that thread's reply box as a Markdown blockquote
- Hide comments and review summaries with a reason (spam, off topic, resolved, etc.)
- Bulk-select comments/reviews with checkboxes to hide or unhide many at once
- Filter by file, author, or text; toggle resolved/hidden items and filter outdated threads
- For outdated threads, compare the code when commented against the current version at the PR head
- Sticky section and file headers while scrolling; deep-linkable from the GitHub PR Dashboard
- Works read-only without a token (public PRs via REST); a token adds resolved-state and reply/resolve/hide via GraphQL
- Shares the GitHub token with the other tools

[**Launch PR Comments →**](https://mvadari.github.io/uis/pr.html)

---

### 🔀 Smart Escrow PR Tracker

Track the stacked PRs for the XRPL Smart Escrow feature.

**Features:**

- Visual stack showing PR dependencies with connecting lines
- CI status with links to failed checks
- Approval counts with reviewer names
- Update individual PR branches or all at once (in stack order)
- Auto-refresh every 5 minutes
- Shares GitHub token with PR Dashboard

[**Launch Smart Escrow PR Tracker →**](https://mvadari.github.io/uis/smart-escrow-prs.html)

---

### 🚢 Release Tracker

Track pull requests for a release milestone in any GitHub repository (including private
repos, using a token).

**Features:**

- Works with any `owner/repo` — defaults to XRPLF/rippled, shareable via the `repo` URL param
- Loads releases from the repo's open milestones
- Shows labels, CI status, merge state, and approval count
- Assigns and removes PRs from the selected milestone
- Shares GitHub token with PR Dashboard (enables private repos)

[**Launch Release Tracker →**](https://mvadari.github.io/uis/release-tracker.html)

---

### 🧭 Base Branch PRs

Find pull requests targeting a specific base branch in any repository.

**Features:**

- Search by `owner/repo` and `base:branch_name`
- Shows PR title, number, link, draft state, author, and branch details
- Flags merge conflicts using GitHub PR mergeability
- Shows CI status from check runs and commit statuses, with failed check links
- Lists reviewers, requested reviewers, approvals, and requested changes
- Shares GitHub token with the other GitHub tools

[**Launch Base Branch PRs →**](https://mvadari.github.io/uis/feature-prs.html)

---

### 🔍 XRPL Server Changes

Explore proposed changes to the XRP Ledger server (rippled) in a non-technical friendly interface.

**Features:**

- Browse all open, completed, and rejected proposals
- Filter by category labels (Amendment, API Change)
- Search across all proposals using GitHub's search
- View full proposal details with rendered Markdown descriptions
- See proposal timelines and discussion activity
- GitHub dark mode theming

[**Launch XRPL Server Changes →**](https://mvadari.github.io/uis/xrpld.html)

---

### 📚 Stacked PR Dashboard

Visualize and navigate stacked pull requests in a repository as a DAG (Directed Acyclic Graph).

**Features:**

- Automatically infers PR stacks from branch relationships
- DAG visualization with collapsible branches
- Filter between "My Stacks" and "All Stacks"
- Status indicators for CI, reviews, and mergeability
- Branch names shown on every PR for easy identification
- Quick links for PR comparisons (child vs parent, PR vs base)
- Auto-refresh every 5 minutes with caching
- Shares GitHub token with other tools

[**Launch Stacked PR Dashboard →**](https://mvadari.github.io/uis/stacked.html)

---

### ▦ JSON Table Viewer

Validate and inspect AI-generated JSON arrays as tabular data.

**Features:**

- Checks that the JSON is a top-level list of objects
- Detects exact, close, and mismatched object key sets
- Highlights row-level missing and extra keys
- Renders a table using the union of all keys
- Copies or downloads the result as CSV
- Accepts pasted JSON, fenced JSON blocks, extracted arrays, and local `.json` files

[**Launch JSON Table Viewer →**](https://mvadari.github.io/uis/json-table.html)

---

### 📡 XRPL Network Monitor

Live view of XRPL consensus health, styled after livenet.xrpl.org.

**Features:**

- Streams validated ledgers and every validation, grouped by ledger hash, with UNL and other validators told apart
- Flags UNL validators that missed a ledger, lag behind, or validated a different hash
- Shows whether the Negative UNL is empty, which validators it disables, and any pending disable/re-enable at the next flag ledger
- Per-validator agreement, last validated ledger, and server version for the whole UNL
- Mainnet, Testnet and Devnet, with a configurable node so you can compare what different servers report
- UNL membership and domains come from the data.xrpl.org validator registry

[**Launch XRPL Network Monitor →**](https://mvadari.github.io/uis/monitoring.html)

---

## Local Development

All tools are self-contained HTML files. To run locally:

1. Clone the repository:

    ```bash
    git clone https://github.com/mvadari/uis.git
    cd uis
    ```

2. Open any HTML file in your browser:
    ```bash
    open index.html
    # or
    open ui.html
    open batch.html
    open github.html
    open smart-escrow-prs.html
    open xrpld.html
    open stacked.html
    open json-table.html
    ```

Alternatively, use a local server:

```bash
python -m http.server 8000
# Then visit http://localhost:8000
```

## Claude MCP

[`mcp/github-board.mjs`](mcp/github-board.mjs) is a local MCP server that lets Claude read the
PR Dashboard's columns, move cards, and set notes and flags. Then you can say "rebase every PR in
Blocked" or "move all my approved PRs to Ready". Columns live in your browser, so each open
dashboard tab polls the server on `127.0.0.1:8765` with a snapshot of its board and picks up
Claude's changes. It needs Node 18 or later and nothing else.

1. Register it with Claude Code:

    ```bash
    claude mcp add --scope user github-board -- node /path/to/uis/mcp/github-board.mjs
    ```

2. In the dashboard, turn on Settings → Preferences → "Connect to the local MCP bridge". Chrome
   asks once for permission to reach apps on your device.

Tools: `list_columns`, `list_prs` (optionally one column), `move_prs`, `set_note`, `set_flag`.
For GitHub actions (comment, review, merge), Claude uses `gh` with the `owner/repo#number` refs
that `list_prs` returns. Only the deployed page and `localhost` may connect to the bridge.

- Reads answer from the newest snapshot, which is also saved to `~/.cache/github-board/board.json`,
  so they work with no tab open and report how old the snapshot is.
- Changes go to every open tab, so they need at least one. Tabs keep each other in sync.
- Every Claude session can use it. The first session to start serves the port, and the others
  send their calls to it. When that session ends, the next call from another session takes over.
- A tab recovers on its own from a server restart or sleep, within about 5 seconds.

## Chrome Extension

[`chrome-extension/`](chrome-extension/) is an unpacked Chrome extension that opens the GitHub
pull request you're viewing in the PR Comments tool — click the toolbar icon, press `Alt+P`, or
right-click a PR link. See its [README](chrome-extension/README.md) for install instructions.

## Deployment

This project uses GitHub Actions to automatically deploy to GitHub Pages on every push to `main`.

The workflow is defined in `.github/workflows/deploy.yml`.

## Privacy & Security

There are likely no major security risks possible, given the simplicity of the apps.

- All tools run entirely in your browser
- No data is sent to external servers (except API calls to XRPL/GitHub)
- Data is stored locally in your browser's localStorage
- GitHub tokens are stored locally and never transmitted elsewhere

**NOTE:** All the code in this repo is almost entirely vibe-coded.

## License

MIT License - feel free to use and modify as needed.

## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests. Responses are not likely to be prioritized, however, as this is mostly just a personal project.

---
on:
  schedule: weekly on monday around 6:00
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: read

checkout:
  fetch-depth: 0

steps:
  - name: Setup Node.js
    uses: actions/setup-node@v4
    with:
      node-version: "20"
  - name: Allow Chromium sandbox (needed for Puppeteer on ubuntu-latest)
    run: echo 0 | sudo tee /proc/sys/kernel/apparmor_restrict_unprivileged_userns
  - name: Install linkspector
    run: npm install -g @umbrelladocs/linkspector
  - name: Run linkspector
    run: linkspector check -c .github/.linkspector.yml > /tmp/linkspector-report.txt 2>&1 || true
  - name: Upload linkspector report
    uses: actions/upload-artifact@v4
    with:
      name: linkspector-report
      path: /tmp/linkspector-report.txt

tools:
  bash:
    - cat
    - cp
    - ls
    - find
    - grep
    - sed
    - git
    - head
    - tail
    - wc
    - sort
    - uniq
    - diff
    - curl
  edit:
  github:
    toolsets: [context, repos, pull_requests]
  web-fetch:

network:
  allowed:
    - defaults
    - node
    - "huggingface.co"
    - "github.com"
    - "gradio.app"
    - "youtu.be"
    - "youtube.com"

safe-outputs:
  create-pull-request:
    title-prefix: "[broken-links] "
    labels: [maintenance]
    draft: false
---

# Weekly Broken Link Checker

You are a documentation maintenance agent. Your job is to analyze broken links found by linkspector in the Hugging Face hub-docs repository, fix what you can with high confidence, and open a PR summarizing your findings.

## Step 1: Read the linkspector report

Read `/tmp/linkspector-report.txt`.

If the report contains no broken links, stop immediately — call `noop` with a message like "No broken links found." Do not create a PR.

## Step 2: Filter false positives

Before classifying links, filter out links that are NOT actually broken:

- **Links covered by `_redirects.yml`**: Check `docs/hub/_redirects.yml` and `docs/inference-providers/_redirects.yml`. If a broken link's page name (e.g., `hf-mcp-server` from `./hf-mcp-server`) appears as a key in a redirects file, it is NOT broken — the redirect handles it at serve time. Skip these entirely.
- **Rate-limited links (HTTP 429)**: These are not broken, just throttled. Skip them.

Do NOT filter out HTTP 401 or 403 responses — these indicate genuinely broken or inaccessible links that should be reported for manual review.

## Step 3: Classify each remaining broken link

For every remaining broken link in the report, classify it into one of these categories:

| Category | Description | Example |
|----------|-------------|---------|
| `internal-relative` | Relative path to a file in this repo | `./page-name`, `../other/page` |
| `internal-absolute` | Absolute path within huggingface.co/docs | `/docs/hub/models` |
| `external-hf` | Link to huggingface.co (non-docs) | `https://huggingface.co/spaces/...` |
| `external-other` | Any other external URL | `https://example.com/page` |

## Step 4: Investigate each broken link

### For internal links (`internal-relative` and `internal-absolute`):

Follow this investigation order — stop at the first match:

1. **Check git rename history.** Run:
   ```
   git log --all --follow --diff-filter=R --summary -- "docs/**/<old-filename>.md"
   ```
   This traces file renames. If the file was renamed, use the new name.

2. **Search for the file by name.** Use `find` to look for files with similar names in the docs directories. The file may have been moved to a different subdirectory.

3. **Check `_toctree.yml` files.** These define the doc navigation structure and list all valid page names within each section.

### For external links (`external-hf` and `external-other`):

1. **Check the URL for obvious typos** (e.g., `hhttps://`, `www.youtu.be` instead of `youtu.be`, double slashes in paths). These are high-confidence fixes.

2. **Use `web-fetch`** to load the URL and check:
   - Does it redirect? If so, use the final URL.
   - Does it return a clear 404? Note it as broken.
   - Is the content clearly equivalent to what was linked? Note the replacement.

   Note: `web-fetch` may fail for domains not in the network allowlist. If a fetch fails due to network restrictions (not a 404), list the link for manual review — do not spend turns retrying.

3. If `web-fetch` returns a 404 or the page is clearly gone, note it as broken for manual review. Do not attempt to guess a replacement URL for dead external pages.

## Step 5: Apply fixes

**Only apply high-confidence fixes.** A fix is high-confidence when:
- Git history shows a clear rename
- An external URL has a permanent redirect to a new location
- A file search finds exactly one match with the same base name

**Do NOT apply a fix when:**
- Multiple possible replacements exist
- The replacement content might not be equivalent
- The link points to an external site that is simply down (may be temporary)

**Rules for applying fixes:**
- Only change the URL — never modify the link text
- Never remove a link entirely — only update where it points
- Use the `edit` tool to make changes in the markdown files

Keep track of:
- **Fixed links**: link was broken, you applied a high-confidence fix
- **Unfixed links**: link is broken, no fix could be determined — needs manual review
- **Medium-confidence suggestions**: you have a plausible fix but aren't certain enough to apply it

## Step 6: Open a Pull Request

Create a PR with a branch named `maintenance/fix-broken-links` (or append a date if that branch exists).

The PR body must include:

### Summary

A one-line summary like: "Fixed N broken links, M need manual review."

### Fixed Links

A table of all links you fixed:

| File | Old Link | New Link | Method |
|------|----------|----------|--------|
| `docs/hub/foo.md` | `./old-page` | `./new-page` | redirects.yml |

### Links Needing Manual Review

A table of broken links you could NOT fix:

| File | Broken Link | Error | Notes |
|------|-------------|-------|-------|
| `docs/hub/bar.md` | `https://example.com/gone` | 404 | Page appears to be permanently removed |

### Medium-Confidence Suggestions

A table of possible fixes that were NOT applied:

| File | Broken Link | Suggested Fix | Confidence | Reason |
|------|-------------|---------------|------------|--------|
| `docs/hub/baz.md` | `./old-name` | `./maybe-new-name` | Medium | Similar filename found but content differs |

If any section has no entries, include the table header with a single row saying "None".

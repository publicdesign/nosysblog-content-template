# nosysblog-content-template

Template for a NoSysBlog **content repository** — the only repository a
client's editor ever touches. Use GitHub's "Use this template" (or `gh repo
create --template`) to create one of these per client site.

## What's in here

- `.github/ISSUE_TEMPLATE/*.yml` — one [Issue Form](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms)
  per post type (`notice.yml` = お知らせ, `column.yml` = コラム). Each submission
  becomes one Issue, auto-labeled by post type. Add more `.yml` files here for
  additional post types — copy an existing one and change `labels:`.
- `.github/workflows/snapshot.yml` — a thin caller of
  [`publicdesign/nosysblog-action`](https://github.com/publicdesign/nosysblog-action).
  On every Issue change (plus a daily schedule, to pick up scheduled/expiring
  posts with no Issue edit involved) it rewrites `entries.json` at the repo
  root with the current set of open Issues, as a versioned envelope
  (`schemaVersion`, per-entry `status`, `contentHash`, etc.) — not a bare
  array. This file is what the site repository reads at build time.
- `.github/nosysblog.yml` — the field-rename alias table. When a form
  label's wording changes, the old label text is added here so existing
  Issues keep resolving to the same stable field id.

## How editors use this repo

1. **New post / edit a post**: open an Issue via the template (or GitHub's
   mobile app), fill in the form, submit. The GitHub Issue Forms "Preview" tab
   can be used to check Markdown rendering before submitting — it won't show
   images or special layout directives; that's expected.
2. **Unpublish a post**: close its Issue. **Schedule a post**: fill in
   「掲載日（任意）」with a future date — it's excluded from the published set
   until then. **Auto-expire a post**: fill in 「掲載終了日（任意）」.
3. **Images**: not attached to the Issue. Drop image files into `images/` in
   this repo (via the GitHub web UI's "Add file" on that folder, or GitHub
   Desktop) and reference them from the post body as
   `images/filename.jpg`. For layouts more complex than a single inline
   image (image grids, YouTube/Google Maps embeds, tables, callout boxes),
   use NoSysBlog's local input tool to generate the directive-annotated
   Markdown, then paste the result into the Issue body — or, if the tool is
   configured with a repo-scoped access token, submit directly with one click
   ("one-push posting").

## Editor access

The standard route needs **no access token at all**: editors are invited as
an **Outside collaborator** with either **Write** (can also upload images) or
**Triage** (Issues only, text posts) repository role, and everything happens
through GitHub's own web UI or mobile app using that login session. They
never get access to the site repository, its deploy keys, or hosting
credentials — and this content repository itself holds no secrets, so there
is nothing of value for that role to escalate into.

Editors who use the local input tool's "one-push posting" feature may
additionally configure a **Fine-grained personal access token** scoped to
this one repository (Issues + Contents, read & write) inside the tool's own
local settings — this is optional, per-editor, and never required for the
standard web UI route.

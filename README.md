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
  On every Issue change it rewrites `entries.json` at the repo root with the
  current set of open Issues. This file is what the site repository reads at
  build time.

## How editors use this repo

1. **New post / edit a post**: open an Issue via the template (or GitHub's
   mobile app), fill in the form, submit. The GitHub Issue Forms "Preview" tab
   can be used to check Markdown rendering before submitting.
2. **Unpublish a post**: close its Issue.
3. **Images**: not attached to the Issue. Drop image files into `images/` in
   this repo (via the GitHub web UI's "Add file" on that folder, or GitHub
   Desktop) and reference them from the post body as
   `images/filename.jpg`. For layouts more complex than a single inline
   image (two-column grids, YouTube embeds), use NoSysBlog's local WYSIWYG
   tool to generate the directive-annotated Markdown (`:::grid`, `:::youtube`
   etc.), then paste the result into the Issue body.

## Editor access

Each editor gets a **Fine-grained personal access token** scoped to this
repository only, with **Issues: Read & write** and **Contents: Read & write**
permissions — nothing else. They never get access to the site repository, its
deploy keys, or hosting credentials. See NoSysBlog's architecture notes
(`docs/architecture_decisions_20261203.md` in the main workspace) for the
reasoning behind this split.

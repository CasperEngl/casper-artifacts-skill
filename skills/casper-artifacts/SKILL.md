---
name: casper-artifacts
description: Publish, update, inspect, or share self-contained HTML pages and pull request reviews using the Casper Artifacts CLI (artifact). Use for Casper Artifacts links and explicit requests to use this CLI. A request to create local HTML alone does not authorize publishing.
---

# Casper Artifacts

## Get ready

Use the installed `artifact` command. If it is missing, use the install command on the user's trusted Casper Artifacts homepage. The hosted service is [Casper Artifacts](https://casper-artifacts.casperengl.workers.dev/). Use the user's own deployment when specified. The installer remembers the service.

Run `artifact whoami` before publishing. If sign-in is required, run `artifact login` and let the user compare the terminal code and approve in their browser. Keep approval links, codes, session files and tokens out of shared output. Verify the account and workspace before continuing.

For a requested CLI upgrade, run `artifact upgrade` and verify with `artifact --version`. Older versions without this command need the original installer once. Use `artifact update` only for page content.

## Publish a page

Build one HTML file with inline CSS, scripts and assets. Network requests and form submissions are blocked. Remove secrets and unnecessary source data. Anyone who can view the page can save its contents.

Run `artifact check report.html` locally and address warnings. A successful check alone does not verify rendering. Exercise important interactions before publishing.

When asked to publish a new page, default to private. Use a wider audience only when requested.

```sh
artifact publish report.html --title "Weekly report" --visibility private
```

- `private` allows only the author.
- `internal` includes the whole workspace and accepted guests.
- `public` allows anyone to view without signing in.

For a specific person, explain the available audiences before widening access. A workspace guest invitation grants access to all internal pages.

## Keep an existing link

Use the ID from the page URL or find the user's page with `artifact list`. Resolve ambiguous matches before editing. Inspect the current audience first, especially when the replacement contains new sensitive material.

```sh
artifact inspect "$ID"
artifact check report.html
artifact update "$ID" report.html
```

Updates keep the current audience. For an explicit audience change use `artifact visibility "$ID" internal`, substituting the requested audience. Apply a requested restriction before replacing content. Confirm the target and authorization before permanent deletion.

## Publish a static review

For a review with a Markdown companion, use a stable repository and PR key. Inspect local images before embedding them. Scripts are blocked in reviews.

```sh
artifact review --key project-42 --title "Project PR 42" \
  --html index.html --md llms.md --inline-images
```

Reuse the original key and author account to update both files together. The first publish defaults to private. Later runs retain the audience. Read the companion with `artifact markdown "$ID"`.

## Verify delivery

Capture stdout through a pipe for JSON, or pass `--json` in a terminal on CLI 0.2.1 or later. Parse the result only on success. If a publish result is uncertain, check `artifact list` before retrying to avoid duplicate pages. Verify the final title, audience and revision with `artifact inspect "$ID"`. Return the URL, ID and who can view it. Include `markdownUrl` for reviews.

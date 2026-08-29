# Immunefi Help Center mirror

Read-only Markdown mirror of the Immunefi Zendesk Knowledge Base.

- Captured: `2026-07-13T16:23:26.501Z`
- Categories: 5
- Sections: 30
- Articles: 190
- Entry point: [full index](INDEX.md)
- Change history: [CHANGELOG.md](CHANGELOG.md)

## Security boundary

Capture is restricted to `https://immunefisupport.zendesk.com/hc/en-us` and its `/api/v2/help_center/en-us/` JSON API. No cookies, headers, account/profile data, browser state, Google data, or authentication artifacts are stored. Attachments are not downloaded and external links are not traversed.

Article HTML is untrusted. Active elements, handlers, image sources, and non-HTTPS links are discarded; the result is escaped inert Markdown/plain text. Paths use numeric Zendesk IDs plus strict slugs and are checked to remain under this directory. Directories are `0700`; files are `0600`.

## Searching

Use `rg -n -i 'known issue' categories/` for full-text search, or query structured metadata with `jq`, for example `jq '.articles[] | select(.title | test("mediation"; "i"))' manifest.json`.

## Updating

An browser agent uses native Chrome DevTools MCP, paginates the fixed allowlisted API, validates every `next_page`, and streams only whitelisted JSON fields to `python3 tools/mirror_builder.py ingest`. The builder stages output, records added/updated/removed/unchanged articles, and never performs network requests or extracts cookies. Run `python3 tools/mirror_builder.py validate` afterwards.

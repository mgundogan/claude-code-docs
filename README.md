# claude-code-docs

Snapshots of the official Claude Code documentation (https://code.claude.com/docs),
published as GitHub Release assets so they can be fetched through proxies that only
allow release downloads.

A GitHub Actions workflow runs once a day (03:17 UTC), downloads every page listed in the
official `llms.txt`, and cuts a new release only when the content changed.

## Download (always the newest release)

```
https://github.com/mgundogan/claude-code-docs/releases/latest/download/claude-code-docs.zip
https://github.com/mgundogan/claude-code-docs/releases/latest/download/llms-full.txt
https://github.com/mgundogan/claude-code-docs/releases/latest/download/SHA256SUMS
```

`claude-code-docs.zip` contains one `docs/` folder:

```
docs/
  en/...          one Markdown file per documentation page, in the upstream layout
  llms.txt        the official page index
  llms-full.txt   the full docs in a single file
  VERSION         the release tag (docs-YYYYMMDD, UTC)
```

Verify with `sha256sum -c SHA256SUMS` after downloading both files.

Releases are tagged `docs-YYYYMMDD` and titled like "Claude Code Docs - Nov 30, 2026"; the last 30 are kept.

Unofficial mirror. Content © Anthropic.

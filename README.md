# Obsidian Link Bridge

A small, privacy-preserving HTTPS bridge for opening local Obsidian notes from applications that only render normal web links.

## Format

```text
https://svenakk.github.io/obsidian-link-bridge/#path=<url-encoded vault-relative Markdown path>&line=<line>
```

The optional `line` value is 1-indexed. The page validates the fragment and opens:

```text
obsidian://advanced-uri?vault=Workspace&filepath=<path>&line=<line>
```

## Privacy

- The note path and line are stored in the URL fragment after `#`.
- URL fragments are not included in HTTP requests to GitHub Pages.
- The bridge has no analytics, network requests, external assets, storage, or dependencies.
- Only validated vault-relative `.md` paths can produce an Obsidian redirect.

The target device must have Obsidian and the Advanced URI plugin installed.

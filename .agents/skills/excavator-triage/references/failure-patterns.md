# Failure patterns

Log lines come from `ScoopInstaller/GithubActions`; strip the `<step>\t<timestamp>Z` prefix before matching.

## Signatures

| Log signature | Likely cause | Verify | Class / direction |
| --- | --- | --- | --- |
| `ERROR Could not update <app>, hash for <asset> failed!` | checkver found a version; autoupdate could not obtain hash or asset | read the preceding lines: tag 404 or asset URL 404? | auto-fix when the release exists |
| `Could not find hash in <url>` | hash source URL or format changed | probe the hash URL; check release API digest, `.sha256`, `latest.yml` | auto-fix |
| `URL <url> is not valid` with `(404) Not Found` | tag prefix added/removed (`v`), tag suffix (`-fix`), renamed asset, deleted repo | `gh api repos/<owner>/<repo>/releases` | auto-fix, or escalate if repo/release is gone |
| version line like `<app>: 0.6.1- (scoop version is 0.6.1)` | default `github` checkver regex `(?:v\|V)?([\d.-]+)` truncates tags with letter suffixes | read the actual tag name | auto-fix: explicit `url` to `releases/latest` + `jsonpath: $.tag_name` + `regex` that captures the suffix |
| `connection attempt failed` / `did not properly respond` | external host unreachable or timeout | `curl.exe -sL -o NUL -w "%{http_code}\n" <url>` | ignore when the re-probe responds; escalate if it repeats |
| `URL .../releases/latest is not valid` (404) | repo deleted or renamed, no releases | open repo URL status | escalate: deprecate or drop? |

## Worked cases

- **clash-lite**: tag `v0.6.1-fix`; default `github` checkver captured `0.6.1-`. Fix: explicit API URL, `jsonpath: $.tag_name`, `regex: "v?([\\w.-]+)"`; asset `ClashLite-$version-windows-x64.zip`; digest from release API.
- **ropy**: tag changed `0.8.0` to `v0.8.1`. Fix: add `v` to autoupdate `url` and hash `url`; bump version and hash from the `.sha256` asset.
- **uniextract2**: `releases/latest` returned 404 with no replacement → escalated → moved to `deprecated/` by user decision.
- **roadkil-disk-image**: timeout to `roadkil.net:443` → ignore.

## Local commands

```bash
gh run list --workflow excavator.yml -L 3
gh run view <id> --log > "$TEMP/exc.log"
gh api repos/<owner>/<repo>/releases --jq '.[0:3][] | {tag_name, published_at, assets: [.assets[].name]}'
curl.exe -sL -o NUL -w "%{http_code}\n" "<url>"
powershell -NoProfile -ExecutionPolicy Bypass -Command "& '.\bin\checkver.ps1' -App <name>"
```

`bin/checkver.ps1` wrapper injects `-Dir bucket`; do not pass `-Dir`.

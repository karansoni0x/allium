# Changelog

All notable changes to Allium are documented here. Version numbers match
the GitHub releases exactly — what the release says is what the code does.

## v2.8.1 — 2026-12-26

Evidence Bundle, chain-of-custody grade.

- **Source attribution** — every bundle row now names the sources
  that reported the onion. Source names appear only inside the
  evidence file; the screen and the regular exports still show
  counts only.
- **First-seen time** — each row carries the first time Allium ever
  observed the onion, from the local freshness state.
- **Title hash** — SHA-256 of the listed title per row (the title
  as reported by sources; Allium never fetches onion banners —
  passive-first).
- **Run ID** — every hunt gets a unique run ID, shown on screen
  and stamped into the bundle.
- **JSONL output** — action [6] now writes JSON and JSONL (one row
  per line, sorted by onion, run ID in every line) so two hunts
  can be compared line by line.
- Row hashes now cover source attribution too, so a bundle cannot
  be altered without breaking its hashes.

## v2.8.0 — 2026-12-07

Live onion discovery, now with proof.

- **Mirror Truth Check** — every result carries a truth label:
  VERIFIED (listed in the PGP-signed directory), CORROBORATED (2+
  independent sources), SINGLE SOURCE, or SUSPECT (single source with
  a lookalike name of a verified service — possible fake mirror,
  flagged in red). Honest limit: this is not cryptographic PGP
  verification — no PGP library exists in the Python standard
  library.
- **Freshness / Decay Score** — every link tracked across hunts
  (first seen, last seen, last live-check result) in a local
  `.allium_state.json` (never committed). Results show NEW / FRESH /
  AGING / STALE / DECAYED; the liveness check updates the stored
  status.
- **Ransomware DLS Change Tracker** — after every ransomware hunt,
  a diff vs the previous hunt: new groups, new victims, and new
  leak-site links. First hunt saves a baseline.
- **Evidence Bundle export** — action [6] writes a hashed,
  timestamped JSON bundle: per-row SHA-256, corroboration score,
  truth and freshness labels, plus a manifest with a bundle hash.
  Same hunt data always produces the same hashes.
- Add `--version` flag (`python3 allium.py --version` prints the
  version and exits, no menu). Closes the Good First Issue.
- Packaging: installable from PyPI as `allium-osint`
  (`pip install allium-osint`, console script `allium`). Seeds and
  country data ship inside the wheel.
- Ransomware extraction fix: the source restructured its group pages
  in late 2026 and the leak-site links moved past the old 150KB
  fast-read window, so large groups returned zero DLS onions. The
  window is now 1MB on clearnet (150KB over Tor) — 388 of 417 groups
  fully read; the largest groups' links can still be missed, and are
  usually listed in the directories too.

## v2.7.1 — 2026-11-06

Live onion discovery for OSINT and threat-intel research. Every source is
queried live, no stale static lists.

- 31 live sources: 4 directories + 27 search engines, queried live on
  every hunt (25 onion-only engines via Tor + Ahmia and Torch on clearnet)
- Ransomware leak-site tracking, live from ransomware.live group profiles
- Tor fail-closed stealth: traffic via Tor SOCKS5h, DNS resolved by Tor,
  never falls back to clearnet silently
- Strict keyword filtering and corroboration-ranked results, every result
  explained
- 197-country guided flow, multi-select and ranges
- Zero dependencies, Python 3 stdlib only
- Export in JSON, Markdown, CSV and TXT
- Security hardening from the v2.5–v2.7 audit, including the stealth IP
  leak fix and Tor verification
- First public GitHub release (tag v2.7.1)
- SECURITY.md (private vulnerability reporting) and CONTRIBUTING.md added

This release is the v2.7 codebase with the version aligned to the release
tag — no behaviour change from v2.7.

## v2.7 — 2026-10-31

Hostile-input hardening (external security review — every claim verified
against the code, all real findings fixed):

- **Stealth IP leak fixed (critical):** the startup health check probed
  6 clearnet sites via plain urllib even with stealth ON. Now probes
  through Tor when stealth is on.
- **Tor verified, not just detected:** confirmed via
  `check.torproject.org/api/ip` (`IsTor: true`); otherwise warns
  "proxy NOT confirmed as Tor".
- **Latent decode crash fixed:** `.decode("utf-8", "errors")` used an
  invalid error-handler name — raised `LookupError` on non-UTF-8 pages
  (e.g. cp1251 Russian forums). Now `"replace"`.
- **Slow-drip DoS fixed:** overall request deadline in Tor fetches.
- **Terminal injection fixed:** control chars stripped from
  remote-sourced names (ANSI/OSC injection via `&#27;`).
- **CSV formula injection fixed:** cells starting with `= + - @`
  neutralized; Markdown table pipes escaped.
- **Redirect SSRF blocked:** clearnet redirects to private/loopback/
  link-local IPs refused (resolved + checked via `ipaddress`).
- **DoS hardening:** chunked decoder is now linear (list+join); engine
  pages truncated to 2 MB before regex parsing.
- **Host header:** non-default ports now included.

## v2.6 — 2026-10-19

- Precision strict-gate across engine + seed rows
- Runtime opacity: no source/engine names in user-visible output
- Parallel engine queries (8 workers)

## v2.5 — 2026-10-19

- 27 live search engines (Ahmia + Torch + 25 onion engines)
- Original deep VAPT pass (see README Security audit section)

## v2.4 — 2026-10-19

- ANSI colors, boxed banner, author + clickable GitHub link

## v2.3 — 2026-10-19

- Country-specific flow (197 countries, region → country → types)

## v2.2 — 2026-10-19

- Full-English UI, ETA progress bars

## v2.1 — 2026-10-18

- Tor fail-closed stealth mode (SOCKS5h, remote DNS)

## v2.0 — 2026-10-18

- Multi-select + ranges, skip-list blocklist, keyword refine

## v1.0 — 2026-10-18

- 4 live directories + ransomware.live extraction (409 groups → 848 DLS
  onions), menu-driven, zero dependencies

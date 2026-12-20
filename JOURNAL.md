# JOURNAL: Halberd

> random notes on decisions, pivots, bugs, and whatever else is worth remembering later.
> newest stuff at the top.

## 2026-11-07: cut v0.1.0 first release #milestone #release

tagged and released v0.1.0 via GoReleaser across linux and darwin (amd64 and arm64), bundling all 4 binaries (`halberd`, `halberd-http`, `halberd-stdio`, `halberd-honeypot`), `halberd.example.yaml`, the 5 rule packs, docs, and sha256 checksums. aligned the release workflow's Go version to `1.26.x` to match `ci.yml` and `go.mod`.

## 2026-11-06: fixed Windows kill exit code in MCP shutdown test #ci #fix

`TestRealStreamableHTTPMCPServer/shutdown` in `test/mcp_test.go` killed the background proxy with `cmd.Process.Kill()`, which on Windows comes back from `cmd.Wait()` as `exit status 1` instead of a POSIX signal. updated `isExitOk` to accept that on Windows and bumped CI's retired `macos-14` runner to `macos-15`.

## 2026-11-06: smoke-tested GoReleaser snapshot archives and real MCP transports #milestone #decision

ran a full GoReleaser snapshot build and added `scripts/smoke-test-release.sh` to extract and check all 4 multi-arch tarballs end to end (`halberd version`, `halberd lint`, `halberd-stdio` wrapping `halberd-honeypot`, and `halberd-http` scrubbing fake AWS/GitHub/RSA secrets).

also added `--listen` (Streamable SSE) and a JSON-RPC `shutdown` handler to `halberd-honeypot` so `test/mcp_test.go` runs real end-to-end integration tests against live binaries instead of mocks.

## 2026-10-24: rebuilt the site as one MCP sequence session #milestone #decision

the old "keep tour" stacked wax seals, brass, and Roman numerals on top of generic template cards and a purple glow. rebuilt the whole site as a single PostgreSQL sequence diagram with an assistant lane, Halberd's line, and a server lane (refused requests stop at the line, amended replies cross it with redacted keys marked at the boundary).

moved the playground to `/console` on those same lanes and audit logs to `/log`, wiring `src/data/session.test.ts` straight through `public/halberd.wasm` so the page can't claim a verdict the engine doesn't give (first run caught two rule details escaped one level short!). throttled mobile LCP is still 2.75s, something to trim later.

## 2026-10-13: closed fail-open policy and response paths #decision

tightened YAML policy loading to reject unknown keys, multi-doc files, bad dispositions, and string-only constraints on numbers/booleans (keeping `_anchors` for the packs).

HTTP listener defaults to loopback now, rejects cross-origin browser requests, gunzips before inspecting responses, and waits for complete JSON SSE events (failing closed on unsupported encodings or oversized payloads). stdio wrapper also closes host input once the child exits so it never hangs on a dead server, and site copy now avoids overclaiming general prompt-injection detection or read-only SQL.

## 2026-08-07: wrote firewall architecture spec and threat model #milestone

audited `cmd/halberd-http`, `cmd/halberd-stdio`, `internal/policy`, and `cmd/halberd-wasm`, writing up threats T1-T5 and verdict semantics in `docs/FIREWALL_ARCHITECTURE.md`.

## 2026-05-27: added Playwright WASM-bridge contract tests #milestone #decision

Gherkin demos only test the UI *through* the bridge, so a schema drift wouldn't fail if the UI still rendered. added `web/e2e/qa/specs/wasm-bridge.spec.ts` to call `packs()`, `evaluateRequest()`, and `evaluateResponse()` directly on `globalThis.halberd` in headless Chromium, catching drift between `internal/policy` and `cmd/halberd-wasm` that Go tests can't see.

## 2026-05-27: Vercel kept showing its default triangle until we added /favicon.ico #incident

Vercel's project-card scanner ignores SVG favicons and pulls `/favicon.ico` directly (it was picking up `create-next-app`'s leftover triangle!). rendered a multi-res `.ico` from `assets/favicon.svg` and dropped it in.

also wired `@vercel/analytics` and `@vercel/speed-insights` into `web/` (Speed Insights went live right away, Web Analytics stays 404 on Hobby until clicked manually in the dashboard).

## 2026-05-27: Vercel git deploys were failing silently for 11 hours #incident

every git push for ~11 hours had been dying in 4-6s with `Couldn't find any pages or app directory` while the live alias kept serving the last CLI deploy :/ `vercel link` from `web/` only saved `.vercel/project.json` locally and left `rootDirectory` blank on Vercel's side for GitHub pushes. patched `rootDirectory` to `"web"` via the Vercel v9 API and the next deploy went green in 37s.

## 2026-05-26: switched README demos back from mp4 to 1280px GIFs #incident #decision

had swapped README demos from fuzzy 960px GIFs to H.264 mp4 `<video>` tags, then caught right away on GitHub that GitHub's markdown sanitizer strips `<video>` tags outside issue/PR comments! kept mp4 links in `<sub>` for anyone wanting crisp quality and bumped the inline GIFs to 1280px with a 192-color palette.

also learned two `playwright-bdd` quirks while building the 4 Gherkin demo clips: `bddgen` drops `=`-bearing tags like `@slug=...` (switched to a scenario-title map), and `test.afterEach` at module top-level crashes `bddgen` (moved to an `After` hook), plus `onEnd` is the only hook where Playwright has finished flushing videos to disk.

## 2026-05-26: deployed the Next.js + WASM playground to halberd-keep.vercel.app #milestone #decision

shipped the interactive playground (`web/`) compiling `internal/policy` directly to `web/public/halberd.wasm` via `cmd/halberd-wasm` (`syscall/js`) so browser verdicts match the Go binaries byte for byte. committed the 4.6 MiB WASM (~1.4 MiB brotli) to git since Vercel's Node builder shouldn't have to bootstrap Go, with CI rebuilding it to catch drift (plus `scripts/build-wasm.sh` copies `policies/` locally because `//go:embed` forbids `..`).

intially built it with a medieval "keep tour" aesthetic (Manrope, JetBrains Mono, Cormorant Garamond, wax seals) and moved the auto-alias from `halberd-six` to `halberd-keep.vercel.app` using `vercel domains add` (since `vercel alias set` hits deployment-protection 401s on team plans).

## 2026-05-26: GitHub community/community bot auto-closed API-filed discussion #incident

GoReleaser can't set a repo's social-preview image through GitHub's API, so i filed an upstream feature request (`community/community#197021`). funny gotcha: a repo bot auto-closed the first attempt (#197020) after 10 min because GraphQL `createDiscussion` skips the web template's `source:ui` label! had to refile through the web UI.

## 2026-05-26: set up GoReleaser and fixed the GitGuardian alert on honeypot #milestone #incident

added `.goreleaser.yaml` and `release.yml` (switched `version` from `const` to `var` for `-ldflags`, skipped Windows and Docker for v0.1).

five minutes after pushing `cmd/halberd-honeypot`, GitGuardian opened alert #33200784 because the fake `list_users` RSA fixture looked realistic enough to trip their source scanner :/ swapped the body to `...[FIXTURE_NOT_A_REAL_KEY]` inside `BEGIN/END` headers so runtime redaction still catches it without triggering public secret alerts.

## 2026-05-26: shipped response inspection (P4), stdio pipes (P3), and rule packs (P5) #milestone #decision

finished v0.1 across all four planned threat categories (T1, T2, T4, T5):
- `halberd-stdio` uses plain `exec.Cmd` pipes instead of a PTY (PTY line discipline mangles binary tool args), drops blocked notifications silently, and requires `--path` for audit logs so it doesn't collide with child stderr.
- response inspection walks the parsed JSON `result` tree rather than raw bytes (ANSI escapes arrive as `\u001b`, not raw ESC, and raw `\x1b` in test fixtures failed `json.Unmarshal`!) and skips `text/event-stream` in v0.1.
- added `postgres`, `filesystem`, `git`, and `github` rule packs (deny-by-default on mutating tools).

also fixed two concurrency bugs in `internal/audit` flagged by `-race`: `Bus.Stop` closing `b.ch` while `Record` sent (switched to a `done` channel), and Go's random `select` picking buffered sends over `<-done` after `Stop` (checked `<-done` first).

## 2026-05-26: first CI fight, benchmarks, and project kickoff #milestone #incident

started Halberd in Go (`github.com/Builder106/halberd`) as a zero-trust JSON-RPC firewall for MCP servers, rolling a small YAML policy DSL (`yaml.v3` only, no JSON Schema library) and using `-32000` for policy-blocked calls. Apple M1 baseline bench hit 2.6 us/op on blocked `DROP TABLE` and 4.0 us/op on allowed `SELECT`.

first CI run tripped `govulncheck` on pinned Go 1.22 stdlib CVEs and `golangci-lint` couldn't parse Go 1.26 export data until pinned to Go 1.25 with v2 `.golangci.yml` :)

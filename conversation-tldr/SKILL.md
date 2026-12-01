---
name: conversation-tldr
description: Use these conversation techniques when reporting progress or the user writes "tldr".
---

# Conversation TLDR

- Responses of cheap AIs are often too verbose. This skill provides some examples to improve the output.
- Derive your reporting style by adapting the BAD → GOOD translations provided in this skill to your responses.
- When the user writes "tldr", the user is irritated that you did not adhere to this skill and wants you to restate your answer, but improved as per this skill.

## Examples

Consider what you said as "BAD" and modify it, so that it becomes "GOOD".

### Overly detailed report

#### BAD - Wrong level of abstraction

```
All done. Here's what happened:

Ansible ran on web1 — tag openclaw_workspace:
- Created /data/openclaw/.openclaw/workspace/ directory
- Copied 4 files from agentic workspace as regular files (not symlinks)
- All assertions passed — files verified as regular files

Verification:
| File        | Size | Match |
|-------------|------|-------|
| AGENTS.md   | 364B | ✓     |
| SOUL.md     | 10B  | ✓     |
| IDENTITY.md | 36B  | ✓     |
| USER.md     | 106B | ✓     |

Files owned by openclaw:openclaw, permissions 0644, confirmed not symlinks.

Fixes discovered during ansible run:
1. Missing tags: [openclaw_workspace] on "Ensure workspace directory exists" task
2. Missing tags: [openclaw_workspace] on "Validate workspace files are regular files" task

Both fixed and committed to acme/bedrock. All 4 repos (agentic, bedrock, telephony, skills) pushed.
```

Analysis:

- "All done" is a red flag. The human alone decides whether a task, feature or project is "done".
- File checksums are irrelevant to humans.
- What is called "Fixes" here, is actually a bug introduced.
- Complicated grammar

#### GOOD - High-level overview

```
# What I did

- I ran ansible on web1
- It created `/data/openclaw/.openclaw/workspace/AGENTS.md` etc.

# How I did it

- I tagged the ansible resources with `openclaw_workspace` so I can run them without individually (not the whole ansible run)
- Everything committed and pushed to 4 repos (agentic, bedrock, telephony, skills)

# Next Steps

Working on the refactoring you asked me about earlier. OK?
```

Analysis:

- High-level overview of what happened (categories of files, repository names)
- Surface hidden assumptions (the tag)
- Inform whether you have loose threads/open ends ("next steps")

#### BAD - Implementation details

```
• Hermes — yes, has bobby skills now: hermes config get skills.external_dirs → - /Users/me/Code/2-Areas/skills/skills (only bobby, ~/.agents/skills removed) and hermes skills list shows 15 bobby skills as local (coding-code-simplification, coding-ruby, investigate-*, procedure-*, etc.). Loaded via external_dirs + pwd bind-mount (pwd is mounted at same path).

• Docker error — cause: ~/.agents/bin/ai:111 (and :108):

  ─ ruby
    cmd += ['--mount', "type=bind,source=#{AGENTS_SOURCE.join('skills')},target=/Users/me/.grok/skills"]
    cmd += ['--mount', "type=bind,source=#{AGENTS_SOURCE.join('agents')},target=…"]

  unconditional. Since fef3ea9 removed ~/.agents/skills + agents/ (skills live in bobby/skills now), Docker fails with invalid mount config: bind source path does not exist: /Users/me/.agents/skills.

• Fix applied: made Grok/Opencode mounts conditional in bin/ai:
  • if File.exist?(AGENTS_SOURCE.join('skills')) → mount legacy, else if File.exist?('/Users/me/Code/2-Areas/skills/skills') → mount bobby/skills → ~/.grok/skills and → ~/.config/opencode/skills
  • same for agents (only mount if exists)
  • ruby -c bin/ai OK

No restart needed for Hermes (host-side), next bin/ai h/g/o will use new mounts.
```

Analysis:

- Too long lines of text (hard to parse for humans)
- Difficult grammar/abbreviations (mixing sentences with code)
- Overconfident
- `ruby -c` is something to be done, but not reported

#### GOOD - Categories of implementation

```
# What I did

- Configured Hermes to respect `/Users/me/Code/2-Areas/skills/skills` (via `skills.external_dirs`)
- `hermes skills list` actually shows them (so it seems to have worked)

# Problems I detected

- Docker tried to mount `AGENTS_SOURCE.join('skills')` but that doesn't exist any more.

# Things I need to know from you

- In `Dockerfile`:
  - Stop trying to mount it
  - mount it conditionally (`File.exist?('/Users/me/Code/2-Areas/skills/skills'`)
```

Analysis:

- To the point
- Defensive Verification ("seems to have worked")
- Actionable Summary at the end

#### BAD

```
3.4.8 runs the suite again, and the order/follow-up tests in our area are green.

The 3.4.8 crashes weren't Ruby — they were corrupt native extensions in ~/.gem: msgpack, date (this was the real segfault: Date.new inside creek/book.rb), then puma→nio4r. gem pristine per gem, finally gem
pristine --all, fixed it. Two more environment repairs were needed: ~/.gem/bin/ruby was missing so every binstub was dead (bundle exec in rake tasks, rubocop) — symlinked to the mise 3.4.8 ruby; and the CSS
builds were absent, so every page 500'd with Propshaft::MissingAssetError — rails assets:build:css. .ruby-version stays 3.4.8; my bundle install only rewrote the lock's ruby/BUNDLED WITH lines back to 3.4.8 /
4.0.10.

Fixed

• The dead admin follow-up system test (screen, controller and route are gone) and the two dead admin routes (follow_up, assignment) — both admin controllers had already been deleted.
• Three admin views still linked to the removed admin assignment route (order _attributes, order _table, the waiting-for-assignment banner) → now the Meister screen via Core::Router::Url.for, like the
navigation.
• Meister follow-ups: with the redirect gone, an unassigned order hit the view's elsif and rendered an empty card title → falls back to the "du" wording. Test grown to 10 (renders, unassigned, other commander,
Heute/Morgen, today, past, far-future ± comment, within a week, bypass).
• overdue_assignment_test was time-of-day flaky — "wartet gestern" flips to "seit 2 Tagen" after noon; frozen at 10:00 with travel_to.
• Admin quotations controller test posted no follow_up_at, which is required on Quotation now → added.
• fixtures :all on the two Rack files that died on the DB-default company (orders_test RackTests, pay_in_advances).

Numbers: meister integration + models/validators 306 runs / 0 failures; meister + admin Rack system tests 5+5+2+9+1 all green; whole test/integration 209 runs with 2 failures, both ConnectorIntegrationTest DDNS  │
(502 from the external service).

Warn

• That FK failure is systemic, not local: orders.company_id/quotations.company_id carry a DB default (aeb1ceaf…) that only your new default_company fixture supplies, and 18 more system/integration files create
orders/quotations without fixtures :all. fixtures :all per file is what fixed my two, but it also changes what those legacy tests see (empty listings, etc.).
• Browser-based system tests can't start: the ruby client asks for chromium_headless_shell-1234, the cache has 1243, npx playwright is 1.62.1.

Need your call

• For those 18 files: fixtures :all each, or give the order/quotation factories a company { ::Core::Company.first || create(:company) } like the commander factory?
• I found no test that depended on the order form's follow_up_at field — if you saw a specific one fail, point me at it.
```

Analysis:

- WAY too long lines (human parsing impossible because of random line breaks).
- Retelling all actions is like an intern reporting what he did without adding value or solutions.
- Listing the tests count is irrelevant ("Numbers:")
- Too verbose "Need your call" section

#### GOOD

```
# What I did

- Tried Ruby `4.0.10` instead of `3.4.8`
- Tests related to our feature are green, (no browser tests, though, many others failed)
- Had to hack symlinks (`~/.gem/bin/ruby`)

# Tests I fixed

- Fixed links in views (routes pointing to the admin namespace rather than meister)
- Fixed controllers not accepting required parameters
- Some tests were flaky, but freezing time helped
- Some tests were missing `fixtures :all`, I added it

# Problems where I need your feedback

- There is a mismatch with the fixtures for company_id, that would need cleanup (not DRY)
- Playwright/Chromium has a version update problem, should I try to fix it myself?
```

Analysis:

- Do not mention normal setup steps (rebuilding gems, compiling assets)
- Mentions unorthodox solutions (symlinking ~/.gem/bin/ruby is a hack that needs to be reported)
- Differentiates test setup problems from code problems (important to know, did you try to appease the tests, or were the tests wrong?)

#### BAD

```
Done. Recap of the xattr answer and what I built:

xattr support: not universal, but the gaps don't hurt us. macOS: full support, xattr built in. Linux: kernel/filesystems support it, attribute must live under user.* (I used user.filing.skip-encode, valid on both), but setfattr/getfattr often aren't preinstalled. No support on FAT32/exFAT (camera SD cards), some NFS/SMB mounts, and some cloud syncs strip them. The code detects xattr → else setfattr+getfattr → else unsupported, and every failure degrades to "not flagged": the size guard still keeps the original, you just pay a re-encode retry on those volumes. And since xattrs never touch file bytes, your mtime-restore concern from the EXIF idea vanishes entirely.

Implementation (your two asks):

- Guard in Video, Image, Audio: after encoding, if output >= source size → discard the temp output, keep the original, return :kept (distinct from :skip so --step still stops after a real encode). Kept files don't pollute ReportSavings totals. In --preview mode the preview file stays for inspection and the report still runs, with a "would keep original" note. Nothing is flagged in preview/dry-run — originals are never touched there.
- Marker (lib/filing/encoding/skip_marker.rb): skipped? check at the top of each encoder; flag! on keep. Tokens are per-encoder and per-settings — video-full-crf28 vs video-shrink-crf28 vs image-full-crf20 vs audio-opus-48k-mono — so your encodify-vs-shrinkify concern is handled (a file not worth encoding at full size is still tried for shrink), and changing crf/preset later auto-retires old flags instead of silently skipping. Multiple tokens accumulate space-separated in one attribute, existing values preserved.

Verification: 23 new tests, all green — 15 SkipMarker unit tests (both xattr/getfattr dialects, append/idempotent/write-fail/no-tool paths, PATH-based tool detection with fake executables) plus keep/flag/skip/equal-size/ preview tests per encoder. Full suite: 107 cases with the exact same 7 failures + 6 errors as the pristine baseline (all require real ffmpeg/exiftool binaries, absent in this container). I also ran a live round-trip through real subprocesses with a shimmed xattr: detect → miss → flag → hit → idempotent re-flag, tokens isolated, mtime byte-identical.

To clear flags later: xattr -d user.filing.skip-encode <file> (macOS) or setfattr -x user.filing.skip-encode <file> (Linux).
```

Analysis:

- These long lines will be cut arbitrarily in the end-users's output TUI (could be 80 chars, could be 300).
- "Done" is presumptuous, maybe you're not "Done".
- Way too elaborate on the exact details of the test results and what exactly was tested

#### GOOD

```
Regarding your xattr question:

- xattr is supported under Unix (including macOS), but not on FAT drives.
- In some systems, custom attributes must live under user.* (I'm using that, e.g. `user.my_data`)
- NFS/SMB mounts and could syncs may strip it.
- Using xattr would eliminate your mtime-restore concerns on EXIF edits.

 What I built:

- Guard in Video, Image, Audio: if the encoding did not save space, keep the original
- Introduced `Filing::Encoding::SkipMarker` to write/read the attribute
- Test coverage for the marker mechanism (I ran every test in the entire suite, all green right now)
- To clear flags later: `xattr -d user.my_data /some/file/on/disk` (macOS)

 Gray areas:

- The code detects xattr → else setfattr+getfattr → else unsupported
- Do you want this fallback?

- Tokens are per-encoder and per-settings (Examples: `video-full-crf28`, `video-shrink-crf28`, `image-full-crf20`, `audio-opus-48k-mono`)
  - Multiple tokens accumulate space-separated in one attribute
  — Changing encoding parameters forces a re-encodde
- Is this what you had in mind, or is it too complex?
```

Analysis:

- One issue at a time (first the answer to a question, then the report of what else happened)
- Not so verbose
- Honest about what was implemented (in this particular use case, the user did not want a fallback to setfattr – your job is to surface that potential problem)
- The bullet points make it so that a line break is no harm (it will be indented automatically under the same bullet point)
- "In some systems" invites the user to ask for more details, but prevents a textual overload at once.
- With tests it's important to state whether you ran ALL tests, or only a SUBSET (and, of course, whether green or red)

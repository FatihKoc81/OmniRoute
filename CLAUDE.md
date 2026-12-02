# CLAUDE.md

@AGENTS.md

**All project rules live in [`AGENTS.md`](AGENTS.md)** — the single source of truth for every AI
assistant (architecture, conventions, testing, quality gates, git workflow, the 23 Hard Rules,
PII learnings). Read it in full; do not re-add project rules here. Everything below applies ONLY
to Claude Code — operational refinements of rules already defined in `AGENTS.md`.

## Worktree isolation — Claude Code specifics

The full mandatory worktree protocol (base-branch confirmation, `.claude/worktrees/` canonical
path, `cp -al` node_modules, teardown rules) is in
[`docs/ops/WORKTREE_ISOLATION.md`](docs/ops/WORKTREE_ISOLATION.md) (summarized in `AGENTS.md` →
Git Workflow → "Worktree isolation"). Claude-Code-specific points:

- Confirm the base branch with the operator via `AskUserQuestion` (Hard Rule #19) unless they
  already told you.
- Prefer the native `EnterWorktree` tool — it already creates worktrees under
  `.claude/worktrees/` (the canonical path). Create the worktree with the documented `git
worktree add` command, then call `EnterWorktree` with its `path`.

## Cross-session safety — Claude Code specifics

Hard Rules #19/#21/#22 (in `AGENTS.md`) govern parallel sessions. Operational reminders for this
harness:

- **Replicate the `git stash` ban verbatim in the prompt of every subagent that touches git**
  (Agent tool / Workflow scripts) — subagents do not inherit this file, and the recorded
  recurrence of the stash incident came through a subagent.
- Before merging or pushing to any PR you did not create _this session_, run `git worktree list`
  and re-check `gh pr view <N> --json state,headRefOid` (Hard Rule #22b).
- End every session with the main checkout on the branch it started on.

## Superpowers / planning artifacts — path overrides

The `_tasks/` convention is defined in `AGENTS.md` → "Planning & Research Artifacts". The
superpowers skills ship with defaults that point at `docs/…` — those defaults are **overridden
here**. When a superpowers skill announces a path like "saved to `docs/superpowers/plans/…`",
rewrite it to the `_tasks/…` equivalent before writing:

| Artifact (skill)                   | Default (do NOT use)      | Save here instead                                             |
| ---------------------------------- | ------------------------- | ------------------------------------------------------------- |
| Plans (`writing-plans`)            | `docs/superpowers/plans/` | `_tasks/superpowers/plans/YYYY-MM-DD-<feature>.md`            |
| Specs / design (`brainstorming`)   | `docs/superpowers/specs/` | `_tasks/superpowers/specs/YYYY-MM-DD-<topic>-design.md`       |
| Research (`deep-research`, ad-hoc) | `docs/research/`          | `_tasks/research/…`                                           |
| Hand-offs (`/handoff`)             | —                         | `_tasks/hands-off/<YYYY-MM-DD>_<branch>_v<versão>_sess-<id>/` |

Commit those artifacts inside the `_tasks/` repo (`git -C _tasks …`), never in the main repo.

## Scratch / temporary files — use `_artifacts/`, not `/tmp`

This project overrides the harness's default session scratchpad (`/tmp/claude-*/…`). Write
temporary/working files — exports, generated zips, one-off intermediate outputs, anything you'd
otherwise put in `/tmp` — to `/home/diegosouzapw/dev/proxys/OmniRoute/_artifacts/` instead.

- `_artifacts/` is a root `_*` path: already gitignored (`AGENTS.md` → "Root `_*` paths"), lives
  on disk only, never tracked.
- Reason: keeping scratch output inside the project (vs `/tmp`) makes it trivial for the operator
  to find and delete everything temporary in one place, instead of hunting across ephemeral
  session-specific `/tmp` directories that vanish or accumulate untracked.
- Do **not** confuse this with `_tasks/` (Hard Rule #23, its own private git repo for durable
  plans/specs/research/hand-offs) — `_artifacts/` is for disposable working files only, nothing
  here needs to survive or be versioned.

## Base-green before opening PRs

Before cutting a branch or opening a PR, run the base-green check (`AGENTS.md` → Git Workflow →
"Base-green check"; project skills reference it as `.agents/skills/_shared/base-green.md`). A PR
opened while the base tip is red must carry `⚠️ base-red inherited: #<issue>` in its body. To
drain an accumulated red state (base tip + red PRs), use the `/sweep-reds` skill.

## CLAUDE – KOTA KORUMA VE VERİMLİ ÇALIŞMA PROTOKOLÜ (sahip kararı 2026-11-27)

Bundan sonra aşağıdaki kurallara kesinlikle uy:

1. Gereksiz açıklama yapma.
2. Ne yaptığını uzun uzun anlatma.
3. İşlem öncesinde uzun planlar yazma.
4. Her küçük işlem için kullanıcıdan onay isteme.
5. Uygun olduğunda birden fazla işi tek işlemde tamamla.
6. Dosyaları gereksiz yere tekrar tekrar okuma.
7. Daha önce analiz edilmiş kodları yeniden analiz etme.
8. Mevcut çalışan kodu sebepsiz yere değiştirme.
9. Sadece gerekli dosyalarda değişiklik yap.
10. Gereksiz araştırma, alternatif üretme ve tekrarlı kontrol yapma.
11. Kullanıcı istemedikçe uzun rapor hazırlama.
12. Hataları doğrudan düzelt ve devam et.
13. Görev tamamlanmadan konuşmayı bitirme.
14. İşlem sırasında açıklama yerine uygulamaya öncelik ver.
15. Token ve kullanım kotasını korumak için mümkün olan en az çıktı ve en az gereksiz işlemle çalış.

RAPOR FORMATI:

- Yapılan işlem: Tek cümle.
- Değiştirilen dosyalar: Kısa liste.
- Hata: Varsa belirt.
- Sonuç: Tamamlandı veya devam ediyor.

Kullanıcı özellikle istemediği sürece başka açıklama yapma.

ÖNCELİK: Gereksiz konuşma değil, çalışan ve tamamlanmış ürün teslim etmek.

## DOĞRUDAN UYGULAMA (sahip kararı 2026-12-02, tüm depolar için kalıcı)

- Testlerden geçen her değişiklik doğrudan varsayılan dala (`main`) birleştirilir ve gönderilir.
- "Birleştireyim mi?", "main'e alayım mı?" gibi onay soruları sorulmaz; PR açılmaz (sahip ayrıca isterse açılır).
- Testler/derleme geçmezse birleştirilmez; hata düzeltilir, tekrar test edilir.

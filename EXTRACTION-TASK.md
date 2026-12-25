# TASK: Extract LumenPlay product code from private egsp monorepo

For the local agent running on Rick's machine. Read this whole file
before acting. Goal: this repo (Lumenplay) ends up containing the
complete product code, clean history, no internal material. One pass,
no follow-up questions unless a step below says STOP.

## Hard rules

1. **egsp is read-only.** Never modify, commit, or push anything in
   the egsp repository or its local working tree. It is Rick's active
   internal workspace; he may be writing to it right now. Copy FROM
   it only.
2. All writes go to this repo (Lumenplay) / a fresh local folder.
3. Internal material must not appear here, in any commit: `docs/`
   strategy/BP/investor/accounts/period-*/session-*/reading-* files,
   `.claude/`, `.cursor/`, `.grok/`, `CLAUDE.md`, `tools/`,
   `render.yaml`, `.agent-gui-*`. If unsure about a file, exclude it
   and list it in your final report.
4. No secrets. If the scan in step 4 hits anything real, STOP and
   report to Rick; do not push and do not "fix" by editing egsp.

## Steps

1. Clone this repo fresh (it currently contains only README.md,
   README.zh-CN.md, and this task file):
   `git clone https://github.com/Beckettsapere824/Lumenplay.git`
2. From Rick's local egsp checkout, copy into the Lumenplay clone:
   - Directories: `apps/`, `packages/`, `bench/`, `scripts/`, `infra/`
     (exclude `node_modules`, `dist`, `.next`, `build`, `coverage`,
     any `.env`, any `*.local`)
   - Root files: `package.json`, `pnpm-workspace.yaml`,
     `pnpm-lock.yaml`, `tsconfig.base.json`, `.nvmrc`, `.gitignore`,
     `.gitattributes`, `.dockerignore`, `Dockerfile`, `LICENSE`,
     `.env.example`
   - From `docs/` only these four, if present: `DEPLOY.md`, `api.md`,
     `education-and-the-engine.md`, `studio-modes.md`
   - Nothing else. In particular not the rest of `docs/`.
3. Eyeball `.env.example`: every value must be an obvious placeholder.
   If any value looks real, replace it with a placeholder in the
   Lumenplay copy only, and note it in your report.
4. Secret-scan the Lumenplay clone (excluding `.git` and
   `pnpm-lock.yaml`) for: `sk-[A-Za-z0-9]{20,}`, `AKIA[0-9A-Z]{16}`,
   `ghp_[A-Za-z0-9]{30,}`, private-key headers,
   `postgres(ql)?://user:password@` with a non-placeholder password.
   Any real hit = STOP, report file:line to Rick, push nothing.
5. Verify it builds: `pnpm install`, then `pnpm build` and
   `pnpm test` if defined. If something fails, do not silently
   patch product code; record the exact failure in your report and
   add one honest line to README's Status section. A legacy release
   that documents its state beats a silently altered one.
6. Delete this task file (`EXTRACTION-TASK.md`) — it must not remain
   in the finished repo.
7. Commit everything as one commit:
   `LumenPlay: extract product code from private egsp monorepo (internal docs excluded)`
   and push to `main`.
8. Report back to Rick: file count, top-level tree, secret-scan
   result, build/test result, anything excluded as uncertain.

## Acceptance checklist

- [ ] egsp untouched (no commits, no working-tree changes by you)
- [ ] Lumenplay contains apps/packages/bench/scripts/infra + root config
- [ ] No internal docs, no .claude/.cursor/.grok, no CLAUDE.md
- [ ] Secret scan clean, .env.example placeholders only
- [ ] Build/test attempted, result reported honestly
- [ ] EXTRACTION-TASK.md deleted in the same commit
- [ ] README.md / README.zh-CN.md still present and accurate

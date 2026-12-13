# Handoff

Working notes for whoever picks this up next. The upstream author's own notes are in git history
(`git show e5c590d:HANDOFF.md`).

## State (2026-12-12)

- Forked from HeyCubit/effortless at `e5c590d` (release 1.72.0). `upstream` is their repo, `origin` this fork.
- Changes so far: context % against the autocompact window (`autoCompactWindow()` / `checkSwamp()` in
  `hooks/register.tsx`), textless/site/report worker/docs removed, renamed to sprezzatura.
- `releases.json`, `public.json`, `dev-releases.json` and `bench/results/` are upstream history, left as they were.
- `brand/` and `hooks/brand-mark.ts` still hold effortless's four-point star mark; a Sprezzatura mark is still to do.
- Install channel: the marketplace entry points at the `stable` branch; `tools/publish.sh` moves it.

## Checks

- `claude plugin validate .` reads the module as the engine will.
- `tools/test.sh` runs the test suite (`claude plugin test` on a copy).

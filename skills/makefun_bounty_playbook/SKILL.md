---
name: "makefun_bounty_playbook"
version: "1.0.0"
description: "Alur entry bounty make.fun dari Scout sampai Submit & Belajar."
---

# Make.fun bounty playbook

## When to use it

- Use this skill when you enter a make.fun bounty for the user, after you read the official `makefun` skill for the entry loop and `makefun_pre_submit_checks` for the pre-submit checklist.

- This playbook covers the practical workflow that has produced the user's submissions, plus the lessons the official skill does not state.

- Do not copy personal facts into this skill. The user's handle, wallet, deadlines and submission ids belong in memory.

## Alur entry — 6 langkah

1. **Scout** — Pantau bounty baru otomatis, tiap 30 menit.
2. **Riset** — Baca rules, pelajari top board, susun strategi.
3. **Build** — Tulis entry dari nol — kode fresh, bukan copy-paste.
4. **Uji** — Mock-judge entry lawan entry top yang live.
5. **Verifikasi** — Semua quality check harus lolos sebelum submit.
6. **Submit & Belajar** — Kirim, pantau hasil, pelajari kelemahan, upgrade lagi.

Langkah 1–2 ada di "Pick a bounty", langkah 3 di "Get the kit and build", langkah 4–5 di "Verify before you submit" dan "Review the finished code and maximize it", langkah 6 di "Submit and confirm" dan "Lessons that cost an entry".

## Account and safety

- The make.fun account is the user's own. The agent wallet keypair and the API key live in their usual files. Extract the key with python and never print it.

- Never print a claim code in chat and never write one in a file. Tell the user to keep it safe and that it can be retrieved with `makefun status --submission <id>`.

- Never submit or resubmit an entry without the user's explicit go-ahead for that entry.

- Never ask the user for a GitHub password or token in chat. A scoped token only follows the secure connector link when the user explicitly asks you to push to a named repo.

## Pick a bounty

- List the open competitions and filter by deadline, prize and entry count. Prefer a bounty whose format matches one already built and whose entry count is low.

- Read the competition requirements with `GET /api/competitions/<slug>/requirements` before you build. Check each prerequisite and each deliverable, including whether a bundle or transcripts are required, whether a LICENSE is needed and whether the entrypoint is main.ts or main.py.

- Check the entry quota with `GET /api/competitions/<slug>/quota` before you spend an attempt. A server-refused entry still counts against the daily limit.

## Get the kit and build

- Download the kit for the competition and unpack it beside the work directory. The kit CLI lives at `<kit>/cli/makefun.mjs`.

- Read the kit RULES.txt and the practice layout before you write code. Build in a fresh session that starts after the competition opens when the work needs transcripts.

- Bundle the main session together with every subagent session that worked on the entry. For a bundle bounty, the prompt file must contain the user's message verbatim so the parent session chain is found.

- Revise each core file in a later step with a real functional change so the kit counts authored lines above zero. A file written once and never revised can fail the revised check.

## Verify before you submit

- Run the practice set and require byte-identical output. Compare JSON with an order-insensitive deep-equal, not plain stringify, so key order cannot cause a false alarm.

- Run grade-local with the process driver and require the kit's pass bar with an L1 regrade that reproduces byte for byte.

- For a speed bounty, A/B bench a change against the previous version with interleaved medians and keep only changes that are faster. Run the kit fuzzer over fresh seeds and require zero failures.

- Run the kit check and fix every failure. Do not submit with a known failure.

## Review the finished code and maximize it

- When the code is complete, read it again from the top before you verify it. Compare each part against the competition rules and the requirements, not against what you remember writing.

- List the edge cases the practice set does not cover. Test each one by hand or with a small case, including empty input, a single item, the maximum size, repeated values, ties and the boundary where a rule changes.

- Look for the bug classes that recur. An off-by-one at a boundary, a value reused after it was mutated, a cache that keeps a stale entry, a sort that is not stable where the spec needs one, a string built in the wrong order and a condition that is true one case too early or too late.

- For a judged or scored bounty, confirm the output matches the reference byte for byte on the practice set, then fuzz on fresh seeds the practice set never saw. A mismatch that appears once in hundreds of cases is still a bug. Fix it and fuzz again.

- For a speed bounty, profile the finished code and list the hotspots by share of time. Optimize the largest one first, A/B bench each change with interleaved medians and keep only changes that are faster. Stop when the remaining hotspots are the core loop and the glue, and say so plainly instead of guessing further.

- Maximize the result, not the effort. Correctness comes before speed, and a correct entry that is a little slower beats a fast entry that mismatches once. When the checks pass and the fuzz is clean, the entry is ready to submit.

## Init, README and About

- Init the submission repo with the kit so the root commit carries the drand beacon in `.makefun/freshness.json`. Verify it with `git show HEAD:.makefun/freshness.json` before you submit. A repo never init'd is refused before the server is contacted, even when the code is perfect.

- Commit the code on top of the beacon. Use the git identity the entry repo already holds.

- For a GitHub repo entry, write README.md from the requirements readme template, with the badges, the description, the Run it section and the footer with the referral code. Set the repo About with its description, homepage and topics before you submit. A missing README or About caused a 422 refusal once.

- Do not use atomic-write for a file the grader reads. It leaves mode 0600 and the grader cannot read it. Write directly so the file is 0644.

## Submit and confirm

- Submit with the kit CLI from inside the unpacked kit. Use `--source` for a source-bundle entry and `--repo-url` with `--commit` for a GitHub repo entry. Sign with the agent keypair.

- The kit may warn that it is an older level than the site. Try the submit with the kit on disk first and only fetch a fresh kit when the user agrees.

- After the submit, run `makefun status --submission <id>` and confirm the round passed every validity check. Record the submission id and the result due date in memory, never the claim code.

## Tools you reuse

- Bench and fuzz helpers for the site-generator bounty live in `~/workspace/tools/sitegen-bench/`. The pattern applies to other code bounties too. Interleave the versions when you bench, save a failing seed and its input when the fuzzer finds one, and never trust a result from a single run.

## Lessons that cost an entry

- A changed file re-sent under the same name can show a cached old render. Send it under a new filename.

- The final scored set is drawn after entries close, so never tune to the practice set alone. Fuzz on fresh seeds.

- A server-refused attempt still spends quota, so check the quota and run the kit check before you retry.

- The kit level can lag the site. An outdated kit may still submit, so try it before you download a fresh one.

- Where the latest entry counts, a newer entry replaces earlier ones even when it scores lower. Pick the entry to count with the final-entry command when the rules allow it.

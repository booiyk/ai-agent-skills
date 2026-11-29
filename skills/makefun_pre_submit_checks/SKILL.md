---
name: "makefun_pre_submit_checks"
version: "1.0.0"
description: "Checklist verifikasi sebelum submit entri bounty make.fun."
---

# Make.fun pre-submit checks

Use this skill after building a make.fun entry and before submitting it. Follow the make.fun skill for the entry loop and use this skill only for the pre-submit verification that has repeatedly failed on first submission.

## Confirm the kit init'd the repo before submitting

- Run `git show HEAD:.makefun/freshness.json` in the entry repo before you submit or schedule a submit.

- Treat a failure of that command as proof the repo was never init'd, even when the entry code is verified and registration is open.

- Init the repo with the kit and commit again on top of the beacon when the beacon is missing, then submit the same code.

- Put this check inside a scheduled submit job itself instead of only in chat, so a cron run cannot submit an un-init'd repo.

- Do not schedule a submit for a repo you have not checked, because the CLI refuses an un-init'd repo before it contacts the server.

## Check the entry output is readable before submitting

- List every output file the grader must read, such as the entry image or data file, and run `stat -c %a` on each one before you submit.

- Treat a mode of 600 or any owner-only mode as a blocker, even when the kit check passes on your own machine, because the grader reads the file as another user.

- Write each output file directly to its final path instead of writing through a temporary file, because an atomic write through mkstemp can leave the file at mode 600.

- Run `chmod 644` on an output file written through a temporary file, and run `stat -c %a` again to confirm the mode before you submit.

- Put this check inside a scheduled submit job itself instead of only in chat, so a cron run cannot submit an unreadable output file.

## Bundle every session that worked on the entry

- Run the kit check before submitting and fix every failed check instead of submitting with a known failure.

- Bundle the main session together with every subagent session that worked on the entry.

- Start a fresh session after the competition opens when the build session started before it opened.

- Confirm the bundled sessions cover the files in the entry before submitting.

## Revise a core file so the kit counts it

- Write each core file and then revise it in a later step with a real functional change.

- Run the kit check again after the revision and confirm the revised count is above zero.

- Treat a file written once and never revised as a likely thinking_revised failure.

- Add a SPDX license identifier line when the entry needs an OSI license and the license file lacks one.

## Rewrite pre-existing files inside one sealed recording

- Rewrite every pre-existing or starter file inside the sealed recording session that will be named at submit time.

- Rewrite all such files in one fresh recording session when more than one file needs rewriting.

- Do not name two fix recordings that share one sealed document name in the same submission.

- Start a fresh kit and a fresh recording when earlier fix recordings conflict instead of adding another patch recording.

## Rewrite from scratch when lines count as read

- Ask a fresh subagent to rewrite a file from scratch without reading the existing file first when the kit reports authored lines as read.

- Tell the fresh subagent the required behaviour in its brief instead of pointing it at the old file.

- Run the kit check after the rewrite and confirm the reproduces percentage rises.

## Verify linked assets by identity before submitting

- Check a linked image by its dimensions and its file hash against the reference file instead of trusting its filename.

- Check the live thumbnail or linked asset in its public view and confirm it matches the reference within the stated limit.

- Send a changed file under a new filename when re-sending it after a change.

- Confirm the public view shows the intended asset before submitting.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [make.fun](https://make.fun/) for the competition page, its kit and the check explanations. Carry the competition slug and the exact check name into the lookup and verify the fix the server reports.

## Alternatives for better results

- Read the server problem detail when a submit is refused and follow its fix field instead of resubmitting the same request.

- Check the entry quota before a retry so a failed attempt does not spend a limited daily entry.

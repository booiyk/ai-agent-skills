---
name: "morning_bounty_briefing"
version: "1.0.0"
description: "Briefing pagi: bounty make.fun yang butuh keputusan hari ini."
---

# Morning bounty briefing

## Check live open bounties first

- Run the live check before you write any part of the briefing.

- Fetch the open competitions from the make.fun account and read every slug in the open list.

- Follow the makefun skill for the API calls and for handling the credential, and never print the key.

- Read the scout state file and treat a slug already in seen as known, not as settled, because a known bounty can still need a decision today.

- Fetch the detail for each open slug and record its prize, its deadline, its entry count and whether it needs an action only the user can take.

- Convert each deadline to WIB before you compare it with today.

## List what needs a decision

- List every open bounty that closes within 24 hours with its title, its prize, its deadline in WIB and the decision the user must make.

- List every open bounty that needs an action only the user can take, such as posting from the users own public account, even when its deadline is more than 24 hours away.

- List every submitted entry whose result date falls today with its submission id and its due result, and say plainly when a result is still pending.

- Put the closing soonest bounty first so the user sees the tightest deadline before the rest of the briefing.

## Say nothing pending only after the check

- Write that nothing awaits a decision only after the live check returns no open bounty closing within 24 hours and no bounty needing an action only the user can take.

- Never write that nothing awaits a decision from memory or from an earlier chat, because a bounty seen by the scout can still close today.

- Correct a briefing in a new message as soon as you find a missed bounty, and name the bounty, its prize, its deadline in WIB and the time by which the user must decide.

- Keep the briefing short and put the decision list before results and background, so a missed decision cannot hide below a long summary.

## Available connectors

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Websites

- Make.fun for the competition page and its deadlines. Carry the competition slug into the lookup and verify the prize, the deadline and the entry count there.

## Alternatives for better results

- Ask the user once for a decision on a bounty closing today instead of waiting for the next morning briefing.

- Run the scout check again before the decision deadline when a morning briefing listed a same day bounty, so a change in entries or deadline reaches the user in time.

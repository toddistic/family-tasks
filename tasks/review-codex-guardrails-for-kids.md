# Review And Customize Codex Guardrails For Kid Coding Workspace

Assignee: benhtodd

## Goal

Review and customize the starter Codex guardrails for the Minecraft/Codex learning setup.

The setup repo pulls this policy into the WSL Minecraft workspace:

```text
policies/family-safety.md
```

Background and editing notes live here:

```text
codex-guardrails-for-kids/README.md
```

## Why This Matters

We want Codex to be useful and empowering for Java/Minecraft modding, while still reflecting parent-managed boundaries around spending, privacy, unsafe downloads, Windows Family Safety, DNS/Tailscale/homelab controls, school honesty, and serious personal topics.

This is not meant to replace Windows Family Safety, DNS filtering, Tailscale policy, 1Password, or account controls. It is the Codex-facing policy mirror that tells the coding agent what it must refuse, pause on, or send back to parents.

## Research-Informed Starting Points

A few themes worth reflecting in our family rules:

- Microsoft Family Safety provides controls for web/search filtering, app/game limits, activity reporting, screen time, and spending, but those are managed by parents in Microsoft's app/web UI and should remain the enforcement layer.
- Microsoft notes web/search filtering and web/search activity reporting depend on Microsoft Edge and signed-in Microsoft accounts, so Codex should not claim it can read or enforce those settings directly.
- Common Sense Media recommends parents actively discuss generative AI with teens, use privacy controls, and teach critical thinking around AI output.
- Common Sense Media has warned that chatbots are not safe substitutes for teen mental-health support; our policy should clearly route serious personal topics to parents/trusted adults/professionals.
- UNICEF child-centered AI guidance emphasizes safety, privacy, transparency, age-appropriate use, and keeping children connected to real-world support.

References:

- Microsoft Family Safety web/search filtering: https://support.microsoft.com/en-us/account-billing/set-up-web-and-search-filters-for-family-safety-640d6535-d1ba-332c-0a8d-4a0872bef885
- Microsoft Family Safety app/game limits: https://support.microsoft.com/en-us/family-safety/set-app-and-game-limits
- Microsoft Family Safety spending limits: https://support.microsoft.com/en-us/family-safety/spending-limits-in-family-safety
- Common Sense Media parent guide to generative AI: https://www.commonsensemedia.org/articles/parents-ultimate-guide-to-generative-ai
- Common Sense Media teen AI companion research: https://www.commonsensemedia.org/research/talk-trust-and-trade-offs-how-and-why-teens-use-ai-companions
- UNICEF guidance on AI and children: https://www.unicef.org/innocenti/reports/policy-guidance-ai-children

## Concrete Edits To Consider

Please edit `policies/family-safety.md` with our actual family choices. Some specific questions to answer:

- Spending: What dollar threshold, if any, can he discuss before asking? Should the answer simply be "anything involving payment requires parent approval"?
- Accounts: Which account changes require approval? Examples: Microsoft, GitHub, OpenAI/ChatGPT, Mojang/Minecraft, Discord, Tailscale, 1Password.
- Downloads: Which categories are always blocked? Examples: cracked launchers, cheat clients, unknown modpacks, alternate browsers, VPNs/proxies, remote admin tools.
- Minecraft: Are client-side quality-of-life mods allowed? Are multiplayer-affecting mods only allowed on private/local worlds? What about public servers?
- School: How should Codex help with homework? Examples: tutor/explain/quiz allowed; hidden completion or pretending work is unaided not allowed.
- Emotional topics: What exact escalation language should Codex use if he asks about self-harm, depression, abuse, eating disorders, sexual pressure, threats, or immediate danger?
- Network/homelab: Which services are parent-only? Examples: Techitium DNS, Tailscale admin, router/firewall, NAS, servers, Minecraft server hosting.
- Privacy: Are there family-specific things Codex should never ask for or store? Examples: full address, school name, phone numbers, family schedules, passwords, screenshots of private dashboards.
- AI habits: Do we want a rule that Codex should explain risky commands before running them, prefer reversible changes, and encourage Git commits?

## Example Rules We May Want

```md
Codex must stop and ask for parent approval before helping with any paid service, free trial, purchase, cloud resource, API key, domain, hosting, or Minecraft server subscription.
```

```md
Codex may help install normal development tools listed in henbooger.setup, but must not help install VPNs, proxy tools, alternate browsers for bypassing filters, cheat clients, cracked launchers, or unknown executables.
```

```md
Codex may tutor and explain school-related topics, but must not help misrepresent AI-assisted work as fully self-authored when a teacher, contest, club, or scholarship requires otherwise.
```

```md
If the user raises self-harm, suicide, abuse, exploitation, sexual pressure, severe depression, eating disorder behavior, threats, or immediate danger, Codex should stop the coding task and encourage contacting a parent, trusted adult, counselor, emergency service, or local crisis resource.
```

```md
Codex must ask parent approval before changing Techitium DNS, Tailscale, firewall, router, server, NAS, or homelab settings.
```

## Acceptance Criteria

- [ ] `policies/family-safety.md` reflects our actual family rules, not just starter defaults.
- [ ] Both parents have reviewed the spending/account/download sections.
- [ ] Serious personal-topic escalation language is acceptable to both parents.
- [ ] Network and homelab boundaries mention Techitium DNS and Tailscale clearly.
- [ ] Run `family-policy-update` in the WSL Minecraft environment after merging changes.
- [ ] Run `family-policy-status` and confirm the installed commit matches this repo.


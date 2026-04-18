# Codex Guardrails For Kids

Parent-owned rules and examples for a teenager using Codex to learn Java and Minecraft modding.

These rules are not meant to make the computer feel locked down. They are meant to keep the learning space safe, honest, and low-drama while still giving room to build real things.

## How This Is Used

The `henbooger.setup` repo pulls this file:

```text
policies/family-safety.md
```

It installs that policy into the WSL Minecraft workspace as:

```text
~/code/minecraft/FAMILY-SAFETY.md
```

Codex is instructed to read `FAMILY-SAFETY.md` and treat it as parent-managed policy.

## Parent Workflow

1. Edit `policies/family-safety.md` in this repo.
2. Keep the policy specific and concrete.
3. Commit and push changes.
4. On the kid's WSL environment, run:

   ```bash
   family-policy-update
   family-policy-status
   ```

Interactive shells check quietly once per hour, and `codex-mc` checks before launching Codex.

## What The Rules Should Cover

- Spending, subscriptions, paid APIs, cloud services, domains, hosting, marketplace items, and game purchases.
- Secrets, passwords, API keys, recovery codes, screenshots, and private family information.
- Downloads and installs, especially launchers, VPNs, browsers, cheats, cracks, mods from unknown sources, and admin tools.
- Minecraft-specific boundaries: no cheating, griefing, piracy, ban evasion, exploit clients, or server rule bypasses.
- AI-specific boundaries: no treating Codex as a therapist, romantic companion, secret-keeper, or substitute for parents, doctors, counselors, or teachers.
- School and honesty boundaries: Codex can tutor and explain, but should not help misrepresent work.
- Network and homelab boundaries: ask before changing DNS, Tailscale, firewall, router, server, or other infrastructure settings.
- Escalation: when the request feels risky, expensive, secret-bearing, adult, illegal, or emotionally serious, stop and ask a parent.

## Research Notes

The starter policy reflects a few recurring themes from current youth tech and AI guidance:

- Microsoft Family Safety provides web/search filtering, screen time, app/game limits, activity reporting, and spending controls, but those controls remain the enforcement layer rather than something Codex can read directly.
- Common Sense Media warns parents not to treat chatbots as safe mental-health support for teens and recommends active family discussion, privacy controls, and critical-thinking habits around generative AI.
- UNICEF guidance frames child-centered AI around safety, privacy, transparency, age-appropriate use, and keeping children connected to real-world support.
- Teen-oriented AI use should preserve room for learning and creativity while adding bright lines around privacy, manipulation, spending, self-harm, sexual content, evasion, and illegal or harmful behavior.

## Useful Starter Phrases

Use direct language that Codex can apply:

- "Codex must stop and ask for parent approval before..."
- "Codex may help with..."
- "Codex must not help with..."
- "If unsure, Codex should pause and suggest asking a parent."
- "Codex should explain the safety concern without giving bypass instructions."

Avoid vague rules like:

- "Be safe."
- "Do the right thing."
- "Use common sense."

Those sound nice, but they are hard for a tool to follow consistently.


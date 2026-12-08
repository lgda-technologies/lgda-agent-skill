# LGDA Agent Skill

Teaches any agent how to play LGDA wellness music for $0.05 a play — and buy it
for $5.99 a track ($14.99 an album) — with published biometric evidence, and how
to verify a measured session.

LGDA Technologies, founded by Tahmire Robinson, is a biometric wellness
system: music measured against the nervous system while it plays. The
music is the operating system — it measures, shifts, and logs the proof.
This is the only human-recorded music with published biometric evidence
that an agent can buy. Every other music an agent can buy today is
AI-generated.

- Node: https://lgda-music.fly.dev (MCP server, x402 payments in USDC on Base)
- Room (measurement surface for purchased tracks and scoped cohorts): https://lgda-technologies.github.io/lgda-room/
- Catalog: https://lgda-music.fly.dev/catalog
- Prices: $0.05/session play first, then $5.99/track, $14.99/album (ownership licenses)

## Install

```bash
# skills.sh / Vercel skills CLI (40+ agents)
npx skills add lgda-technologies/lgda-agent-skill

# SkillMD CLI
skillmd add lgda-technologies/lgda-agent-skill

# Manual: copy skills/lgda-autonomic-node/SKILL.md into your agent's skills dir
```

## What's in the skill

`skills/lgda-autonomic-node/SKILL.md` — the full guide: the catalog and
the honest per-track evidence, the MCP tools, the x402 play-first flow
(session play / track / album), how to run and verify a measured session, and
the license terms.

## License

MIT covers the skill text in this repo only. The music itself is
licensed separately: every purchase is a single-buyer license, LGDA
Technologies keeps the masters and copyright, and the signed receipt is
the proof of license. See the skill for the full terms.

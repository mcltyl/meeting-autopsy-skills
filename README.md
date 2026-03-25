# 🔬 Meeting Autopsy

> That meeting just ended. What was the ONE decision? Who owes WHAT by WHEN?

---

## What This Is

Meetings generate fog. Lots of talking, vague agreements, "we should..." without "who will..."

1 week later: "Wait, I thought YOU were doing that?"

This skill extracts clarity in 2 minutes:
- The ONE decision made (or "none")
- Action items: WHO / WHAT / BY WHEN
- Next interaction defined

---

## When to Use

- Immediately after a meeting ends
- Back-to-back calls, can't remember what happened
- Discussion was long, outcomes unclear

---

## Installation

```
Add to your agent skills: https://github.com/mcltyl/meeting-autopsy-skills
```

### Claude Code / Codex CLI
```bash
claude mcp add --scope user meeting-autopsy-skills https://github.com/mcltyl/meeting-autopsy-skills
```

---

## Compatible With

![Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-blue)
![Codex CLI](https://img.shields.io/badge/Codex%20CLI-compatible-green)
![OpenClaw](https://img.shields.io/badge/OpenClaw-compatible-purple)

---

## The 2-Minute Autopsy

| Question | Time | Output |
|----------|------|--------|
| What was decided? | 30s | ONE sentence |
| Who owes what by when? | 60s | Action items table |
| What's next? | 15s | Next meeting/trigger |
| What was unsaid? | 15s | Optional dynamics |

### Output Format

```
## [Meeting] — [Date]
**Decision:** Launch date is April 15
**Actions:**
- [ ] @Sarah: Send deck (by Fri)
- [ ] @Me: Review proposal (by Mon)
**Next:** Sync on Thursday 2pm
```

---

## Related Skills

- [Post-Meeting Rescue](https://github.com/mcltyl/post-meeting-rescue-skills) — Similar but focuses on commitment capture
- [Promise Debt Tracker](https://github.com/mcltyl/promise-debt-tracker-skills) — Track your commitments over time

---

## 👤 Author

**Marcel Lin (mcltyl)**

- LinkedIn: [tingyulintyl](https://www.linkedin.com/in/tingyulintyl)
- GitHub: [@mcltyl](https://github.com/mcltyl)

---

## ☕ Support

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow?style=flat&logo=buy-me-a-coffee)](https://buymeacoffee.com/mclty)

---

## 🔗 More Skills

See all skills at [mcltyl.github.io](https://mcltyl.github.io) or [Skill Vault](https://github.com/mcltyl/skill-vault)

---

## License

MIT

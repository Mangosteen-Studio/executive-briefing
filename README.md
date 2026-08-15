# Executive Briefing

**Turn executive meetings into business outcomes.**

Executive Briefing is a free AI skill that helps account executives qualify, sell, design, and run executive briefings or executive demos with the right business case, executive incentive map, audience plan, point of view, speakers, agenda, role ownership, and follow-up artifacts.

It works inside Claude, ChatGPT, Gemini, Codex, Cursor, Claude Code, Gemini CLI, or any AI tool where you can paste a markdown skill.

[greenfield.tools/executive-briefing](https://greenfield.tools/executive-briefing)

---

## What it does

Most executive briefings fail because they are treated like calendar logistics. Book a room, invite a speaker, build a deck, hope the customer executives care.

Executive Briefing treats the meeting as a business outcome first.

It walks the AE through a disciplined enterprise briefing process:

1. **Mode and meeting status** - full briefing, executive demo, or not sure; booked or still being sold
2. **Briefing business case / Go-No-Go** - prove the resource ask before EBC, executive, product, or engineering time gets requested
3. **Account context and Greenfield bridge** - reuse a Greenfield Account Brief if one exists
4. **Enterprise intelligence and connection graph** - map DEF 14A / annual report signals, board pressure, and warm relationship paths
5. **Champion and meeting owner** - verify who is carrying the meeting internally
6. **Customer executive audience map** - who is in the room, what they care about, how they communicate, and what not to say
7. **North Star outcome** - the one sentence every decision cascades from
8. **Why this briefing, why now** - the business trigger that earns executive time
9. **Executive point of view** - current state, tension, insight, future state, and cost of inaction
10. **Account team sync and speaker selection** - align the external win, internal win, strategic host, operational lead, and speaker roles
11. **Resources and role ownership** - EBC path or DIY path without turning the AE into a concierge
12. **Pitch, agenda, and run of show** - customer-facing and internal versions with a MAP bridge
13. **Speaker calibration and Murder Board** - stress-test uncomfortable questions and bridge-and-pivot answers
14. **Follow-up, MAP, and internal intelligence return** - action register, shared vision map, executive recap, product feedback loop, and next-step plan

The final output is an **Executive Briefing Plan**.

When the AI has research access, it should also look up the seller's own company resources: Executive Briefing Center pages, customer briefing programs, innovation centers, field marketing support, and executive meeting resources. For customer executives, it looks beyond title and LinkedIn: public talks, YouTube interviews, podcasts, webinars, earnings-call quotes, investor materials, annual reports, proxy statements, DEF 14A filings, board context, and conference appearances can all shape the point of view and agenda.

---

## How to use

1. Copy the contents of [`SKILL.md`](./SKILL.md).
2. Paste it as the first message in a new conversation with your AI tool.
3. Say: `Run Executive Briefing for [Company Name]`.
4. Answer one question at a time.
5. Receive the Executive Briefing Plan.

No login. No paywall.

---

## When to use this vs the other Greenfield skills

- **Greenfield**: use when you do not have the meeting yet and need to find the account angle, warm path, executive route, and first outreach.
- **Executive Briefing**: use when you are trying to sell an executive meeting, plan a booked executive meeting, or prepare an executive demo.
- **Account Expansion**: use when the account is already a customer and you need to decide whether expansion is earned before asking executives for more.
- **POV**: use when you already have evidence and need the financially grounded point of view, business case, briefing pitch, or champion-forwardable narrative.
- **QBR**: use when you need an internal sales QBR, customer QBR, EBR, renewal review, value review, pipeline review, or next-quarter action plan.

They work together. If you already ran Greenfield, paste the Account Brief into Executive Briefing when it asks. If a QBR or expansion run reveals the need for an executive meeting, use this skill to turn that insight into a meeting plan.

---

## What's in the repo

```text
executive-briefing/
├── SKILL.md                 The skill itself
├── EXECUTIVE_BRIEFING.md    Copy-friendly canonical markdown
├── README.md                Project overview
├── LICENSE                  MIT license
└── agents/openai.yaml       Skill metadata
```

---

## Built by

[Mangosteen Studio](https://mangosteen.studio) - AI tooling for account executives, by an account executive.

Part of the Greenfield suite: [greenfield.tools](https://greenfield.tools)

---

## License

MIT. Use it, modify it, fork it, ship it.

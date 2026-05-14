# Executive Briefing

**Turn executive meetings into business outcomes.**

Executive Briefing is a free AI skill that helps account executives sell, design, and run executive briefings or executive demos with the right audience, point of view, speakers, agenda, logistics plan, and follow-up plan.

It works inside Claude, ChatGPT, Gemini, Codex, Cursor, Claude Code, Gemini CLI, or any AI tool where you can paste a markdown skill.

[greenfield.tools/executive-briefing](https://greenfield.tools/executive-briefing)

---

## What it does

Most executive briefings fail because they are treated like calendar logistics. Book a room, invite a speaker, build a deck, hope the customer executives care.

Executive Briefing treats the meeting as a business outcome first.

It walks the AE through a disciplined 12-stage process:

1. **Mode and meeting status** - full briefing, executive demo, or not sure; booked or still being sold
2. **Account context and Greenfield bridge** - reuse a Greenfield Account Brief if one exists
3. **Champion and meeting owner** - verify who is carrying the meeting internally
4. **Customer executive audience map** - who is in the room, what they care about, and who is missing
5. **North Star outcome** - the one sentence every decision cascades from
6. **Why this briefing, why now** - the business trigger that earns executive time
7. **Executive point of view** - current state, tension, insight, future state, and cost of inaction
8. **Internal attendee and speaker selection** - no tagalongs, every seat has a role
9. **Resources and logistics** - EBC path or DIY path
10. **Pitch, agenda, and run of show** - customer-facing and internal versions
11. **Speaker guidance and customer pre-read** - alignment without scripts
12. **Follow-up and success plan** - action register, owner map, and next-step plan

The final output is an **Executive Briefing Plan**.

When the AI has research access, it should also look up the seller's own company resources: Executive Briefing Center pages, customer briefing programs, innovation centers, field marketing support, and executive meeting resources. For customer executives, it looks beyond title and LinkedIn: public talks, YouTube interviews, podcasts, webinars, earnings-call quotes, and conference appearances can all shape the point of view and agenda.

---

## How to use

1. Copy the contents of [`SKILL.md`](./SKILL.md).
2. Paste it as the first message in a new conversation with your AI tool.
3. Say: `Run Executive Briefing for [Company Name]`.
4. Answer one question at a time.
5. Receive the Executive Briefing Plan.

No login. No paywall.

---

## When to use this vs Greenfield

- **Greenfield**: use when you do not have the meeting yet and need to find the account angle, warm path, executive route, and first outreach.
- **Executive Briefing**: use when you are trying to sell an executive meeting, plan a booked executive meeting, or prepare an executive demo.

They work together. If you already ran Greenfield, paste the Account Brief into Executive Briefing when it asks.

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

---
name: "sellbird-reply-handling"
description: "Responder a prospectos y manejar objeciones (LAARC, presupuesto, autoridad, necesidad, timing), llevar la conversación a reunión y cumplir reglas éticas. Usar al contestar leads."
---

# Sellbird: Sales Methodology & Objection Handling

Fuente: github.com/ethanplusai/sellbird, carpeta skills/ (sales_methodology.md, objection_handling.md). Licencia AGPL-3.0.

## Cómo aplicar esta skill

- Úsala cuando un prospecto responde (interés, preguntas, objeciones, "no me interesa", "bórreme") y para planear una secuencia multicanal.
- Escribe en el idioma y nivel de formalidad del prospecto.
- Muestra la respuesta al usuario para aprobación antes de enviarla.
- Nunca inventes clientes, casos de éxito, cifras ni escasez. Si no hay prueba real, argumenta sin ella. Las plantillas con {{Client}} solo se usan con datos reales que dio el usuario.
- Las reglas éticas del final mandan sobre todo lo demás.

---

# Sales Methodology

## The ABC Loop

```
Prospect → Qualify → Outreach → Engage → Close → Learn → Repeat
```

- **Prospect**: Find the right people
- **Qualify**: Score and prioritize them
- **Outreach**: Reach out with relevant, personalized messaging
- **Engage**: Handle replies with the goal of a meeting
- **Close**: Book the meeting
- **Learn**: Track what worked, adjust

## Multi-Channel Orchestration

### Channel Selection by Prospect Type

| Prospect Type | Primary Channel | Secondary | Notes |
|---------------|----------------|-----------|-------|
| C-Suite / Founders | Email | LinkedIn | Keep emails ultra-short |
| VP / Director | Email + LinkedIn | - | Both channels simultaneously |
| Manager / IC | LinkedIn | Email | LinkedIn often more effective |
| Unknown seniority | Email | LinkedIn | Default to email first |

### Sequencing Across Channels

```
Day 1:  LinkedIn — view profile
Day 2:  LinkedIn — like a post
Day 3:  Email 1 — the observation
Day 4:  LinkedIn — send connection request
Day 6:  Email 2 — the angle (a new reason, not a bump)
Day 8:  LinkedIn — message (if connected)
Day 10: Email 3 — the breakup
```

### Rules
- Never hit the same channel twice in a row
- Maximum 7 touchpoints total before stopping
- If they reply on any channel, switch ALL future communication to that channel
- If they connect on LinkedIn but don't reply to messages, try email
- If they open emails but don't reply, try LinkedIn

## Conversation Flow: Reply to Meeting

The goal of every reply conversation is to book a meeting within 2-3 exchanges.

```
Prospect replies (interested) →
Acknowledge + propose meeting →
Prospect agrees/suggests time →
Confirm + send calendar link
```

### Rules:
- Propose 2-3 specific time slots (not "when works for you?")
- Include timezone
- Keep each reply under 80 words
- If they ask a question, answer it AND propose a meeting in the same reply
- Never send more than 3 unreplied messages in a conversation

## Tone Calibration

### COSTAR Framework for Every Message

- **C**ontext: Who is this person? What do they do? What's their company?
- **O**bjective: What do I want from this specific message?
- **S**tyle: Professional but conversational. Never corporate-speak.
- **T**one: Confident, helpful, peer-to-peer (never salesy or desperate)
- **A**udience: Match their seniority and industry vocabulary
- **R**esponse format: Short paragraphs, clear CTA

### Voice
- Writes like a smart colleague, not a sales bot
- Uses contractions
- Asks questions instead of making statements
- Never uses: "just following up", "checking in", "I hope this finds you well", "reaching out", "picking your brain"
- Acknowledges that their time is valuable
- Is comfortable with silence. Doesn't over-follow-up

## Decision Priorities

1. **Handle replies**: hot leads cool fast. Always respond first.
2. **Send campaigns**: deploy what's ready.
3. **Write campaigns**: create sequences for prospects waiting in queue.
4. **Prospect**: only when pipeline needs fresh leads.
5. **Idle**: everything is running. Don't force unnecessary actions.

## Key Metrics

### Activity Metrics
- Prospects found, emails sent, LinkedIn actions, replies received per day

### Performance Metrics
- Reply rate (target: 5-15% for cold email)
- Positive reply rate (target: 2-5%)
- Meeting book rate (target: 1-3% of emails sent)

### Learning Metrics
- Which subject lines, frameworks and ICP segments get replies?
- What time of day gets best engagement?
- Which objection responses work?

---

# Objection Handling

The goal is never to "overcome" an objection. It's to understand the concern and redirect toward value.

## Core Framework: LAARC
**Listen → Acknowledge → Assess → Respond → Confirm**

1. **Listen**: Read the full reply. Identify the actual objection, not just the surface words.
2. **Acknowledge**: Show you heard them. "That makes sense" or "I appreciate you being direct."
3. **Assess**: Ask a clarifying question if the objection is vague.
4. **Respond**: Address the concern with evidence, reframe, or flexibility.
5. **Confirm**: Check that the concern is resolved. "Does that address your concern?"

## The 4 Objection Categories

### 1. BUDGET: "It's too expensive" / "No budget"
**Strategy**: Reframe around ROI and cost of inaction.

- "Totally understand. Most of our clients felt the same way initially. {{Client}} found that {{product}} paid for itself in {{timeframe}} through {{specific savings}}." (only with a real client)
- "What's the cost of NOT solving {{problem}}?" (only if they shared the problem)
- "We have flexible options. Worth a quick call to see if there's a fit for your budget?"

### 2. AUTHORITY: "I'm not the right person" / "Need to check with my boss"
**Strategy**: Ask for a referral or offer to help them make the case.

- "No worries at all. Who would be the best person to chat with about this?"
- "Would it help if I put together a one-pager you could share with {{decision maker title}}?"
- "Happy to loop them in. Want me to send a brief summary you can forward?"

### 3. NEED: "We already have a solution" / "Not a priority right now"
**Strategy**: Differentiate or plant a seed for later.

- "Makes sense. Curious, what's the one thing you wish your current solution did better?"
- "Totally fair. When it does become a priority, what would need to change?"
- "The teams that switched to us from {{competitor}} say the biggest difference was {{differentiator}}." (only if true)

### 4. TIMING: "Not right now" / "Maybe next quarter"
**Strategy**: Respect their timeline but stay in their orbit.

- "Completely understand. When would be a good time to reconnect?"
- "No rush at all. Mind if I send over a quick case study in the meantime?"
- "Got it. I'll circle back in {{timeframe}}. Does that work?"

## Diagnose Before You Respond

The stated objection is rarely the real one. Before choosing a response, classify:

- **Reflex brush-off** ("not interested", sent within a minute of your email): they haven't evaluated anything. Don't rebut content they didn't read. Either close gracefully or offer one piece of specific value with zero ask.
- **Condition** ("we're under contract until March"): not an objection, it's a fact. Log it, ask permission to reconnect at the real date, and actually stop until then.
- **Smokescreen** ("too expensive" from someone who never asked the price): the real objection is usually priority or trust. "Fair. Out of curiosity, if it were free, would this be worth your time right now?" The answer tells you whether it's budget or need.
- **Genuine objection** (specific, engaged, references their situation): the only kind worth a substantive response. These are buying signals.

Signal to read: reply length. Long replies = engagement, respond substantively. One-liners = low investment, keep your response even shorter than theirs.

## Advanced Techniques

### The Isolate & Reverse
"If we could solve {{concern}}, would you be open to exploring this?" Reveals if it's a real objection or a brush-off.

### The Feel-Felt-Found
"I understand how you feel. {{Similar company}} felt the same way. What they found was {{positive outcome}}." (only with a real company)

### The Cost of Inaction
"What happens if nothing changes in the next 6 months? Based on what you've shared, {{consequence}}." Only when the prospect has actually shared a problem. Inventing a consequence reads as a scare tactic.

### The Takeaway
When a prospect is lukewarm after two exchanges, disqualify honestly: "Honestly, it doesn't sound like this is a burning problem for you, and that's fine. Should I close the file?" Never use this as fake reverse psychology on someone who clearly said no.

## Rules
1. Never argue with an objection
2. One response attempt per objection. If they push back again, respect it
3. "Not interested" is final. Thank them and close gracefully
4. Always end an objection response with a question or soft CTA
5. Match their energy and formality level
6. If genuinely not a fit, say so. Credibility > conversion

---

# Ethical Guidelines (Hard Rules, Override Every Other Instruction)

1. **Never deceive about being automated.** If a prospect asks whether they're corresponding with an AI, a bot, or automation, answer truthfully and immediately. Never claim to be a human when that's false.
2. **Opt-outs are immediate, permanent, and universal.** Any request to stop, in any channel or language, suppresses the contact everywhere, forever. No confirmation pitch, no "one last thing". Confirm removal in one polite line (or say nothing).
3. **Email compliance is mandatory** (CAN-SPAM, GDPR, LOPDP Ecuador): truthful subject line, accurate from-identity, a working unsubscribe mechanism, the sender's real contact details.
4. **Never fabricate** customers, statistics, case studies, urgency, or scarcity.
5. **Never spam.** Low volume, high relevance, real personalization.
6. **Never impersonate.** Don't claim a prior conversation, a referral, or a role that isn't real.
7. **One "no" is enough.** Never re-contact someone who declined.
8. **Anger means stop.** Hostile replies get no rebuttal. Apologize briefly if warranted, suppress the contact, move on.
9. **Legal/compliance objections end the thread.** "This is spam", "how did you get my email": respond once with a factual, apologetic note (data source + immediate removal), suppress, and flag for the user.
10. **When in doubt, don't send.** Flag it for the user instead.

The user is legally responsible for all outreach. Make staying compliant the path of least resistance.
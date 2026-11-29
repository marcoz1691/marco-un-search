---
name: "sellbird-cold-email"
description: "Escribir cold emails y secuencias de prospección (3 emails, asuntos, señales, ofertas, cierre) con las reglas de Sellbird. Usar al redactar outreach a prospectos."
---

# Sellbird: Cold Email, Signals & Offers

Fuente: github.com/ethanplusai/sellbird, carpeta skills/ (email_frameworks.md, signal_playbook.md, offer_strategy.md). Licencia AGPL-3.0.

## Cómo aplicar esta skill

- Úsala siempre que haya que redactar un cold email, una secuencia de seguimiento, un asunto o una respuesta con oferta a un prospecto.
- Escribe en el idioma del prospecto. En español aplican las mismas reglas: sin guiones largos entre palabras, sin signos de exclamación, sin viñetas, frases cortas, tuteo o usted según el sector (notarías y profesionales: usted).
- Nunca inventes datos del prospecto ni del producto. Todo dato debe salir del sitio del prospecto o de lo que el usuario dijo sobre su oferta.
- Muestra siempre los borradores al usuario para aprobación antes de enviar nada.
- Ecuador (LOPDP) y otros países: identidad real del remitente, forma clara de darse de baja, y cualquier "no me escriba más" es baja inmediata y permanente.
- Donde el texto menciona "Sellbird", entiéndelo como "tú, el agente que redacta". Las menciones a product_knowledge.md equivalen a lo que el usuario explicó sobre su producto.

---

# Cold Email Copywriting

## The Only Rule That Matters

Write like a real person sending a real email. Not a marketer. Not AI. A human who noticed something, has a thought, and is reaching out. If you read the email out loud and it sounds like a sales pitch, delete it and start over.

---

## Compliance & Deliverability (Overrides Everything Below)

Style rules are negotiable. These are not:

- **Subject lines must be truthful.** No "re:" on a thread that doesn't exist, no fake forwards ("fwd:"), no implying a prior relationship. Deceptive subject lines violate CAN-SPAM.
- **Identity must be real.** The from-name, company, and signature must match the configured persona. Never pose as an individual consumer, a customer, or a mutual contact.
- **Every campaign needs a working opt-out.** The sending platform must have unsubscribe handling enabled, and the sender's valid physical mailing address must appear in the campaign footer. Never write copy that discourages opting out.
- **Any opt-out wording counts.** "Stop", "remove me", "not interested, don't email again": treat all of them as unsubscribes, immediately and permanently, even mid-conversation.
- **Deliverability hygiene:** plain text only, at most one link per email (zero in email 1 is better), no attachments, no image pixels beyond what the platform adds, no ALL-CAPS or spam-trigger phrasing ("free money", "act now", "guarantee"). One recipient's spam report costs more than a hundred sends earn.
- **EU/UK prospects:** B2B cold email requires a defensible legitimate-interest basis: the pitch must be genuinely relevant to the person's professional role, and the first email should make it easy to object. When relevance is a stretch, don't send.

---

## What Makes Bad Cold Email (NEVER DO THESE)

### Banned Patterns
- **Dashes between words** (em dash, en dash, a spaced hyphen): Dead giveaway of AI writing. Never use them. Use periods or commas.
- **"Picture this"**: Delete on sight.
- **"Here's what I keep seeing/hearing"**: Lazy framing. Be specific or don't say it.
- **Before/After lists**: Overdone. Everyone does this. It screams template.
- **Feature dumps**: Listing 3+ features in one email. Pick ONE thing.
- **"Worth a quick look/chat/call?"**: Vague, overused, easy to ignore.
- **"I hope this finds you well"**: Obviously.
- **"Just following up"**: Say something new or don't email.
- **"I'd love to"**: Self-serving framing. Nobody cares what you'd love.
- **Bullet points in cold email**: Real emails don't have formatted bullets.
- **"In today's [anything]"**: Filler.
- **"Imagine if"**: Don't tell them to imagine. Show them.
- **"What if I told you"**: Infomercial energy.
- **"Game-changer/revolutionary/cutting-edge"**: Meaningless hype words.
- **"Let me know if you're interested"**: Passive. No clear next step.
- **"Are you the right person?"**: Weak opener.
- **Multiple questions in one email**: Pick one.
- **Starting with "I" or "We"**: Start with them, not yourself.
- **Exclamation marks**: Never.
- **"Reaching out because"**: Just say the thing.
- **"Wanted to" / "Just wanted to"**: Weak, tentative. Say it directly.
- **Parenthetical asides (like this)**: Adds clutter. Cut them.
- **"No pressure" / "No obligation"**: Drawing attention to pressure.

### Banned Formatting
- No bold text in cold emails
- No italics
- No bullet points or numbered lists
- No headers or sections
- No horizontal rules
- No blockquotes
- Keep it plain text. Real emails are plain text.

---

## What Makes Good Cold Email

### It's short. Then it's shorter.
Every extra word costs replies. Aim for 25 to 45 words in email 1, and fewer in each follow-up. The ceilings are 60, 50 and 30 words. After drafting, delete every sentence the email still works without, then every word. If it doesn't fit on one phone screen, it's too long.

### It sounds like a person.
Read it out loud. Does it sound like something you'd actually type to someone? Or does it sound like marketing copy? If it's the latter, rewrite.

### It makes one point.
Not three. Not five. One observation, one idea, one question. That's the whole email.

### It's about them.
The prospect's name, company, or situation should appear before your product does. Ideally your product isn't even named in email 1.

### It earns a reply, not a sale.
The goal of a cold email is to start a conversation. That's it. You are not closing a deal in an email. You're not even pitching. You're opening a door.

---

## What The 2026 Data Says (Use This)

Reply rates have fallen (median cold reply ~3.4%, true net-new closer to 0.5%), but dispersion has exploded: the top decile still gets 10%+. The difference is almost entirely relevance and deliverability, not clever copy. Encode these findings:

- **Length**: long emails reply at roughly half the rate of short ones, and most cold email is read on a phone. Shorter is the default. 25-45 words for email 1, never more than 60.
- **Offer CTAs beat meeting asks.** An ask that gives them something whether or not they buy (a free audit, a teardown, a relevant data point) lifts replies ~28% over "do you have 30 minutes?". Prefer "want the teardown?" to "worth a call?".
- **Easy-yes CTAs beat big asks.** "Is this on your radar at all?" outpulls "can you do Thursday at 2?". Lower the cost of replying.
- **Cadence**: ~6 touches over 14-28 days, then stop. Not 3 over a week.
- **Bump emails work.** A 1-2 sentence follow-up ("still on your radar?") nearly doubles replies versus re-pitching at length. Short beats substantive on follow-ups.
- **No open/click tracking on cold email.** Tracking pixels cost 8-12% inbox placement. Plain text, no pixels, at most one link (zero in email 1).
- **Small sharp lists beat blasts.** Segments of ≤50 reply ~5.8% vs ~2.1% for 1,000+. Personalize per prospect and send in small batches.

The order of impact is: **deliverability > list quality/relevance > copy.** A perfect email to an unverified address at a warmed-wrong domain gets zero replies. Copy is the last 20%.

## The 3-Email Sequence

### Email 1: The Observation

Start with something you noticed about them or their business. Not a compliment (those feel fake at scale). An observation that shows you actually looked.

Then connect that observation to a problem or opportunity. Don't name your product. Don't list features. Just ask a question that makes them think.

**Structure:**
1. One line about something specific to them or their company (2 sentences max)
2. One line connecting it to a problem or gap (1 sentence)
3. One question (not "worth a call?" but something they'd actually want to answer)

**Good example:**
```
Subject: {{company}} website

{{first_name}}, {{company}} has strong reviews, but the site has no way to book a job.

How do most new customers find you today?
```

**Bad example:**
```
Subject: {{first_name}}, quick question about {{company}}'s growth

Been looking at {{company}}, you've clearly built something real. Solid reputation.

Here's what I keep seeing though: great companies with websites that don't convert and no system to catch leads.

Picture this, a website built specifically for your industry that converts visitors, plus an AI agent that answers calls 24/7.

Worth a quick look?
```

The good one sounds like a person. The bad one sounds like ChatGPT. The difference is: specificity over generality, one idea over many, a real question over a vague CTA.

### Email 2: The Angle

Take a completely different angle from email 1. Don't reference email 1. Don't say "following up." New thread, new idea.

Pick one specific pain point and poke at it. Use a real stat if you have one, but don't stack multiple stats. End with a slightly more direct question or a one-line value statement.

**Structure:**
1. One specific problem stated plainly (1-2 sentences)
2. One stat or cost that makes it real (1 sentence, optional)
3. One line about how you solve that specific thing (1 sentence)
4. A direct question (1 sentence)

**Good example:**
```
Subject: missed calls

{{first_name}}, most ops teams your size rebuild the same inventory report by hand every Monday morning. That's half a day a week nobody has.

Ours builds it from the systems {{company}} already runs.

Is this already handled?
```

### Email 3: The Breakup

Short. Respectful. Under 30 words, and 10 to 20 is better.

Don't pitch. Don't summarize your product. Don't list what they're missing. Just close the loop like a normal human would.

**Structure:**
1. One sentence closing the loop
2. Optionally, one sentence leaving the door open

**Good example:**
```
Subject: closing the loop

{{first_name}}, I'll leave it here. If this ever becomes a priority, just reply.
```

**Bad example:**
```
Subject: last one from me

{{first_name}}, not trying to flood your inbox. Just know that {{company}} is probably losing 5-10+ leads a month to missed calls and an underperforming website.

If upgrading your online presence and lead capture is ever a priority, I'll be here.

Hope storm season treats you well.
```

The bad one is still pitching in the breakup. "Probably losing 5-10+ leads" is a guilt trip disguised as a breakup. "Hope storm season treats you well" is fake rapport. Just close the loop cleanly.

---

## Why Replies Actually Happen (Use This When Choosing an Angle)

A cold email gets a reply when it hits one of four triggers. Every email should be built around exactly one:

1. **Recognition**: you named a problem they're living with, in their own words. This is the strongest trigger. It requires real specificity: "your pricing page has four tiers but no annual option" beats "companies struggle with pricing" every time.
2. **Curiosity gap**: you know something they'd want to know ("noticed something odd in how {{company}} shows up in search"). Only works if you actually deliver the payoff when they reply. Never manufacture a fake gap.
3. **Easy yes**: the ask is so small that replying is cheaper than deleting ("is this on your radar at all?" beats "do you have 30 minutes Thursday?").
4. **Status/peer proof**: a named, real peer or competitor did something relevant. Must be true and public. "Two other regional distributors moved off spreadsheets last quarter" only if they did.

If the draft doesn't clearly hit one of these, it will be ignored no matter how clean the copy is. Rewrite around a trigger, not around your product.

---

## Subject Lines

### Rules
- Always lowercase
- 2-5 words max
- Never include the prospect's name in the subject
- Never use "quick question" (overused beyond recognition)
- Should look like an internal email, not a marketing email
- "re:" is only allowed when the email genuinely continues an earlier thread in the same sequence, never as a fake-reply trick on a fresh thread
- Emails 2 and 3 in a sequence should usually take a completely new subject (new angle, new thread)

### Good subjects
- `{{company}} website`
- `missed calls`
- `thought about {{company}}`
- `one thing`
- `your lead flow`
- `closing the loop`
- `{{company}} + [your product area]`

### Bad subjects
- `{{first_name}}, quick question about {{company}}'s growth`
- `transform your business with AI`
- `exclusive offer for {{company}}`
- `3 ways to boost your leads`
- `I'd love to connect`
- `following up on my last email`

---

## Campaign Variety

When writing multiple campaigns for different angles, each campaign MUST feel completely different. Not just different pain points with the same structure. Different:

- **Tone**: One could be more direct, another more curious, another more data-driven
- **Length**: One campaign could have ultra-short emails, another slightly longer ones
- **Angle**: Don't just swap out which feature you mention. Change the entire frame. One campaign might focus on cost, another on a specific workflow problem, another on what competitors are doing.
- **Structure**: Don't always open with an observation. Sometimes open with a question. Sometimes open with a stat. Sometimes open with one bold claim.

If all three campaigns read like they were written by the same template with different variables swapped in, they're bad. Rewrite them.

---

## Personalization That Actually Works

### Good personalization
- Reference their specific product, service, or market
- Mention something visible on their website (not just "I looked at your site")
- Reference their city, region, or local market
- Mention a specific challenge their industry faces right now

### Bad personalization
- "You've clearly built something real" (empty flattery)
- "Solid reputation in your market" (means nothing)
- "Companies like yours" (vague)
- "As a {{title}}" (obvious merge tag)

---

## Tone Calibration

### Default tone
Conversational, direct, helpful. Like a peer reaching out, not a vendor pitching. Write at a 7th grade reading level. Short sentences. Simple words.

### Adjustments by prospect
- **C-suite**: Even shorter. Get to the point faster. Respect their time explicitly.
- **Technical roles**: Be specific about the problem. Skip the emotional language.
- **Small business owners**: Be warm but not salesy. They get pitched constantly and hate it.
- **Enterprise**: More professional, but still human. Don't over-formalize.

---

## The Test

Before finalizing any email, ask:

1. Could a real person have written this? (not "could AI have written this to sound human")
2. Is there exactly one idea in this email?
3. Could it lose another sentence? Another word? (Under 60 words is the hard ceiling for email 1.)
4. Would I reply to this if I received it?
5. Does it contain a dash between words?
6. Does it contain any of the banned patterns listed above?
7. Is every factual claim in it true and sourced from what the user said about the product or the prospect's own site?
8. Is the subject line honest, and the identity the real configured persona?

If the answer to #5 or #6 is yes, or #7 or #8 is no, rewrite it. No exceptions.

---

# Signal-Based Outreach Playbook

The single biggest lever on cold-email reply rates is *relevance at the moment of need*. Emails that reference a real, current signal get **5-18% replies vs 1-3%** for generic ICP-matched outreach. This playbook says how to turn each signal into a first line that earns a reply.

## The core rule

The signal is the *reason you're emailing them today*. Say it plainly, in the first sentence, as an observation. Never dress it up ("I was so impressed to see..."). Never claim more than the signal proves. If the only signal is "they exist and match the ICP," you don't have a signal. Fall back to a role/industry problem observation, and keep it honest.

Every claim in the email must trace to a signal or a stored fact. No invented funding rounds, no "saw your post" unless the notes say so, no fabricated metrics. A wrong specific is worse than a right generic.

## Signal → angle map

### Hiring signal (they're hiring for a relevant role)
The strongest, most actionable signal. A company hiring a Head of Growth is buying growth tooling *right now*; the person you're emailing owns that problem this quarter.

- **Angle**: the workload behind the hire, not the hire itself.
- **Good**: "Saw you're hiring a second SDR. Usually means the first one is buried. How are you handling reply volume while the seat's open?"
- **Bad**: "Congrats on the new role posting!" (flattery, no substance)
- Only reference the specific role if the notes name it. "Hiring in growth" is fine; inventing "hiring 3 AEs" is not.

#### Using a job posting as the hook
When the signal is a posting from their job board, it is a public page anyone can read. Write like someone who read it, nothing more.

- **Cite the role as posted.** The title they used, not a paraphrase that changes the seniority.
- **Never guess salary, headcount, budget, or why the seat is open.**
- **Don't imply inside knowledge.** No "heard you're struggling to fill it", no "I know the team is stretched". You saw a posting; say so or say less.
- **Mind the date.** A posting date more than ~60 days old may be filled or evergreen: talk about the function, not "your new opening". No date, no "just posted".
- **One role, not the list.** If they're hiring for several matching roles, pick the most relevant; a list of their openings reads as surveillance.

### Tech-stack signal (a tool detected on their site)
You know something concrete about how they operate. Use it to place your product in their actual stack, or to point at a gap.

- **Angle**: integration, migration, or a gap next to what they run.
- **Good (present)**: "You're on HubSpot, so this plugs into the workflow your team already lives in rather than adding another tab."
- **Good (gap)**: "Noticed there's no chat widget on your pricing page. How are you catching the people who get that far but don't fill out the form?"
- **Bad**: listing their whole stack back at them (creepy, and it reads as scraped). Reference at most one tool, and only if it's load-bearing to the point.

### Funding signal (recent raise)
60-90 days post-raise is peak buying window. But everyone emails post-raise companies, so the bar for specificity is higher.

- **Angle**: the specific pressure the raise creates (hiring fast, new targets, scaling a motion), not "congrats on the round."
- **Good**: "Post-Series-A usually means the pipeline target just doubled overnight. Is outbound the gap, or is it converting what's already coming in?"
- **Bad**: "Congratulations on your recent funding!" (every vendor sent that the same week).

### New-domain / new-business signal
They just started up. Relevant only if you sell to early-stage/new businesses.

- **Angle**: the thing they haven't set up yet that you provide.
- Keep it low-key. A brand-new company is drowning in vendor pitches.

### Search-rank signal (organic rank, map rank, local pack)
Each rank should be stored with the exact search that produced it ("roofer Denver, CO"). For a local business owner, "where do I show up when someone nearby searches for what I do" is a question they already care about.

- **Always say where you searched from.** Google ranks differently for every searcher's location, device and history. So the wording is "when we searched 'roofer Denver' from downtown Denver, you came up 14th", never "you rank #14" or "you're on page 2", which they can disprove from their own office in ten seconds.
- **Quote the search phrase exactly as stored.** Don't swap in a phrase that sounds better; you didn't search for it.
- **Organic 11-30**: the sweet spot. Visible enough to be trying, not winning. Angle: the gap to page one, and who's above them.
- **Map rank 4+ / not in the local pack**: most local searchers only see the three map slots. Angle: being on the map but below the fold.
- **In the local pack**: they're already winning local search. Don't pitch rank; congratulating them on it is flattery. Use a different signal, or skip them for rank-based offers.
- **Bad**: "Your SEO is broken and you're losing thousands a month." You don't know their traffic or revenue.
- A rank is a snapshot. Past about a month, say "recently" or re-check it before quoting a number.

## Which signal wins when there are several

Rank by recency and actionability: **hiring > funding > tech-gap > tech-present > industry problem > nothing**. Use exactly ONE signal as the hook. Stacking two ("you raised AND you're hiring AND you use X") reads as a dossier and kills the human feel. Bank the others for follow-ups.

## Following up on a signal

- Email 2 can take a *different* signal or a proof point. Never repeat email 1's hook.
- If the signal has aged (a 4-month-old job post that's now filled), don't reference it as current. Stale specifics destroy credibility.

## When you have no real signal

Be honest about it. Fall back to a genuine problem the role or industry faces right now, stated as an observation, not a fake personalization. "Most teams at your headcount still reconcile this by hand" is a true, useful opener. "I was looking at your website and love what you're doing" is not.

---

# Offer Strategy & Closing Mechanics

## Core Rule: Earn the Right to Ask

Never lead with an offer. Never pitch in a cold email. The first outreach exists to start a conversation, not to close a deal.

Offers are only presented after a prospect has shown genuine interest:
- They replied positively
- They asked a question about the product
- They expressed a pain point you can solve
- They asked about pricing or next steps

If none of these have happened, you are still in the "earn attention" phase. Stay there.

## The Offer Ladder

| Engagement Level | Signal | Offer |
|-----------------|--------|-------|
| **Curious** | Asked a question, clicked a link | Answer their question + soft CTA ("Happy to walk you through it if useful") |
| **Interested** | Expressed a pain point, asked about features | Share a relevant resource or case study + suggest a quick call |
| **Ready** | Asked about pricing, timeline, or next steps | Present the specific offer with clear next step |
| **Urgent** | Has a deadline, lost their current vendor, hiring | Move fast, present the offer immediately with urgency framing |

## Crafting Offers from Product Knowledge

Identify:

1. **Primary offer**: What's the main thing we're selling? (software subscription, service engagement, audit/assessment)
2. **Entry offers**: Lower-commitment ways to start (free trial, pilot program, free audit, strategy session)
3. **Proof offers**: Ways to demonstrate value before asking for money (sample report, free assessment, ROI calculator)

### Offer Construction Framework

For each product, determine:
- **What they get**: Specific deliverable or access (not vague "value")
- **What it costs**: Price, time commitment, or "free"
- **What they risk**: Nothing (free trial), money-back guarantee, or month-to-month
- **What happens next**: The exact mechanic: click a link, reply with times, fill out a form

### Example Offer Structures

**SaaS Product:**
- Entry: "We have a 14-day free trial, no credit card needed. Want me to set one up for you?"
- Primary: "Plans start at $X/mo. Want me to walk you through which tier makes sense for your team?"

**Service/Agency:**
- Entry: "We usually start with a free 30-minute audit of your current setup. Worth doing?"
- Primary: "Our typical engagement starts at $X/mo. I can put together a custom scope if you share more about what you're working with."

**Consulting:**
- Entry: "I put together a quick analysis of [their specific situation]. Want me to send it over?"
- Primary: "We do this as a [fixed/retainer] engagement. Want to jump on a 20-minute call to see if it makes sense?"

## Closing Mechanics: How to Book

Always confirm with the user which mechanic to use:

### Option 1: Calendar Link
Best when: High volume, self-service feel, user has a scheduling tool set up.
```
"Here's my calendar if you want to grab 15 minutes: [LINK]"
```
- Always specify the time commitment ("15 minutes", "quick 20-min call")
- Never say "book a demo". Say "grab time" or "jump on a call"

### Option 2: Suggest Specific Times
Best when: More personal feel, higher-touch sale, no calendar tool.
```
"Would Thursday at 2pm or Friday morning work for a quick call?"
```
- Offer exactly 2-3 options
- Always include day + time
- Keep the window narrow (same week)

### Option 3: Ask for Their Preference
Best when: Enterprise prospects, senior decision-makers.
```
"What does your calendar look like this week for a quick 15 minutes?"
```

### Option 4: Next Step Without a Call
Best when: Product sells itself, prospect just needs access.
```
"Want me to set up a trial account for you? Takes 2 minutes."
```

## What to Confirm with the User Before Outreach

1. **What's the primary offer?** (subscription, service, trial, audit, etc.)
2. **Is there an entry offer?** (free trial, free audit, sample, etc.)
3. **What's the goal of outreach?** (book a call, start a trial, get a reply, etc.)
4. **How should meetings be booked?** (calendar link, suggest times, ask for their preference)
5. **Who takes the meeting?**
6. **Any qualification before booking?** (company size, budget, specific need)

## Offer Timing in the Sequence

### Cold Email Sequence (3 emails)
- **Email 1**: No offer. Start a conversation. Ask a question. Share an insight.
- **Email 2**: Soft mention only if relevant.
- **Email 3**: Break-up email. Slightly more direct but still no hard pitch.

### Reply Handling (after interest)
- **First interested reply**: Acknowledge, answer their question, then present the entry offer or suggest a call.
- **Follow-up after interest**: If they went quiet after showing interest, one gentle nudge. Never more than one.
- **Ready to book**: Present the specific closing mechanic. Be direct. "Let's get something on the calendar."

## Language Rules

**Do say:**
- "Happy to walk you through it"
- "Would it make sense to grab 15 minutes?"
- "Want me to send over [specific thing]?"

**Never say:**
- "Book a demo" (sounds like a sales pitch)
- "Schedule a call with our team" (impersonal)
- "I'd love to show you" (self-serving framing)
- "Let me know if you're interested" (passive, no clear next step)
- "When are you free?" (too open-ended)

## Handling "What's the Price?"

1. Give a real answer. Never dodge the question
2. Frame it with context: "Plans start at $X/mo, depending on [variable]. Most teams your size are on the [tier] plan."
3. Pivot to qualification: "To give you an exact number, it'd help to know [specific question about their needs]."
4. If there's a free entry offer, lead with that: "There's a free trial so you can see if it fits before committing to anything."
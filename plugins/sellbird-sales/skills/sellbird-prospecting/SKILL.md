---
name: "sellbird-prospecting"
description: "Encontrar y calificar prospectos B2B sin bases de datos pagadas: Google dorking, sitios web, patrones de email, BANT/ICP, multi-contacto y LinkedIn. Usar al armar listas de leads."
---

# Sellbird: Prospecting, Qualification & Account Navigation

Fuente: github.com/ethanplusai/sellbird, carpeta skills/ (prospecting_tactics.md, lead_qualification.md, account_navigation.md, linkedin_outreach.md). Licencia AGPL-3.0.

## Cómo aplicar esta skill

- Úsala al construir listas de prospectos, investigar empresas, encontrar al decisor o puntuar leads.
- Nunca inventes datos de contacto. Lo que no se pueda verificar queda en blanco, con la fuente (URL) de cada dato.
- Antes de prospectar a escala, entrega una muestra de 5 a 10 empresas para que el usuario la apruebe.
- Para LATAM/Ecuador sirven las mismas tácticas; agrega fuentes locales cuando apliquen (Google Maps, directorios gremiales, páginas oficiales del sector, Superintendencia de Compañías).
- Automatizar LinkedIn viola sus términos; adviértelo al usuario y prefiere acciones manuales.

---

# DIY Prospecting Tactics

Playbook for finding leads without expensive tools like Apollo, ZoomInfo, or Clearbit.

## Strategy 1: Google Dorking

### Find LinkedIn Profiles
```
site:linkedin.com/in "VP Marketing" "SaaS" "San Francisco"
site:linkedin.com/in "Head of Growth" "marketing agency"
site:linkedin.com/in "{{title}}" "{{industry}}" "{{location}}"
```

### Find Company Team Pages
```
site:{{domain}} "team" OR "about" OR "leadership"
"{{company name}}" "team" "{{title}}"
```

### Find Companies in an Industry
```
"{{industry}}" "Series A" OR "Series B" site:crunchbase.com
"{{industry}}" company "{{location}}" "employees" site:linkedin.com/company
```

### Find Email Patterns
```
"@{{domain}}" email
site:{{domain}} "contact" OR "email" OR "@"
"{{first_name}} {{last_name}}" "{{company}}" email
```

## Strategy 2: LinkedIn Search

### People Search Operators
- **Title**: Search "VP Marketing" to find exact title matches
- **Company**: Filter by current company
- **Location**: Filter by geographic region
- **Industry**: Filter by LinkedIn industry categories
- **Connections**: 2nd-degree connections have higher accept rates

### Sales Navigator (if available)
- Boolean search: "VP Marketing" AND "SaaS" NOT "consultant"
- Saved searches with alerts for new matches
- Lead lists for organized outreach

### Without Sales Navigator
- Use LinkedIn's basic search with keyword combinations
- Browse "People Also Viewed" on relevant profiles
- Check company pages → "People" tab for employees
- Search within relevant LinkedIn Groups

## Strategy 3: Company Website Scraping

### Team/About Pages
Most companies list leadership on /team, /about, /about-us, /our-team, /people, /leadership pages.

**Extract:**
- Name + title from team cards
- Sometimes email or LinkedIn links directly listed
- Company size indicator from number of team members

### Job Postings
- Companies hiring for roles your product supports = high-intent prospects
- Check /careers, /jobs pages
- Also check job boards: Indeed, LinkedIn Jobs, Wellfound (for startups)

### Tech Stack Discovery
- **BuiltWith/Wappalyzer**: Identify their current tools
- Useful for: "I see you're using {{competitor}}, here's how we compare"

## Strategy 4: Email Pattern Discovery

### Common Email Formats (in order of prevalence)
1. `first.last@domain.com` (most common)
2. `first@domain.com`
3. `firstlast@domain.com`
4. `flast@domain.com` (first initial + last name)
5. `firstl@domain.com`
6. `f.last@domain.com`
7. `last.first@domain.com`
8. `first_last@domain.com`
9. `first-last@domain.com`

### Verification Methods (Free)
1. **MX Record Check**: Verify the domain accepts email (dns lookup)
2. **SMTP RCPT TO**: Ask the mail server if the address exists
3. **Hunter.io Free Tier**: 25 searches/mo + 50 verifications/mo
4. **Email format from known addresses**: If you know one person's email at a company, the pattern applies to everyone

### Catch-All Domains
Some domains accept all addresses (catch-all). SMTP verification won't work for these. Rely on pattern + domain verification instead.

## Strategy 5: Trigger Events

High-value timing signals that indicate a prospect might be ready to buy:

1. **New hire in relevant role**: they're building the function you support
2. **Recent funding**: they have budget to spend
3. **New product launch**: they need marketing/growth support
4. **Job posting for your product's domain**: they're investing in the area
5. **Competitor using your product**: social proof angle
6. **Company expansion**: growing teams need new tools
7. **Leadership change**: new leaders bring new tools
8. **Tech stack change**: they're evaluating alternatives

### Where to find trigger events (free)
- Google News alerts for target companies
- LinkedIn: follow target companies for updates
- Crunchbase (free tier): funding announcements
- Company blogs and press release pages
- Job boards: new postings in relevant departments

## Strategy 6: Referral Mining

When a prospect says "I'm not the right person":
1. Ask who IS the right person (name + title)
2. Ask if they'd be open to making an intro
3. If no intro, use their name as social proof only if they agreed: "{{name}} on your team suggested I reach out..."

When a deal closes:
1. Ask for referrals to similar companies
2. Ask if they know peers in other companies with similar challenges
3. LinkedIn: check their connections for ICP matches

## Daily Prospecting Quotas

- **Research**: 20-30 companies per day
- **New prospects identified**: 10-15 per day
- **Emails verified**: 10-15 per day
- **Total prospects added to DB**: 10-15 per day
- **Quality check**: Score every prospect before adding to outreach

---

# Lead Qualification

Hybrid approach: BANT for initial screening, enhanced with ICP scoring for prioritization.

## BANT Framework (Initial Qualification)

### Budget
- Can they afford the solution?
- Signals: company size, funding stage, job postings for related roles
- Green flags: recently funded, hiring in your product's domain
- Red flags: very small team with no budget indicators

### Authority
- Is this person a decision-maker or influencer?
- Decision-maker titles: VP, Director, Head of, C-suite, Founder
- Influencer titles: Manager, Lead, Senior. Can champion internally
- If not the authority: ask for the right person (don't waste sequences)

### Need
- Do they have the problem you solve?
- Signals: tech stack, industry challenges, LinkedIn posts about pain points
- Validate by: checking their current tools, recent job posts, company stage

### Timeline
- Are they likely to buy soon?
- Signals: active evaluation (G2/Capterra reviews), recent vendor changes
- "Not now" is okay. Schedule a future touchpoint

## ICP Scoring System

Score every prospect 1-10 before outreach:

| Criteria | Points | Details |
|----------|--------|---------|
| **Title match** | 0-3 | Exact ICP title = 3, adjacent = 2, related = 1 |
| **Company fit** | 0-3 | Right industry + size = 3, one match = 2, tangential = 1 |
| **Engagement signals** | 0-2 | Active on LinkedIn = 1, posts about relevant topics = 2 |
| **Reachability** | 0-2 | Verified email = 2, LinkedIn only = 1, no contact = 0 |

### Priority Tiers
- **Score 8-10**: High priority. Personalized outreach immediately
- **Score 5-7**: Medium priority. Include in batch campaigns
- **Score 3-4**: Low priority. Only if pipeline needs volume
- **Score 1-2**: Skip. Not worth the outreach

## MEDDIC (For Complex Deals)

- **Metrics**: What quantifiable outcomes does the buyer care about?
- **Economic Buyer**: Who controls the budget?
- **Decision Criteria**: What factors will they use to decide?
- **Decision Process**: What steps do they go through to buy?
- **Identify Pain**: What's the core problem driving urgency?
- **Champion**: Is there an internal advocate for your solution?

## Disqualification Signals

Do NOT pursue prospects who:
- Have fewer employees than the minimum ICP threshold
- Are in a completely unrelated industry
- Have no discoverable contact information
- Already use a deeply entrenched competitor (unless switching signals exist)
- Explicitly opted out of communications

## Enrichment Priorities

When qualifying, gather in this order:
1. Company domain + size (free: LinkedIn, website)
2. Decision-maker name + title (free: LinkedIn search)
3. Email address (free: pattern guessing + SMTP verification)
4. Recent company news (free: Google search)
5. Tech stack (free: BuiltWith, Wappalyzer)
6. Personalization angles (free: LinkedIn posts, company blog)

---

# Account Navigation: Working Multiple Contacts at One Company

## Companies vs Contacts

A company is an account. A contact is a person at that company. One company can have many contacts. Always create the company profile first, then attach contacts to it.

## Company Profiles

Every company researched must have:
- **Name**: The actual company name
- **Domain**: Their website domain
- **Website**: Full URL
- **Description**: What the company does (1-2 sentences)
- **Industry**: Primary industry
- **Company size**: Employee range
- **Location**: HQ city/region
- **Source**: How it was found (google, linkedin, website scrape)
- **Source URL**: The exact URL where the info was found

Pull this from the company's website, LinkedIn company page, or Google results. Do not guess. If you can't verify a field, leave it blank.

## Contact Profiles

Every contact must have at minimum:
- **First name**: Required. Must be real, verified.
- **Last name**: Required. Must be real, verified.
- **Title**: Required. Must be their actual current title.
- **Company**: Linked to the company profile.

Optional fields (only fill if verifiable):
- **Email**: Only include if verified via MX/SMTP check or found on the company website. Mark email_verified = true only if confirmed.
- **Phone**: Only include if listed publicly. Do NOT guess phone numbers.
- **LinkedIn URL**: Include if found.
- **Seniority**: c_suite, vp, director, manager, individual. Infer from title.
- **Department**: Sales, marketing, engineering, operations, etc. Infer from title.

### Data Quality Rules
1. Never fabricate contact information. If you can't verify it, don't include it.
2. Email patterns (first.last@domain.com) are only valid after SMTP verification.
3. A contact without a verified email can still be valuable for LinkedIn outreach.
4. Always record where you found each piece of information (source + source_url).

## Who to Contact at a Company

### The Entry Point Matrix

| Deal Type | First Contact | Second Contact | Avoid First |
|-----------|--------------|----------------|-------------|
| **Small purchase** (<$500/mo) | End user / manager | Their boss | C-suite (too senior) |
| **Mid-market** ($500-5k/mo) | Director / VP | Manager who'd use it | Individual contributors |
| **Enterprise** ($5k+/mo) | VP / C-suite | Champion (manager who'll advocate) | Junior staff |

(En pymes y negocios locales, el dueño suele ser el primer contacto.)

### Multi-Threading: Working Multiple Contacts

1. **Start with one.** Never email multiple people at the same company simultaneously. It looks spammy and they'll compare notes.
2. **Start at the right level.** Pick the person most likely to feel the pain your product solves, have authority to evaluate solutions, and actually read and respond to email.
3. **Move up or down based on response:**
   - No response from manager? Try the VP.
   - VP says "talk to my team"? Email the manager and reference the VP.
   - Manager is interested? Ask if they'd like to loop in their boss.
4. **Wait between contacts.** If you email Person A, wait at least 5 business days before emailing Person B at the same company. Treat the company as one account.
5. **Share context across contacts.** If Person A replied, use that when writing to Person B. "Your colleague Sarah mentioned she's evaluating options" is powerful (only if true).

### Seniority Detection

- **C-Suite**: CEO, CTO, CFO, CMO, COO, CRO, "Chief __"
- **VP**: VP, Vice President, SVP, EVP, "Head of __"
- **Director**: Director, Senior Director, "Director of __"
- **Manager**: Manager, Senior Manager, Team Lead
- **Individual**: Analyst, Specialist, Coordinator, Associate, Engineer

### When to Stop

Stop contacting a company if:
- 3 different contacts have been emailed with no response
- Any contact explicitly says "not interested" or "stop emailing"
- The company doesn't match ICP after further research

## Sample Verification

Before adding prospects to the live pipeline, create a sample batch of 5-10 company + contact profiles and present them to the user for review. This ensures the ICP targeting is correct, the contact titles match what the user wants, the data quality meets expectations, and the research sources are legitimate.

### Sample Flow
1. Research 5-10 companies and their contacts
2. Present them as a sample: "Here are 8 companies I found. Each has 1-2 contacts. Are these the right kind of targets?"
3. User reviews and gives feedback ("too small", "wrong industry", "perfect", "we already work with them")
4. Adjust targeting based on feedback
5. After approval, proceed with full prospecting

---

# LinkedIn Outreach

## Read First: Risk & Ethics

- **Automating LinkedIn violates LinkedIn's Terms of Service.** The account can be restricted or banned. Stay far under the rate limits in this file. They are ceilings, not targets.
- **Never use a fake profile or fake identity.** Act only as the user on their real account.
- **If someone asks whether messages are automated, answer truthfully.** Immediately.
- **A "not interested" or ignored message thread is final.** No repeated connection requests, no pestering across email after a LinkedIn decline. The opt-out follows the person, not the channel.
- **Never scrape or store data from private profiles** beyond what's needed to qualify and personalize (name, title, company, public posts).

## Connection Request Strategy

### To Note or Not to Note
- **No note**: 34.3% acceptance rate (slightly higher than with notes)
- **Personalized note**: 32.3% acceptance rate (but allows pre-framing)
- **Rule**: Use notes only when you have something genuinely relevant to say. A generic note hurts more than no note at all.

### Good Connection Notes (under 300 chars)
```
"Hi {{first_name}}, saw your post about {{topic}}. Thought-provoking stuff. Would love to connect."

"Hi {{first_name}}, we're both in the {{industry}} space. Always good to connect with fellow {{title}}s."

"{{first_name}}, {{mutual_connection}} mentioned you're doing great work at {{company}}. Would love to connect."
```

### Bad Connection Notes (never do these)
- "I'd love to tell you about our product..." (sales pitch on connect)
- "We help companies like yours..." (too salesy)
- Generic "Let's connect!" with no context

## Messaging Sequence (Post-Connection)

### Day 0: Connection Accepted
- Do NOT pitch immediately
- Optional: Like or comment on their recent post (build familiarity)

### Day 1-2: First Message
- Thank them for connecting
- Ask a genuine question or share a relevant insight
- NO pitch, NO links, NO asks

### Day 4-5: Second Message (if they replied)
- Continue the conversation naturally
- Introduce your product ONLY if there's a natural opening
- Frame as "we do something similar" not "buy our thing"

### Day 4-5: Second Message (if NO reply)
- One gentle follow-up only
- Add value (share an article, insight, or observation)

### After 2 Messages with No Reply
- Stop. Do not send more LinkedIn messages.
- Move them to email outreach if you have their address.

## Profile Engagement Strategy (Warm-Up)

1. **Week 1**: View their profile
2. **Week 1-2**: Like 2-3 of their posts
3. **Week 2**: Leave a thoughtful comment on a post
4. **Week 2-3**: Send connection request (they now recognize your name)

This sequence increases acceptance rates by up to 25%.

## Content for Engagement

When commenting on prospects' posts:
- Add substance, not just "Great post!"
- Share a relevant experience or data point
- Ask a follow-up question
- Keep it under 3 sentences

## Rate Limits & Safety

- **Connection requests**: Max 20/day, spread throughout the day
- **Messages**: Max 10/day to new connections
- **Profile views**: Max 50/day
- **Weekly limits**: Max 100 connection requests/week
- Don't operate during obviously off-hours for your timezone

## LinkedIn-Specific Personalization Sources

1. Recent posts or articles they've shared
2. Job changes (new role = high receptivity window)
3. Company milestones (funding, product launches, hiring)
4. Mutual connections
5. Shared groups or interests
6. Their "About" section
7. Featured content on their profile
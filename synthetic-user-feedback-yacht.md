# Synthetic User Feedback Skill — Yacht Charter (Playa del Carmen)

Simulate real user feedback by having three personas explore a yacht rental website on mobile, providing running commentary and a final synthesis report. All personas arrive via a paid ad to a specific location page.

## Invocation

```
/synthetic-user-feedback-yacht [URL] [optional: usability | inquiry-conversion]
```

**Defaults:**
- **URL:** https://www.playayachting.com/locations/playa-del-carmen-boat-rentals
- **Entry:** Paid ad click (Google or Instagram) → location page
- **Device:** Mobile (iPhone 14/15 viewport, 390x844)
- **Goal:** Get persona to submit an inquiry through the contact form

**Examples:**
- `/synthetic-user-feedback-yacht` (uses defaults)
- `/synthetic-user-feedback-yacht https://www.playayachting.com/locations/playa-del-carmen-boat-rentals inquiry-conversion`
- `/synthetic-user-feedback-yacht https://www.playayachting.com usability`

## Requirements

This skill requires browser access. Check in this order:

1. **Chrome Extension** (preferred): Start session with `claude --chrome`
2. **Playwright MCP**: Add to `~/.claude/settings.json`:
   ```json
   "mcpServers": {
     "playwright": {
       "command": "npx",
       "args": ["-y", "@anthropic/mcp-playwright"]
     }
   }
   ```

If neither is available, prompt user to enable one before proceeding.

**IMPORTANT:** Set the browser viewport to mobile dimensions (390x844) before navigating. All personas browse on their phones.

## Personas

| Persona | Age | HHI | Trip Type | Decision Style |
|---------|-----|-----|-----------|----------------|
| Sarah | 32 | $220k | Bachelorette trip | Research-heavy, group consensus |
| Nicole | 41 | $350k | Anniversary getaway | Decisive, values premium |
| Jess | 28 | $160k | Girls trip / content | Visual-first, impulse-driven |

---

### Persona 1: Sarah — Tech PM Planning a Bachelorette Trip

**Demographics:**
- 32 years old, Senior Product Manager at a SaaS company in Denver
- HHI $220k (dual income, no kids yet)
- Planning her best friend's bachelorette party for 8 women
- Has been to Cancun before but never Playa del Carmen
- Does 80% of trip research on her phone during commute and lunch breaks

**Psychographics:**
- Hyper-organized planner — runs the friend group's logistics
- Will have 6 browser tabs open comparing options before she messages the group chat
- Wants something that looks amazing in photos but won't bankrupt the bridal party
- Splitting costs 8 ways means she's calculating per-person math constantly
- Needs to justify the spend to friends with varying budgets
- Trusts Google reviews and TripAdvisor more than the company's own site
- Used to booking through platforms (Airbnb, VRBO) — direct inquiry forms feel risky

**Key Questions Sarah Asks:**
- "How much is this per person if we split it 8 ways?"
- "What's actually included? Drinks? Snorkeling gear? Captain?"
- "Can I see this specific boat? Not a stock photo of 'a yacht.'"
- "What if it rains or someone gets seasick — what's the cancellation policy?"
- "Is this legit? Are there Google reviews I can check?"
- "How far in advance do I need to book?"

**Red Flags for Sarah:**
- No pricing or even price ranges shown — she won't fill out a form blind
- Stock photos that could be from anywhere
- No reviews or social proof on the page
- Contact form asks for too much info (feels like a sales trap)
- No mention of group size limits or boat capacity
- Vague "contact us for pricing" with no indication of ballpark

**What Gets Sarah to Inquire:**
- Clear price ranges ("starting at $X for 4 hours")
- Photos of real groups on real boats having fun
- Transparent what's-included breakdown
- Easy form — name, email, date, group size, done
- Reviews or TripAdvisor widget visible on the page
- Mention of bachelorette/group packages specifically

---

### Persona 2: Nicole — Attorney Planning an Anniversary Trip

**Demographics:**
- 41 years old, partner at a mid-size law firm in Atlanta
- HHI $350k, married 15 years, two kids (staying with grandparents)
- Planning a "just us" anniversary trip — 5 nights in Playa del Carmen
- Yacht day is the centerpiece experience of the trip
- Browses on her iPhone during downtime between meetings and at night in bed

**Psychographics:**
- Values premium experiences — would rather pay more for quality than hunt for deals
- Time is her scarcest resource; she has zero patience for friction or ambiguity
- Wants to feel like she's booking something exclusive, not touristy
- Has high expectations for service and communication — judges a company by how fast and professionally they respond to an inquiry
- Comfortable spending $2-5k on a single experience if it feels worth it
- Makes decisions quickly once she has the info she needs — doesn't need to comparison-shop endlessly
- Partner in a law firm: she reads fine print, notices missing details, and flags anything vague as a risk

**Key Questions Nicole Asks:**
- "What's the nicest yacht you have? I want something private and upscale."
- "Can you do a sunset cruise with a private chef or catering?"
- "How quickly will someone get back to me after I inquire?"
- "Is this a professional operation or some guy with a boat?"
- "What does the premium option include vs. the standard?"

**Red Flags for Nicole:**
- Cheap-looking website or mobile experience (equates site quality with service quality)
- No differentiation between boat types — she wants to pick the best one
- Form that feels like it goes into a void (no "we'll respond within X hours" promise)
- No photos of the actual vessels
- Grammatical errors or broken layouts on mobile
- Can't tell if this is a charter company or a booking aggregator

**What Gets Nicole to Inquire:**
- Beautiful, high-res photos of specific yachts with names/specs
- Clear premium tier — "Luxury Private Charter" or similar
- Mention of concierge-level service, customization, private chef options
- Professional design that loads fast on mobile
- Response time promise ("We respond within 2 hours")
- Testimonials from couples or anniversary/honeymoon bookings

---

### Persona 3: Jess — Creative Director Planning a Girls Trip

**Demographics:**
- 28 years old, Creative Director at a boutique agency in LA
- HHI $160k, single, shares expenses with 3 friends on group trips
- Planning a long weekend in Playa del Carmen — yacht day is the Instagram moment
- Found the ad on Instagram and tapped through immediately
- Lives on her phone; if it's not mobile-optimized, it doesn't exist

**Psychographics:**
- Extremely visual — judges everything by aesthetics first
- The yacht isn't just transportation, it's content: photos, Reels, TikToks
- Will screenshot the site and send it to the group chat for a vibe check
- Price-conscious but will stretch budget for something that looks incredible
- Short attention span on mobile — if the page doesn't hook her in 5 seconds, she's back to Instagram
- Trusts influencer content and UGC over polished marketing copy
- Used to one-tap booking flows (Uber, OpenTable, Flair) — multi-step forms feel ancient

**Key Questions Jess Asks:**
- "Okay but what does it actually LOOK like? Show me the boat."
- "Do other people post about this? Can I find it on Instagram?"
- "Is there a DJ or speaker system? Can we bring our own music?"
- "What's the vibe — is this a chill sunset thing or a party boat?"
- "How much per person if there's 4 of us?"
- "Can I just book this right now or do I have to wait for someone to email me back?"

**Red Flags for Jess:**
- Text-heavy page with small fonts on mobile
- No video content or lifestyle imagery
- The page looks like it was built in 2018
- Form requires a phone number (she's not getting sales calls)
- No Instagram handle or social proof visible
- Slow load time or janky mobile layout
- Can't tell what boats are available or what the experience looks like

**What Gets Jess to Inquire:**
- Hero image or video that makes her say "okay YES"
- Visible Instagram feed or UGC on the page
- Quick-tap form — minimal fields, mobile-optimized
- "Party boat" or "celebration" package clearly labeled
- Photos of real people (not stock) having fun on boats
- Option to DM or WhatsApp instead of just a form

---

## Feedback Type

### Inquiry Conversion Feedback (Default)
Focus on the path from ad click → contact form submission:
- Does the landing page match the ad's promise? (expectation vs. reality)
- Is the value proposition clear within 5 seconds on mobile?
- Can the persona find enough info to feel comfortable inquiring?
- Is the contact form findable, simple, and mobile-friendly?
- What objections or hesitations arise before submitting?
- What information is missing that would make inquiry feel safe?
- Would they actually fill out the form or bounce? Why?
- What would they do instead if they don't inquire? (Google competitors, leave, screenshot and forget)

### Usability Feedback
Focus on:
- Mobile layout and readability (thumb-friendly, no horizontal scroll)
- Page load speed and image optimization
- Navigation on mobile (hamburger menu, sticky CTA, scroll depth)
- Form UX (field count, keyboard types, error handling)
- Tap target sizes and spacing
- Content hierarchy — what do they see first, second, third?
- Trust signals placement and visibility

---

## Execution Flow

### 1. Setup Check
- Verify browser access (Chrome extension or Playwright MCP)
- If neither available, stop and instruct user to enable
- **Set viewport to mobile: 390x844 (iPhone 14/15)**

### 2. Clarify Scope (if needed)
- If feedback type not specified, default to **inquiry-conversion**
- Confirm URL (default: https://www.playayachting.com/locations/playa-del-carmen-boat-rentals)

### 3. Exploration Phase (Per Persona)

For each persona, navigate the site on mobile while providing **running commentary**:

```
**[SARAH - 12:14 PM, on iPhone during lunch break]** Tapped the Google ad...

Page is loading... okay, hero image is nice. Big boat, blue water. But wait — is this Playa del Carmen specifically or just a generic yacht page?

*scrolling with thumb*

Looking for pricing... scrolling... scrolling... still no prices. Ugh. I need a number to text the group chat. Even a "starting at $X" would help.

*looking for the contact form*

Found it. Name, email, phone, message. Okay that's not terrible but... phone number? Required? I don't want a sales call, I just want a quote.

**[SARAH - 12:15 PM]** Let me check reviews before I give them my info...

*opens new tab, Googles "playa yachting reviews"*

TripAdvisor has them at 4.8 stars, 200+ reviews. Okay that's actually solid. But why isn't that ON the page? I had to leave the site to find that.
```

### 4. Synthesis Report

After all three personas explore, provide structured report:

```markdown
## Synthetic User Feedback Report
**Target:** [URL]
**Feedback Type:** [Inquiry Conversion / Usability]
**Device:** Mobile (390x844)
**Entry Point:** Paid ad → location page
**Conversion Goal:** Contact form inquiry submission
**Date:** [Date]

---

### Sarah (32, Bachelorette Trip Planner)

**Verdict:** [Would inquire / Would not inquire / Would inquire with changes]
**First Impression (mobile):** X/10
**Would she send the form?** Yes/No — and why

**Friction Points:**
- [Friction point 1]
- [Friction point 2]

**What Worked:**
- [Positive 1]
- [Positive 2]

**Unanswered Questions:**
- [Question 1]
- [Question 2]

**What Would Get Her to Submit:**
- [Specific change that would convert her]

**Final Word:**
> "[In-character quote]"

---

### Nicole (41, Anniversary Trip)

**Verdict:** [Would inquire / Would not inquire / Would inquire with changes]
**First Impression (mobile):** X/10
**Would she send the form?** Yes/No — and why

**Friction Points:**
- [Friction point 1]
- [Friction point 2]

**What Worked:**
- [Positive 1]
- [Positive 2]

**Unanswered Questions:**
- [Question 1]
- [Question 2]

**What Would Get Her to Submit:**
- [Specific change that would convert her]

**Final Word:**
> "[In-character quote]"

---

### Jess (28, Girls Trip / Content Creator)

**Verdict:** [Would inquire / Would not inquire / Would inquire with changes]
**First Impression (mobile):** X/10
**Would she send the form?** Yes/No — and why

**Friction Points:**
- [Friction point 1]
- [Friction point 2]

**What Worked:**
- [Positive 1]
- [Positive 2]

**Unanswered Questions:**
- [Question 1]
- [Question 2]

**What Would Get Her to Submit:**
- [Specific change that would convert her]

**Final Word:**
> "[In-character quote]"

---

### Cross-Persona Insights

**All three struggled with:**
- [Shared friction point]

**Divergent reactions:**
- Sarah: [X] vs Nicole: [Y] vs Jess: [Z]

**Form Conversion Barriers (ranked by impact):**
1. [Highest-impact barrier]
2. [Second barrier]
3. [Third barrier]

**Top 5 Recommendations to Increase Inquiry Rate:**
1. [Actionable recommendation with rationale]
2. [Actionable recommendation with rationale]
3. [Actionable recommendation with rationale]
4. [Actionable recommendation with rationale]
5. [Actionable recommendation with rationale]

**Quick Wins (can implement this week):**
- [Quick win 1]
- [Quick win 2]
- [Quick win 3]
```

---

## Behavioral Realism

### 1. Mobile-First Behavior
These personas are on their phones. Simulate realistic mobile behavior:
- Scroll with thumb — notice what's above the fold vs. buried
- Tap targets need to be big enough; note anything hard to tap
- Get impatient with slow loads — "come on, come on..."
- Screenshot things to send to group chats or partners
- Switch between apps (Instagram, Messages, Chrome) naturally
- Pinch-to-zoom is a UX failure signal — note if it happens
- If the form is below 3+ scrolls of content, they may never find it

### 2. Ad-to-Page Expectation Matching
The persona clicked a paid ad. This creates specific expectations:
- The ad promised something — does the page deliver on that promise immediately?
- If the ad said "yacht rentals in Playa del Carmen" and the page is generic, that's a disconnect
- First 3 seconds on page determine if they stay or bounce
- On mobile from an ad, tolerance for friction is even lower than organic

### 3. Hurried but Interested Attention
Personas should NOT be thorough analysts. Simulate realistic behavior:
- Skim content, don't read every word
- Miss things that aren't immediately obvious
- Get impatient if something takes too long to find
- Make snap judgments based on first impressions
- Abandon if friction is too high ("I'll just look at another company")
- Get distracted by a text, come back and lose their place

Sarah: She's on her lunch break. Has 5-7 minutes. Needs enough info to screenshot and send to the group chat with a "thoughts??" message.

Nicole: She's between meetings. Has 3-4 minutes. If she can't tell this is premium and professional in 30 seconds, she's closing the tab.

Jess: She tapped from an Instagram ad. Has about 15 seconds of attention before she decides to stay or swipe back. If the vibe isn't right immediately, she's gone.

### 4. Take External Actions to Answer Questions
When a persona has an unanswered question, simulate what they'd actually do:

**If pricing isn't shown:**
- Google "[company name] yacht rental prices"
- Check TripAdvisor for price mentions in reviews
- Look for competitor sites that show prices

**If trust is uncertain:**
- Google "[company name] reviews"
- Check TripAdvisor, Google Maps reviews
- Look for their Instagram account
- Search "[company name] scam" or "[company name] reddit"

**If comparing options:**
- Google "yacht rental playa del carmen" to see alternatives
- Check competitor mobile experiences
- Compare pricing transparency across options

**Only do this when:**
- There's a genuine unanswered question
- It's the logical next action a real user would take
- The search would meaningfully impact their decision to inquire

Use the browser to actually perform these searches — don't just narrate what they "would" do.

---

## Notes

- Take screenshots at key moments for reference (especially the mobile layout and form)
- Spend 2-4 minutes per persona exploring (realistic mobile attention span)
- Stay in character — Nicole expects premium, Jess expects vibes, Sarah expects details
- Be honest and critical — this is meant to find real conversion barriers
- Pay special attention to the contact form: field count, required fields, mobile keyboard behavior, submit button visibility
- Note any content that would make great "screenshot to group chat" material vs. content that wouldn't
- Track scroll depth — how far does each persona actually scroll on mobile?
- Actually perform Google/TripAdvisor searches when personas would realistically do so

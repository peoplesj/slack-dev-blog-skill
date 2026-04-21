# slack.dev Blog Format Reference

This document captures patterns observed across ~20 published slack.dev/blog posts by 6+ authors in various roles (Developer Advocates, Documentation Engineers, Community Marketing, Developer Relations leadership). These are suggestions and tendencies, not rigid rules. Use them as a starting point and let the topic, author voice, and audience shape the final product.

---

## Title Patterns

Titles on slack.dev tend to:
- Land around 8-10 words
- Include "Slack" somewhere for product anchoring
- Lead with an action verb or benefit ("Make", "Deploy", "Bring", "Build")
- Name the specific feature or integration
- Avoid clickbait, but still create curiosity

Some titles break these patterns effectively. A playful title like "Saying Slack native slash commands five times fast", a personal essay like "How I actually use Slack Search (and you should too)", or a creative format like "Dear Slackbot" can work just as well when the tone matches the content.

**Examples that landed well:**
- "Make your AI agent think out loud in Slack" (action-oriented)
- "Deploy Agents to Slack Faster with Vercel Skills" (benefit-forward)
- "Bring Your Custom Data Into Slack Enterprise Search" (imperative)
- "Give users the power to choose: introducing optional scopes" (empowerment framing)
- "Beyond the Chatbot: 4 ways to integrate AI directly into Slack" (challenging assumptions)
- "Vibe coding with Cursor and the Slack platform MCP server" (casual, trend-aware)
- "Serving webhooks the right way: Flatten JSON for Workflow Builder" (direct, problem-solving)

---

## Opening

The strongest slack.dev openings tend to start with body text (no heading) and follow a loose three-beat rhythm:

1. **Something the reader recognizes.** A pain point, a scenario, a gap in their current experience. This earns attention.
2. **A bridge.** Why this matters, or what the ideal state looks like.
3. **The solution.** Name the feature or capability with a short value proposition.

The pattern works because the reader's problem comes before the product. But posts open in many different ways depending on the author and format:

**Patterns that have worked:**
- Vivid scenario: "You've seen it before. You send a message to an AI agent, and then... nothing."
- Trust framing: "When someone installs your Slack app, they're making a trust decision."
- Pain + gap: "Searching for information shouldn't mean juggling multiple browser tabs."
- Value-first: Lead with what the tools give the developer, then bridge to the how.
- Personal narrative: Opening with a story about a coworker, a personal habit, or even a rickroll prank before bridging to the feature.
- Principle-based: "AI agents are only as useful as the context and tools they can access." Start with a thesis, then build.
- Rhetorical challenge: "The explosion of LLMs has largely been associated with chat interfaces, but what if you could put an LLM to work right in the flow of your workday?"
- Relatable debugging story: "Sometimes, what looks like a straightforward automation turns out to have a few hidden layers."
- Aspirational repositioning: Reframing Slack from communication tool to organizational operating system, then building from there.

---

## Body Structure

**Headings.** Most posts use H2s as the primary structure. H3s are rare. When authors need sub-section hierarchy, they tend to use bold lead-in text at the start of a paragraph instead of adding a heading level. Heading names are usually short (2-6 words), title case, and mix descriptive with evocative.

Some authors use emoji in headings as scannable visual markers (e.g., "Just put quotes around it" followed by a speech emoji). Others skip headings entirely and write in continuous narrative flow. Both approaches work when the content supports them.

**A common section arc.** Many posts loosely follow this progression, though not all sections appear in every post:

1. Problem or challenge context
2. Feature introduction
3. How it works (implementation, code, steps)
4. Use cases, advanced features, or partner context (optional)
5. Get Started or Next Steps

The arc should feel natural to the topic. Shorter posts may combine or skip sections.

**Alternative structures that work well on slack.dev:**
- **Listicle with parallel sections** (numbered methods, each with a use case and link)
- **Q&A / community recap format** (real questions from users, answers from team members)
- **Personal discovery essay** ("Why I tried this" > "The experiment" > "Key learnings" > "What this means for you")
- **Debugging narrative** (problem encountered > investigation > root cause > solution)
- **No headings at all** (continuous narrative essay, especially for personal or storytelling posts)
- **Progressive skill-tree** (easiest technique first, building complexity)
- **TL;DR section** at the end for quick scanning

**Paragraphs.** Tend to be short: 2-4 sentences. Single-sentence paragraphs show up for emphasis. The blog generally favors easy scanning over dense blocks of text.

**Bold lead-in sub-sections.** When a section covers multiple parallel ideas, a common pattern is to bold the first phrase of each paragraph:

> **Graceful degradation.** If a user declines an optional scope, your app should still work. Build your feature checks around what permissions you actually have, not what you asked for.

---

## Content Elements

**Code blocks** appear in some technical posts but are surprisingly absent from many, even API announcements. When present, they tend to be short (under 10 lines), introduced with a sentence of context, and are usually JavaScript or shell commands. Several successful posts explain technical concepts entirely through prose, linking to documentation for implementation details instead.

**Inline links** (typically 5-10 per post) are woven into prose naturally. They point to API docs, GitHub repos, prior blog posts, quickstart guides, and partner sites.

**Lists** work well for feature capabilities, resource links, and step-by-step processes. Bold lead-in labels help when describing features in a list.

**Tables** are rare, mostly for structured reference data like SDK version matrices.

**Images and GIFs.** Most posts are text-first with no images in the body. However, some posts (particularly listicles or visual explainers) use animated GIFs to demonstrate features in action. Hero images are handled at the site level.

**Emojis** appear sparingly. Some authors use them as decorative heading markers or list bullets. Others don't use them at all. They generally don't appear in running prose.

**Speaker attribution.** Multi-voice posts (like AMA recaps) use attribution markers ("-- KK", "-- MC") to distinguish speakers throughout.

---

## Closing

Most posts end with some combination of these beats:

**Practical resources.** A short list of 2-5 links (docs, quickstart guides, templates, related posts) usually under a "Get Started" or "Next Steps" heading.

**An aspirational closer.** 1-2 sentences that zoom out from the feature to the bigger picture. This is the emotional landing of the post.

**Other closing patterns that work:**
- Encouragement and emotional payoff: "It's kind of satisfying when you nail the search on the first try. Your future self will thank you."
- Playful callback to the opening: Ending a rickroll-themed post with "this future is significantly more rich and significantly less... Rick."
- Honest production caveats: Being transparent about limitations ("we don't recommend using the hosted version in production")
- Forward-looking roadmap tease: Referencing upcoming capabilities to sustain engagement
- TL;DR summary for quick scanning
- Invitation for feedback: "Let us know what you think" with a direct contact channel

Examples of aspirational closers:
- "Building great AI experiences isn't just about the answer, it's about helping users understand and trust how you got there."
- "The Slack platform is evolving into a true WorkOS, and partners like Vercel are making it easier than ever to build the future of work."
- "Your institutional knowledge becomes more accessible, more discoverable, and fundamentally more valuable across your organization."
- "By offering multiple entry points, you give your users a choice in how they interact with your app."

The CTA lives in the resource links, not as a hard sell.

---

## Tone

**What the best posts share:**
- Direct and clear. No jargon without context.
- Short sentences for emphasis when it matters.
- Second-person address. Talk to the reader.
- Confident but not hype-heavy. State what the thing does. Let the reader decide if it's impressive.
- Problem-first framing. Start with what the developer is dealing with.

**Tone varies significantly by author and post type.** The blog doesn't have one voice — it has a range. The author's natural voice should drive these decisions:

- **Personal and playful:** Self-deprecating humor, cat photos, puns, pop culture references, emoji headings. (Rosanne Ussery, Jason Wong)
- **Empathetic and structured:** Vivid pain-point openings, conversational-technical hybrid, bold sub-sections, "Go build something great!" closers. (Maria Jose Hernandez)
- **Visionary and enterprise-scale:** Philosophical repositioning, long-form thought leadership (up to 2,100+ words), principle-based openings. (Kurt Kemple)
- **Clarity-focused and visual:** GIF-heavy demonstrations, parallel structure, scenario-driven. (Haley Elmendorf)
- **Community-centered and multi-voice:** Q&A formats, real user questions, multiple speaker attributions, authentic leadership voices. (Mia Moore)
- **Formal and institutional:** Third-person, no humor, thesis-statement openings, enterprise-audience language. (Slack Developers Team)

**Things that tend to weaken slack.dev posts:**
- Corporate filler ("leverage", "synergy", "holistic", "robust")
- Superlatives ("revolutionary", "game-changing", "best-in-class")
- Heavy passive voice
- Jargon without reader context
- Leading with the feature name before the reader knows why they should care

---

## Word Count and Pacing

Published posts range from about 480 to 2,100+ words. Most land between 600-900 words, producing a 3-6 minute read. But the topic and format should dictate length:

- Quick tips and listicles: 480-600 words
- Feature announcements and tutorials: 700-900 words
- Personal essays and discovery narratives: 900-1,200 words
- Thought leadership and security/best-practices deep dives: 1,200-2,100+ words
- Community recaps (AMA, changelog): 1,500-1,900 words

Short paragraphs, breathing room between ideas, and a natural reading rhythm matter more than hitting a specific word count. Word count targets refer to prose only and exclude code blocks.

---

## Social Summary

Every completed blog draft should include a ready-to-post social blurb for LinkedIn/social promotion. Based on patterns from the Slack Devs LinkedIn showcase:

**Goal:** In ~60-80 words, give a developer a reason to click through. The blurb should feel like something a real person posted, not a marketing team.

**Approaches that have worked:**
- Open with a relatable pain point, then tease the solution
- Lead with a surprising fact or counterintuitive claim from the post
- Pull a punchy quote or insight directly from the draft
- One-liner tease with no explanation (works for launches and announcements)
- Rhetorical question that reframes a familiar problem

**Guidelines:**
- Conversational, not corporate. Use "you/your" to speak directly to the reader.
- Light humor is welcome ("Yeah... let's not do that anymore")
- No hashtags (Slack Devs doesn't use them)
- Emojis as structural markers (bullet points, bookends) are fine, not scattered in prose
- Match the blurb tone to the author's voice and the post's energy
- Link goes at the end

**Examples from Slack Devs LinkedIn:**
- "What if your AI agent already knew everything your team discussed? That's the promise of building in Slack."
- "You know that frantic scramble when you can't find the right Google Doc right before a meeting? Yeah... let's not do that anymore."
- "Pssst... we've been working on something for you. Introducing the new Slack.dev homepage."

---

## Metadata (Generated with Final Draft)

Every completed blog draft should include:
- Word count (prose only, excludes code blocks)
- Estimated read time (~200 wpm average)
- Social summary (see above)
- 3 suggested titles that feel meaningfully different from each other (vary the approach based on what fits the topic and author voice)
- Suggested meta description (under 160 characters, for SEO/social previews)
- Author-provided reference links placed naturally in prose and closing resources

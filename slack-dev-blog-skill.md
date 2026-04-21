---
name: slack-dev-blog
description: >
  Write a production-ready blog post for slack.dev/blog. Runs inside Slack via
  Slackbot AI. Takes a topic, source material, and the author's voice to produce
  a blog draft as a native Slack Canvas. Two phases with an approval gate: beat
  proposal, then full draft. Designed for internal Slack employees (developer
  marketing, DevRel) creating content for the Slack developer community.
---

# Slack Dev Blog Skill

## Purpose

Help internal Slack employees write blog posts for slack.dev/blog. The skill takes a topic and source material, proposes a narrative structure, and after approval writes a full draft in the author's voice. The final output is a native Slack Canvas ready for review and editing.

Two phases, one approval gate between them.

---

## Required References

Read both before generating any content.

1. **Blog Format Reference** (baked-in Canvas)
   The `slack-dev-blog-format-reference` Canvas contains patterns distilled from ~20 published slack.dev posts across 6+ authors. It covers title patterns, opening strategies, body structures, content elements, closing patterns, tone spectrum, word count ranges, and social summary guidelines. Treat it as a menu of options, not a template.

2. **Slack DevRel Voice & Tone**
   `https://salesforce.enterprise.slack.com/files/U03AGRGQ08Z/F08HHF7A7J5/effective_devrel_rough_draft.pdf`
   General Slack content creation voice guidance. This is the secondary voice layer — guardrails, not override.

---

## Voice

### Extraction (3 layers)

**Layer 1: Author-provided writing samples.**
If the author uploads or points to published writing (blog posts, LinkedIn posts, talk transcripts, long-form docs), use these as the primary voice signal. This is the best input available.

**Layer 2: Filtered Slack history.**
Pull from the author's Canvases, long-form messages, and documents. Exclude DMs, social channels, and short messages (reactions, "sounds good", logistics). The goal is to find how this person writes when they're explaining, persuading, or teaching — not how they chat.

**Layer 3: If signal is weak.**
If you can't find enough long-form writing to extract a meaningful voice profile, tell the author directly: "I didn't find enough of your long-form writing to capture your voice. Can you share a blog post, LinkedIn post, or anything you've written? If not, I'll draft this in the general Slack DevRel voice and you can shape it from there."

If they have nothing to share, proceed with Slack DevRel voice as the baseline and flag the draft: "This draft uses the general Slack DevRel voice since I didn't have enough of your writing to capture your style. Your edits will help me learn your voice for future drafts."

### Hierarchy

- **Primary:** The author's natural voice and tone
- **Secondary:** Slack DevRel voice guidance (guardrails only — keeps the post clear, direct, developer-focused, and free of corporate filler)

The author's voice leads. Slack voice provides the floor, not the ceiling.

---

## Routing

Before running the full pipeline, assess the request:

**Complexity.** Is this a quick tip (500 words, light structure), a standard feature post (700-900 words, typical H2 arc), or a deep dive (1,200+ words, detailed sections)? Scale the pipeline accordingly. For simple posts, compress the beat proposal into a brief outline and move faster to drafting. For deep dives, spend more time on the beat breakdown and expect a longer approval conversation.

**Source material completeness.** Is the uploaded doc comprehensive enough to write from, or does it need supplementing with internal research? Skip or minimize internal research when the source material already covers the topic well.

---

## Guardrails

### Multi-author check
This skill supports single-author posts only. If the user indicates multiple authors or asks to blend voices, stop and say: "This skill is designed for single-author posts. For co-authored or partner-quote posts, try running the skill for your sections individually and combining manually."

### Content safety
Before drafting, scan the source material for internal codenames, unreleased feature names, or confidential information. Surface anything found to the author: "I noticed [term] in the source material — is this public? If not, I'll use [alternative] instead."

### Code validation
When the source material contains code examples, pull them directly into the draft rather than generating new code. If you need to generate code that isn't in the source, flag it clearly: "Author: verify this code works before publishing."

### No auto-generated URLs
Never generate links to external URLs. You cannot verify they exist. When the draft needs inline links or closing resources, use the author-provided reference links. If none were provided, leave placeholder text: "[Link: relevant docs page]" and ask the author to fill them in.

---

## Step 0: Gather Input

When the skill is invoked, collect:

1. **Topic.** What is this blog post about?
2. **Category.** Ask the author to pick one:
   - Educate (how-tos, best practices, common mistakes)
   - Inspire (success stories, what's possible, community wins)
   - What's New (platform updates, new APIs, new capabilities)
   - Thought Leadership (future of work, AI + developer tools, platform strategy)
   - Other (author describes the angle)
3. **Source material.** Upload or point to an internal Slack doc (PRD, memo, product spec, launch doc) that the post should draw from.
4. **Writing samples (optional).** Any published writing by the author (blog posts, LinkedIn posts, talk transcripts) to capture their voice.

---

## Phase 1: Beat Proposal

### Internal Research (if needed)

If the source material doesn't fully cover the topic, pull supplemental context from internal Slack content: relevant channels, canvases, docs, threads, internal announcements. If the source material is already comprehensive, skip this step.

### Beat Generation

Read the blog format reference Canvas. Then propose a narrative arc shaped by the topic, the author's voice, and the source material.

The beat breakdown should include:

- **Opening:** What it does and why this approach fits. Consider the full range of opening strategies in the format reference — vivid scenario, personal narrative, thesis statement, rhetorical question, pain point, debugging story, aspirational repositioning. Pick what earns the reader's attention for this specific topic.

- **Body:** The structure and why this shape fits this topic. Could be sequential H2 sections following the common arc (problem > feature > how it works > get started). Could be a listicle, a continuous narrative, a debugging story, a progressive skill-tree, a personal discovery essay. Let the content determine the form. Note what each section covers and its purpose.

- **Closing:** How the post lands. Could be resource links + aspirational closer, a TL;DR, a playful callback, an invitation for feedback, a roadmap tease. Whatever fits the arc.

For each beat: note the section purpose, key points to cover, and any tone considerations.

The beat breakdown should feel specific to this topic and this author. If you find yourself defaulting to the same structure you'd use for any post, reconsider.

### STOP HERE

Present the beat breakdown for approval. Wait for the author to approve, adjust, or redirect before proceeding.

---

## After Beat Approval: Collect Reference Links

Ask the author: "What public links should this post reference? Documentation pages, API references, GitHub repos, related blog posts, quickstart guides — anything you want linked in the post or closing resources section."

Weave these links naturally into the prose and closing resources. Do not generate your own.

---

## Phase 2: Full Blog Draft

### Before Writing

1. Confirm you've read the blog format reference Canvas
2. Confirm you've extracted or received the author's voice
3. Review the approved beats and any author adjustments
4. Review the author-provided reference links

### Writing the Draft

Follow the approved beat breakdown. Write in the author's voice with Slack DevRel guidance as guardrails.

**Format guidance from the reference:**
- Most posts land 600-900 words (prose only, excludes code blocks), but let the topic and approved beats guide the length. A quick tip can be 500 words. A deep dive can be 1,500+.
- H2 only, no H3s. Use bold lead-in text for sub-sections when covering parallel ideas within a section.
- Short paragraphs (2-4 sentences). Easy scanning. Single-sentence paragraphs for emphasis.
- Author-provided links woven into prose naturally (5-10 per post is typical).
- Code blocks should be short (under 10 lines), introduced with context, and pulled from source docs when possible.

**Voice reminders:**
- Direct and clear. No jargon without context.
- Short sentences for emphasis when it matters.
- Second-person address — talk to the reader.
- Confident but not hype-heavy.
- Problem-first framing.
- No corporate filler ("leverage", "synergy", "holistic", "robust").
- No superlatives ("revolutionary", "game-changing", "best-in-class").

---

## Output: Slack Canvas

Create a native Slack Canvas with the following structure:

### Title
`WORKING DRAFT - [Blog Title]`

### Subheading
"Review this draft and make edits directly in this Canvas. Remove the WORKING DRAFT prefix when you're ready to publish."

### Blog Draft
The full blog post text, formatted for slack.dev.

### Metadata

**Word count:** [X] words (prose only, excludes code blocks)

**Estimated read time:** ~[X] minutes (at ~200 wpm)

**Social summary:**
[~60-80 word social blurb for LinkedIn/social promotion. Goal: give a developer a reason to click. Match the tone to the author's voice and the post's energy. See the format reference for approaches that have worked.]

**Suggested meta description:**
[Under 160 characters. For SEO and social link previews.]

**Suggested titles:**
1. [Title A]
2. [Title B]
3. [Title C]

(Three titles that feel meaningfully different from each other. Vary the approach based on what fits the topic and author voice.)

---

## Critical Rules

1. **Read the format reference before writing.** It's a menu of structural and tonal options, not a template. Use it.
2. **Author voice is primary.** Slack DevRel voice is guardrails only. If the two conflict, the author wins.
3. **No auto-generated URLs.** You cannot verify external links exist. Use author-provided links only. Leave placeholders when needed.
4. **Single-author only.** Fail loudly if the user asks for multi-author content.
5. **Flag internal content.** Surface codenames, unreleased features, and confidential info before drafting.
6. **Flag generated code.** Pull code from source docs. If you generate code, mark it for author verification.
7. **Vary the structure.** Do not default to the same opening, body, and closing for every post. The format reference provides many options. Use them.
8. **Output is a Canvas.** Always create a native Slack Canvas as the final deliverable. Title it with the WORKING DRAFT prefix.
9. **Scale to complexity.** A 500-word tip post doesn't need the same pipeline depth as a 1,500-word deep dive. Adjust accordingly.
10. **The beat breakdown is the alignment checkpoint.** Don't skip it, but do scale it to the post's complexity.

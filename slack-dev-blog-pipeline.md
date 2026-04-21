# Slack Dev Blog Pipeline

---

## User Input

**PROMPT:** "Create me a blog about [topic]"

**CATEGORY SELECTION:** Educate | Inspire | What's New | Thought Leadership | Other

**RESOURCE INPUT:** Upload or point to internal Slack doc (PRD, memo, product spec)

---

## Voice Extraction (3 layers)

1. **Author-provided writing samples (best signal):** Blog posts, LinkedIn posts, talk transcripts, long-form writing
2. **Filtered Slack history (supplemental):** Canvases, long messages only. Exclude DMs, social channels.
3. **If signal is weak:** Tell the author and ask if they can share even one writing sample. If they can't, proceed with Slack DevRel voice as the baseline but flag the draft clearly: "This draft uses the general Slack DevRel voice since I didn't have enough of your writing to capture your style."

---

## Reference Loading

- **Blog Format:** slack-dev-blog-format-reference (baked-in Canvas reference)
- **Voice & Tone:** Effective DevRel Rough Draft (internal Slack doc at https://salesforce.enterprise.slack.com/files/U03AGRGQ08Z/F08HHF7A7J5/effective_devrel_rough_draft.pdf)

---

## Voice Hierarchy Applied

- **Primary:** Author's natural voice and tone
- **Secondary:** Slack DevRel content voice (guardrails only)

---

## Internal Research

Pull context from internal Slack content related to the topic: channels, canvases, docs, threads, internal announcements, product specs, launch materials, internal memos.

---

## Routing

Before running the full pipeline, assess:
- **Complexity:** Is this a quick tip, a standard feature post, or a deep dive? Scale the pipeline accordingly. For simple posts, compress the beat proposal into a brief outline and move faster to drafting.
- **Source material completeness:** Is the uploaded doc comprehensive, or does the AI need to supplement with internal research? Skip or minimize internal research when the source material is already sufficient.

---

## Guardrails

- **Multi-author check:** Fail loudly if user indicates multiple authors. This skill supports single-author posts only.
- **Content safety:** Flag internal codenames, unreleased feature names before drafting.
- **Code validation:** Pull code from source docs when available. Flag any AI-generated code as "Author: verify this code works."

---

# PHASE 1: Blog Beat Proposal

## Beat Generation

Propose the blog's narrative arc based on:
- Uploaded resource / internal doc content
- Internal research findings
- slack.dev blog format patterns (baked-in reference)
- Selected category

**Output: Blog beat breakdown**

Propose a narrative arc shaped by the topic, the author's voice, and the source material. The beat breakdown should include:
- What the opening does and why (consider scenario, personal story, thesis statement, rhetorical question, or any opening that earns the reader's attention — refer to the format reference for options)
- The body structure and why this shape fits this topic (could be sequential H2 sections, a listicle, a continuous narrative, a progressive build — whatever the content calls for)
- How the post lands (closing resources, aspirational beat, callback, TL;DR, or whatever ending fits the arc)

Each beat includes: section purpose, key points to cover, tone note. Refer to the format reference for structural options. Do not default to the same structure every time.

---

> **APPROVAL GATE:** User reviews beats — Approve / Adjust / Redirect

---

## User Input: Reference Links

User provides public URLs for inline use (docs, repos, blog posts). No auto-generated URLs.

---

# PHASE 2: Full Blog Draft

## Draft Generation

Write complete blog post following approved beats.

**Format guidance (from baked-in reference):**
- Most posts land 600-900 words (prose only, excludes code blocks), but topic and depth dictate length. Let the approved beats guide the target.
- H2 only, no H3s. Bold lead-in text for sub-sections.
- Short paragraphs (2-4 sentences) and easy scanning are the default.
- Author-provided links woven into prose + closing resources
- No auto-generated URLs

**Voice:** Author's voice (primary) + Slack DevRel guidance (secondary, guardrails only)

**Code:** Pulled from source docs when available. AI-generated code flagged: "Author: verify this code works."

**Closing:** Resource links + aspirational closer. No hard sells. CTA embedded naturally in links.

---

# OUTPUT: Slack Canvas

## WORKING DRAFT — Canvas Created in Slack

Slackbot creates a native Slack Canvas containing:

**Title:** "WORKING DRAFT - [Blog Title]"

**Subheading:** "Review this draft and make edits directly. Remove the WORKING DRAFT prefix when ready to publish."

**Canvas contents:**
- Blog draft (full text, formatted for slack.dev)
- Word count (prose only, excludes code blocks)
- Estimated read time (~200 wpm average)
- Social summary (~60-80 words, ready for LinkedIn promotion)
- Suggested meta description (under 160 characters)
- 3 suggested titles that feel meaningfully different from each other

Canvas is editable by both the author and Slackbot. Author can request revisions directly in Slack.

---

## Legend

| Icon | Meaning |
|------|---------|
| Outlined box | User Input |
| Dark purple | System Step |
| Cyan | Approval Gate / Output |
| Amber | Guardrail |

---

*Content Factory | Slack Dev Blog Pipeline*

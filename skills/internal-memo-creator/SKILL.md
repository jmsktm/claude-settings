---
name: internal-memo-creator
description: "Creates clear, professional internal memos for company communication including policy changes, decisions, action requests, and announcements. Use when drafting memos, documenting decisions, communicating policy changes, or creating internal announcements."
metadata:
  slug: internal-memo-creator
  category: communication
  complexity: simple
  version: "1.0.0"
  author: "ID8Labs"
  triggers: "write memo, create memo, draft internal memo, internal communication, policy memo, decision memo, meeting summary"
  tags: "memo, internal-communication, documentation, company-communication"
---

# Internal Memo Creator

This skill produces clear, professional internal memos for company communication. It handles policy changes, important announcements, action requests, decision documentation, directives, and meeting summaries. The agent ensures each memo is well-structured, appropriately toned, and achieves its communication objectives.

Memos serve as official internal documentation. They must be clear, professional, and create a paper trail while remaining accessible and actionable. The agent balances formality with readability so that each message is received and acted upon.

## Core Workflows

### Workflow 1: Create Standard Memo
1. Ask for recipient, subject, and key message.
2. Draft using the Standard Memo Format below.
3. **Review checklist**: Main point in first sentence? All action items have owners and dates? Tone matches audience? Attachments referenced?

### Workflow 2: Policy Documentation
1. State what is changing and the effective date in the opening.
2. Explain rationale (why this policy exists).
3. Detail specific requirements and expectations.
4. List enforcement/accountability measures.
5. Provide resources, FAQ link, and contact for questions.

### Workflow 3: Action Request Memo
1. State the ask and deadline in the first two sentences.
2. Provide context (why it matters, what happens if missed).
3. Assign named owners to each action item with due dates.
4. Include submission instructions (template link, portal, format).
5. Offer support (office hours, contact email).

## Quick Reference

| Action | Command/Trigger |
|--------|-----------------|
| Policy memo | "Write memo about new [policy]" |
| Decision memo | "Create memo documenting [decision]" |
| Action request | "Draft memo requesting [action]" |
| Information memo | "Write informational memo on [topic]" |
| Announcement | "Create memo announcing [news]" |
| Directive | "Write directive memo for [initiative]" |
| Status update | "Draft status memo on [project]" |
| Meeting summary | "Create memo summarizing [meeting]" |

## Standard Memo Format

The agent should follow this structure for all memos:

```
MEMORANDUM

TO: [Recipient(s) - Name and Title]
FROM: [Sender - Name and Title]
DATE: [Full Date]
RE: [Subject - Clear, Specific Topic]

[Opening paragraph: State purpose clearly in first 1-2 sentences. Lead with the main point or action needed.]

[Body paragraphs: Provide necessary context, background, details, or rationale. Use headers and bullets for readability.]

[Closing paragraph: Summarize key points, restate action items if any, provide next steps or contact information.]

[Optional: Attachments or appendices listed]
```

## Memo Types

The agent supports six memo types. Full templates with realistic examples for each type are available in `references/memo-templates.md`:

1. **Policy Memo** -- Communicates new or updated policies with rationale, requirements, timeline, and resources.
2. **Decision Memo** -- Documents a decision with rationale, impact assessment, next steps, and action items with owners.
3. **Action Request Memo** -- Requests specific actions with deadlines, submission instructions, and support resources.
4. **Informational Memo** -- Shares information such as schedules, changes, or updates with timeline and accommodations.
5. **Meeting Summary Memo** -- Captures attendees, key decisions, discussion highlights, action items, and next steps.
6. **Directive Memo** -- Issues mandatory requirements with implementation timeline, expectations, and accountability measures.

## Key Principles

- **Lead with the point**: The main message or action belongs in the first sentence, not buried in background.
- **Be specific**: Use concrete dates, numbers, owners, and expectations rather than vague language.
- **Structure for scanning**: Use ALL CAPS headers, bullet points, and tables so readers find information quickly.
- **Match tone to type**: Policy memos are professional and clear; directives are authoritative; action requests convey urgency.
- **Close with next steps**: Every memo ends with contact information, deadlines, or follow-up details.
- **Assign ownership**: Action items always have a named owner and due date.

For detailed templates, writing best practices, formatting guidelines, distribution guidance, and record-keeping standards, see `references/memo-templates.md`.

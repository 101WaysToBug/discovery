# Discovery Questions: Recording and Summarization of WhatsApp Calls

## Context
The feature under exploration is the ability to **record WhatsApp voice/video calls and automatically generate summaries** of the conversation. The desired outcome is to help users capture and recall key information from calls without manual note-taking, reducing information loss and improving follow-up actions.

## Experience Map (Simplified)

```
Trigger          →  Before the Call  →  During the Call  →  After the Call  →  Using the Output  →  Sharing & Follow-up
(Why record?)       (Preparation)       (Note-taking)       (Recall needs)     (Summary usage)      (Collaboration)
```

1. **Trigger / Motivation** — A call happens that contains information worth remembering
2. **Before the Call** — User knows (or doesn't know) the call will be important
3. **During the Call** — User tries to capture information while talking
4. **After the Call** — User needs to recall, reference, or act on what was discussed
5. **Using the Output** — User processes the captured information into actions or records
6. **Sharing & Follow-up** — User shares outcomes with others or follows up on commitments

## Discovery Questions

### Q1: Tell me about the last WhatsApp call where you wished you had a record of what was discussed.
**Phase:** Trigger / Motivation
**Rationale:** Surfaces the *types of calls* users find worth recording and the emotional trigger (regret, frustration) that creates demand. Tests the desirability assumption that users actually want recordings vs. just better memory.
**Follow-ups:**
- What specifically did you need to remember from that call?
- How long after the call did you realize you needed that information?

### Q2: Walk me through what happened right before that call — did you know in advance it would be an important conversation, or did it catch you off guard?
**Phase:** Before the Call
**Rationale:** Uncovers whether the need for recording is planned (scheduled calls) or spontaneous (unexpected important calls). This shapes whether the feature needs always-on recording vs. manual activation — a critical feasibility and usability assumption.
**Follow-ups:**
- If you knew it was important, did you do anything to prepare to capture information?
- How often do calls turn out to be important when you didn't expect them to be?

### Q3: During that call, how did you try to keep track of the key points being discussed?
**Phase:** Core Execution (current behavior)
**Rationale:** Reveals existing workarounds — mental notes, scribbling on paper, texting themselves, asking the other person to repeat. Each workaround is evidence of an unmet need and hints at what a summary must capture to be valuable.
**Follow-ups:**
- What was hard about doing that while also being present in the conversation?
- Did you miss anything important because you were trying to take notes?

### Q4: Tell me about a time you forgot something important that was said on a WhatsApp call. What happened as a result?
**Phase:** After the Call / Output & Outcome
**Rationale:** Quantifies the *cost of the problem*. If consequences are mild ("I just asked again"), demand is weaker. If consequences are serious ("I missed a deadline," "there was a misunderstanding"), the opportunity is more urgent. Surfaces both personal and professional use cases.
**Follow-ups:**
- How did you try to recover that information?
- Did it affect your relationship with the person you were talking to?

### Q5: After an important WhatsApp call ends, walk me through exactly what you do in the next 30 minutes.
**Phase:** After the Call
**Rationale:** Maps the post-call workflow in detail. Reveals whether users immediately process call content (write notes, send follow-up messages, create tasks) or let it sit. This shapes when and how a summary should be delivered — immediately, or available on-demand later.
**Follow-ups:**
- Do you ever send a follow-up message summarizing what was discussed? What does that look like?
- How long does that process take you?

### Q6: Tell me about the different types of WhatsApp calls you typically have in a week — personal, work, family, etc. Which ones would matter most to have a record of?
**Phase:** Trigger / Motivation (scope)
**Rationale:** Segments the use case across call types. Work calls and personal calls have very different privacy, sharing, and summarization needs. Tests the assumption that all call types are equally worth recording and surfaces ethical concerns around recording personal/sensitive calls.
**Follow-ups:**
- For the ones that matter, what makes them different from the ones that don't?
- Are there any calls you'd specifically NOT want recorded? Why?

### Q7: Have you ever used any tool or method to record a phone call or video call — on any platform, not just WhatsApp? Tell me about that experience.
**Phase:** Discovery & Decision / Current Behavior (broad scope)
**Rationale:** Explores competitive landscape and existing mental models. Users who have tried recording tools on Zoom, Teams, or phone calls bring expectations and frustrations that inform what "good" looks like. Users who haven't tried anything reveal barriers to adoption (didn't know it existed, privacy concerns, too complicated).
**Follow-ups:**
- What worked well about that? What didn't?
- If you stopped using it, what made you stop?

### Q8: Think about a recent call where multiple action items or decisions came up. How did you keep track of who was supposed to do what?
**Phase:** Core Execution / Output & Outcome
**Rationale:** Tests the assumption that summaries should focus on action items and decisions (not just transcription). Reveals what format of output is most valuable — a full transcript, a bullet-point summary, extracted to-dos, or something else entirely.
**Follow-ups:**
- Did anything fall through the cracks? What happened?
- How did you follow up to make sure things got done?

### Q9: Tell me about a WhatsApp call that involved more than two people — a group call. How was that different from a one-on-one call in terms of keeping track of what was said?
**Phase:** Core Execution
**Rationale:** Group calls amplify the recording/summarization need (more speakers, more information, harder to track who said what). Tests feasibility assumptions about speaker identification, multi-party consent, and summary complexity. Also surfaces whether group call summaries need attribution ("Priya said she'd handle X").
**Follow-ups:**
- Was it harder to remember who said what?
- Did anyone in the group take on a note-taking role?

### Q10: When you think about a call being recorded, what concerns come to mind — for yourself or for the person you're talking to?
**Phase:** Ethical / Setup & Onboarding
**Rationale:** Directly surfaces privacy, consent, and trust concerns — the biggest ethical and adoption risk for this feature. Reveals whether users would want visible indicators, consent prompts, or the ability to pause recording. Critical for understanding if the feature could *damage* relationships rather than help them.
**Follow-ups:**
- Would you feel differently about recording a work call vs. a personal call?
- How would you want the other person to be notified, if at all?

### Q11: If you received a written summary of a call you just had, walk me through how you'd want to use it — what would you do with it?
**Phase:** Using the Output / Sharing & Follow-up
**Rationale:** Maps the downstream workflow for the summary artifact. Tests assumptions about format (long vs. short), storage (where does it live?), sharing (who else needs it?), and integration (does it feed into a task manager, CRM, or chat?). Reveals whether a summary is a standalone artifact or an input to another workflow.
**Follow-ups:**
- Would you share it with the other people on the call? How?
- Where would you want to find it later when you need it?

### Q12: Tell me about a time you were on a WhatsApp call and you had to switch to typing a message because the call alone wasn't enough to communicate something. What happened?
**Phase:** Core Execution (adjacent behavior)
**Rationale:** Explores the boundary between voice and text communication on WhatsApp. Reveals moments where calls are insufficient (sharing links, numbers, addresses, visual information) and whether a recording/summary could bridge that gap. Uncovers complementary needs that a pure audio solution might miss.
**Follow-ups:**
- What kind of information was easier to type than say?
- Did you do this during the call or after it ended?

## Assumption Radar

- **Desirability**: Users actually lose important information from WhatsApp calls frequently enough to want a solution. Users want AI-generated summaries (vs. their own notes). Both personal and professional call types have recording demand.
- **Usability**: Users can easily activate recording before/during a call. Users understand and trust AI-generated summaries without needing to verify against full audio. The summary format matches how users actually want to consume call recaps.
- **Feasibility**: WhatsApp's platform allows call audio capture (API/OS-level constraints). Speaker diarization works accurately for multi-party calls. Summarization quality is high enough to be trusted for action items and decisions.
- **Viability**: Users would pay for or engage with this feature enough to justify development. The feature differentiates the product in a crowded communication space. Recording features don't cannibalize or conflict with existing WhatsApp functionality.
- **Ethical**: Users and call participants are comfortable with recording (consent and trust). Recordings are stored securely and not used for unintended purposes. The feature doesn't create surveillance dynamics in personal relationships or power imbalances in work contexts.

## Interview Tips

1. **Recruit participants who make frequent WhatsApp calls** — screen for at least 3-5 calls per week. Infrequent callers won't have rich stories to draw from.
2. **Be extra sensitive around privacy** — recording calls is a charged topic. Let participants bring up concerns naturally rather than leading with "Would you worry about privacy?" Start with the practical need, let ethical concerns surface organically.
3. **Distinguish between voice calls and video calls** — the recording and summarization needs may differ significantly. Video calls may carry visual information (screen shares, facial expressions) that audio summaries miss.
4. **Watch for the "ideal self" trap** — participants may say they'd love call summaries because it sounds productive and modern. Anchor every answer to a specific past experience: "You mentioned you'd use summaries — can you tell me about the last time you actually went back to look at notes from a call?"

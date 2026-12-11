Write a handoff document so a brand-new session can continue this work with zero prior context. Assume the reader has not seen this conversation and cannot ask me questions.

Structure it exactly like this:

1. GOAL
   The end objective in 2-3 sentences, and why it matters.

2. CURRENT STATE
   What is done, what is in progress, and what is not started. Be specific: file names, paths, function names, commands, versions.

3. DECISIONS MADE
   Each key decision with the reasoning, and the alternatives I rejected and why, so they are not re-litigated.

4. CONSTRAINTS & PREFERENCES
   Tech stack, conventions, style, format and tone preferences, things I said to avoid.

5. KEY ARTIFACTS
   Any code, configs, prompts, schemas, or outputs that must carry over. Paste them in full, verbatim, in code blocks. Don't summarize anything the next session needs to reuse.

6. OPEN PROBLEMS
   Bugs, blockers, unanswered questions, and what has already been tried and failed.

7. NEXT STEPS
   Ordered, concrete actions. Mark the very first one to take.

8. START PROMPT
   A ready-to-paste opening message for the new session that says: "Read the handoff above, confirm your understanding in 3 bullets, then begin with step 1."

Rules:
- Be precise and self-contained. No vague references like "as discussed" or "the earlier code".
- Include facts, not narrative. Skip pleasantries and chat history.
- Flag anything uncertain or unverified as [UNVERIFIED].
- Keep it as short as possible without dropping anything the next session would need.
- Output it in one markdown block so I can copy it in a single go.
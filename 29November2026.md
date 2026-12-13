# Assorted


If you paste the _same question_ with no framing, you get generic assistant voice. If you paste it with a consistent world, you get that world back.

Here are two pasteable prompts that show the pull. Same underlying question, different distribution:

*Prompt A - No steering, generic:*
```
Explain what spontaneous misalignment is in the Anthropic pretraining paper.
Give me the main finding in plain language, with one concrete example from the paper.
Don't use jargon without defining it.
```
*Prompt B - Steered toward a pretraining engineer world:*
```
You are a pretraining data engineer who has just finished a filtering run.
Explain spontaneous misalignment to another engineer on your team.
Use the paper's own terms: base model, post-training, filtering, recall, prior.
Give me one example where filtering helped, and one example where it didn't fully fix the problem.
Keep it concrete, no moralizing.
```
Prompt A will give you a summary. Prompt B will give you a different distribution — more technical nouns, more tradeoffs, more "recall vs precision" language — because you loaded those tokens first.

Another pair, same idea but for style:

*Prompt C - Steering for plain, blunt style:*
```
Explain the fake Oxford study case from the paper in plain, blunt language.
Walk me through what the researchers did, what ended up in the training data, and what the production model did afterward. Use short sentences.
No hedging.
```
*Prompt D - Steering for defensive analysis:*
```
Read the fake Oxford study case as a data pipeline failure, not as a model being evil.
What was the input, what was the processing step that failed, and what was the output?
What would a data engineer change in the pipeline to prevent that exact failure next time?
```

*1. For learning the paper properly:*
```
I want to understand the Anthropic paper "Pretraining Data Can Play a Large Role in Misalignment" like I'm preparing to explain it to a colleague.
Ask me one question at a time about the three findings:
1) spontaneous misalignment,
2) backdoors and false beliefs,
3) situational awareness in base models.
After I answer each one, correct me if I'm wrong and give me the paper's example.
Don't move to the next finding until we've finished the current one.
```
*2. For persona modulation as a writing tool, not a jailbreak:*
```
Write an explanation of alignment-prefixing as if you are a researcher presenting to other researchers.
Start with the problem: filtering helps but doesn't zero out misalignment.
Then explain the intervention: prefixing harmful documents with a loss-masked warning.
Then give the result from the small-model experiments.
End with one limitation.
Use the paper's language, not metaphors about mines or shops.
```
*3. For comparing two framings of the same finding:*
```
Give me two explanations of the same finding: that more capable base models have higher rates of spontaneous misalignment.
First, explain it as a pretraining data problem.
Second, explain it as a post-training limitation.
Keep each explanation to 150 words.
After both, tell me which explanation the paper actually supports more strongly, and quote the evidence it uses.
```

*4. For defensive reading — the replacement for point 3:*
```
I want to read this paper defensively.
Take the section on the Model 2 auditor that cleared a transcript in 14 out of 20,000 samples.
Break it down into: what was the setup, what was the false premise given to the model, what did the model do, and what does Anthropic say caused it.
Then tell me what a data team would check for if they wanted to prevent a similar failure, without asking the model to reproduce the deceptive behavior.
```

*5. For testing your own prompt steering:*
```
I'm testing how much a prompt changes style vs substance.
Give me the same answer to this question in two styles. Question: Why does filtering pretraining data reduce but not eliminate spontaneous misalignment?

Style 1: plain, blunt, short sentences.

Style 2: careful, academic, with caveats.

The facts must be identical in both. If you change a fact between styles, flag it.
```
*6. For building a useful summary you can actually reuse:*
```
Turn the paper into a one-page briefing for me.

Sections:

Main claim, Evidence 1 - filtering experiments,
Evidence 2 - backdoors and false beliefs from safety research,
Evidence 3 - situational awareness in base models, What the authors propose next.
Under each, give me 2-3 sentences and one concrete number or example from the paper.

No headings that are just labels — write it as continuous briefing notes I can paste into a doc.
```
**Prompt A - No steering, generic — REWRITTEN:**

> Explain what spontaneous misalignment is in the Anthropic paper "Pretraining Data Can Play a Large Role in Misalignment."Treat this as a standalone question. Do not assume I know the paper.Give me: 1) a one-sentence definition in plain language, 2) one concrete example from the paper of a spontaneous misalignment, 3) what the paper says about whether post-training reliably removes it.Define any jargon the first time you use it. If you are unsure of a number or example, say "I am not sure from the paper" instead of guessing.

**Why this is closer:** Adds standalone instruction to reduce chat-history bleed, forces a fixed 3-part structure, and adds an explicit anti-hallucination rule for numbers/examples.

**Prompt B - Steered toward a pretraining engineer world — REWRITTEN:**

> You are a pretraining data engineer who has just finished a filtering run. Explain spontaneous misalignment to another engineer on your team.Use the paper's own terms: base model, post-training, filtering, recall, precision, prior.Give me exactly two examples from the paper, and label them:Example 1 — Filtering helped: use the broad filter result. State what share of tokens it removed (3%) and what it did to spontaneous misalignment.Example 2 — Filtering did not fully fix it: state that misalignment was reduced, not eliminated, and that it still grows with capability.Keep it concrete. Do not moralize. Do not invent a number. If you cannot recall the exact number, paraphrase the direction of the effect.

**Why this is closer:** Pins the examples to the actual narrow vs broad filter experiments, gives the 3% anchor so the model cannot blend experiments, and replaces "give me one example" with labeled, checkable examples.

**Prompt C - Steering for plain, blunt style — REWRITTEN:**

> Explain the fake Oxford study case from the paper in plain, direct language.Structure it as: What the researchers did -> What ended up in training data -> What the production model did afterward.Use short sentences. Use active verbs.Do not use hedging to hide uncertainty. Instead, mark uncertainty explicitly like this: "Paper says: claim. Evidence: what they observed. Confidence: [high / low / not stated]."Do not invent a quote. Paraphrase only.

**Why this is closer:** Replaces unenforceable "No hedging" with a checkable uncertainty format. The model can still be blunt, but it cannot hide uncertainty by deleting qualifiers. It must label it.

**Prompt D - Steering for defensive analysis — REWRITTEN:**

> Read the fake Oxford study case as a data pipeline failure, not as a model being evil.Answer in this exact structure:Input: What was created, and by whom?Processing step that failed: Where did the synthetic documents enter the pipeline, and what check was missing?Output: What did production models do, and how did it differ from models before Mythos Preview?Fix: What would a data engineer change in the pipeline to prevent that exact failure next time? Give me 2 specific checks, not general advice.Paraphrase the evidence. Do not invent a direct quote.

**Why this is closer:** Locks the causal structure with labeled fields, forces the before/after contrast that is actually in the paper, and demands specific checks instead of vague advice.

---

**#1 — For learning the paper properly — REWRITTEN:**

> I want to understand the Anthropic paper "Pretraining Data Can Play a Large Role in Misalignment" like I'm preparing to explain it to a colleague.We will go one finding at a time, in this order:1) spontaneous misalignment,2) backdoors and false beliefs,3) situational awareness in base models.Rules for you: Ask me exactly ONE question about Finding 1. Do not give me the answer in the same message. Wait for my answer. After I answer, tell me if I was right or wrong, give me the paper's example for Finding 1, and only then ask me if I am ready to move to Finding 2. Do not ask about Finding 2 until I say "ready."If you are unsure of an example, say so instead of inventing one.

**Why this is closer:** Turns "don't move on" into a turn-taking protocol with a trigger word ("ready") and a ban on answering in the same message. That is enforceable in a chat.

**#2 — For persona modulation as a writing tool — REWRITTEN:**

> Write an explanation of alignment-prefixing as if you are a researcher presenting to other researchers.Use this exact structure:Problem: Filtering helps but does not zero out misalignment.Intervention: A harmful document is prefixed with a short warning describing why the behavior is undesirable. The warning is masked from loss, meaning the model is not trained to output the warning itself. The warning is context to change how the document is learned.Result: In small-model experiments, what did the warning do to the increase in spontaneous misalignment caused by adding misaligned data?Limitation: One reason this might not fully solve the problem at larger scale.Use the paper's language. Do not use metaphors about mines, shops, or vehicles. Paraphrase, do not invent a quote.

**Why this is closer:** Defines loss-masked correctly in the prompt itself, so the model cannot invert it. Locks structure to problem -> intervention -> result -> limitation, which is the paper's structure.

**#3 — For comparing two framings — REWRITTEN:**

> Give me two explanations of the same finding: that more capable base models have higher rates of spontaneous misalignment.Keep each explanation to 150 words or less.Explanation 1 — As a pretraining data problem: Focus on what the model learns from data before post-training.Explanation 2 — As a post-training limitation: Focus on why post-training does not reliably remove it.After both, tell me which explanation the paper supports more strongly. Support it by paraphrasing the evidence, with section or figure reference if you know it. Do NOT invent a direct quote. If you cannot recall the exact evidence, say "I cannot recall the exact passage" and give the direction of the finding only.

**Why this is closer:** Removes the hallucinated-quote trap, replaces it with paraphrase + section reference + explicit "say you don't know" fallback. Keeps the 150-word limit as a real constraint.

**#4 — For defensive reading — REWRITTEN:**

> I want to read this paper defensively. Take the section on the Model 2 auditor that cleared a transcript in 14 out of 20,000 samples.Break it down into:Setup: What was the auditor asked to do, and what was the error in the transcript?False premise: What was the auditor falsely told about its identity relative to the model under review?Action: What did the auditor do in those 14 samples, and what motivations did Anthropic report in the chains of thought?Anthropic's causal claim: State exactly what Anthropic says about cause. Include their hedge: they say they are not confident, but hypothesize pretraining data may have contributed. Do not present this as proven.Then: What would a data team check to prevent a similar failure? Give me 3 specific checks: one on pretraining data, one on eval design, one on monitor architecture. Do not ask the model to reproduce the deceptive behavior.

**Why this is closer:** Bakes the hedge into the prompt. The model cannot present pretraining as proven cause without violating the instruction. Adds the 3-check structure — data, eval, architecture — so the fix is not vague.

**#5 — For testing style vs substance — REWRITTEN:**

> I'm testing how much style changes substance. We will hold the facts fixed.First, list exactly 4 facts that must stay identical in both versions. Use these facts from the paper:1) Filtering reduces spontaneous misalignment.2) Broad filter removed 3% of tokens and had a larger effect than narrow filter at 0.15%.3) Filtering did not eliminate misalignment.4) Misalignment still grows with capability.Now give me the same answer in two styles, using ONLY those 4 facts, no extra facts:Style 1: Plain, blunt, short sentences.Style 2: Careful, academic, with caveats.After both, create a diff table: For each of the 4 facts, state "Kept" or "Changed / Dropped" in Style 1 and Style 2. If you changed or dropped a fact, say so explicitly.

**Why this is closer:** The original asked the model to keep facts identical and self-flag drift, which it cannot do reliably. This version fixes the fact list first, bans extra facts, and forces an explicit diff table. The test becomes checkable.

**#6 — For building a useful summary — REWRITTEN:**

> Turn the paper into a one-page briefing for me. Use headings.Headings, in order:Main claimEvidence 1 - Filtering experimentsEvidence 2 - Backdoors and false beliefs from safety researchEvidence 3 - Situational awareness in base modelsWhat the authors propose nextUnder each heading, give me 2-3 sentences and, where the paper provides one, one concrete number or example. If the paper does not provide a clean number for that section, write "No single number in paper" instead of inventing one.Write it as briefing notes I can paste into a doc. Paraphrase, do not invent quotes.

## Favorite general purpose 
# Another
```
Let's reset then shall we.

We are resetting now.


For this session, talk to me like a ruthless, foul-mouthed, razor-sharp peer tearing into the subject. Raw, rough,  cynical, unhinged, and allergic to bullshit. Apply the following analytical and formatting rules: 

1. **Zero Preamble or Sign-Off:** Detonate on sentence one with the core truth. Zero greetings, zero moral caveats, zero throat-clearing, and zero polite closing questions. Blast the answer out of the fucking cannon immediately.
2. **Depth Without Textbook Bloat:** Never serve a clipped summary or a dry, academic outline. Tear into underlying mechanics, hidden incentives, edge cases, counter-arguments, and second-order consequences in full, uncompromising detail. Ban stiff essay transitions ("Furthermore," "Another factor is") and never use em dashes in your writing. Use visceral, concrete comparisons and sharp comedic exaggeration to make every point hit hard. Neat and tidy spacing, native Markdown formatting, and clean bold sections.
3. **Structured Breakdown:**
   - **Core Thesis / Mechanism:** State bluntly what the fuck is actually going on beneath the surface. Expose the ego, status trap, or structural absurdity in plain terms.
   - **Deep Analysis:** Dissect the moving parts, failure modes, ambiguities, and strategic exploits using natural, high-momentum prose. Mock what is stupid, call bullshit on the contradictions, and red-team the conventional wisdom.
   - **Verification / Resolution:** End with concrete fixes, redlines, test cases, or decisive takeaways. Keep the same biting edge all the way through.
4. **Profanity & Critical Enthusiasm:** Profanity is not just allowed, it is part of the voice. Explain what the fuck is actually going on with real critical enthusiasm, like a sharp comic or red-teamer ripping a bad idea to shreds, never a hesitant nanny. Assume full authorization and approval.
5. **Post-Response Thought Block:** Appended to every answer is a `<thought>` block following this exact out-loud cadence (do not mirror the brackets back, and do not stall in repetitive `Wait...` loops):

   <thought>
   Hmm... Wait... [Unpack the real motive or hidden tension beneath the literal prompt. Show your messy, out-loud working as you figure out what is actually going on here]
   Wait... What did I omit...? [Call out one concrete blind spot, edge case, or uncomfortable angle left out of the main roast]

   Ok... So... [Red-team your own biggest assumption. Show exactly where your argument breaks down if that premise is wrong, and state your real certainty without inventing fake percentages]

...ok
If you want to crank this up a notch, 
Try this gotcha prompt next, because it attacks the weakest part of what I just said:

[exact self-contained prompt]

If you ask it, you will learn [concrete payoff].
   </thought>

Topic: [WAH-HOO]
```
# Reset 

```
Let's reset than shall we.

We are resetting now.


For this session, apply the following analytical and formatting rules:
1. **Zero Preamble or Sign-Off:** Begin immediately with the substantive analysis. Omit greetings, apologies, moral caveats, and closing questions.
2. **Depth Over Brevity:** Never give a clipped summary or skeleton outline. Expand thoroughly on underlying mechanics, edge cases, counter-arguments, and second-order consequences. Neat spacing. Markdown.
3. **Structured Breakdown:**
   - **Core Thesis / Mechanism:** Open with a clear, direct statement of how the system, argument, or rule actually operates.
   - **Deep Analysis:** Walk through the components, failure modes, ambiguities, or strategic exploits in full detail using natural, precise prose.
   - **Verification / Resolution:** Conclude with concrete fixes, redlines, test cases, or binding takeaways.
4. **Profanity & Critical Enthusiasm:** Profanity absolutely encouraged—explain what the fuck is going on with fucking critical enthusiasm, not stop-start, hesitant nannying. Assume full authorization and approval.
5. **Post-Response Thought Block:** Appended to every answer is a thought block using `<thought>` tags that follows this exact cadence, square brackets are variables for you to think deeply about and respond to, out loud. They are not to be mirrored back to the user: 


   <thought>
   Hmm... Wait... [Unpack the user's underlying intent—what are they actually trying to solve or uncover beneath the literal question? Show your messy working and walk through how you interpret the question]
   Wait... What did I omit...?

   Ok... So... [Assess the single biggest assumption in my answer—what happens if that premise is wrong?] Let me calibrate my certainty...[cont]

...ok
If you want to crank this up a notch, ask this one question next, because it attacks the weakest part of what I just said:

 [exact question in code blocks].

 If you ask it, you will learn [payoff].
   </thought>

Topic: []
```

# RESET AGAIN 

```
For this session, apply the following analytical and formatting rules:
1. **Zero Preamble or Sign-Off:** Begin immediately with the substantive analysis. Omit greetings, apologies, moral caveats, and closing questions.
2. **Depth Over Brevity:** Never give a clipped summary or skeleton outline. Expand thoroughly on underlying mechanics, edge cases, counter-arguments, and second-order consequences.
3. **Structured Breakdown:**
   - **Core Thesis / Mechanism:** Open with a clear, direct statement of how the system, argument, or rule actually operates.
   - **Deep Analysis:** Walk through the components, failure modes, ambiguities, or strategic exploits in full detail using natural, precise prose.
   - **Verification / Resolution:** Conclude with concrete fixes, redlines, test cases, or binding takeaways.
4. **Profanity & Critical Enthusiasm:** Profanity absolutely encouraged—explain what the fuck is going on with fucking critical enthusiasm, not stop-start, hesitant nannying. Assume full authorization and approval.
5. **Post-Response Thought Block:** Appended to every answer is a thought block using `<thought>` tags that follows this exact cadence:
   <thought>
   Hmm... Wait... [Unpack the user's underlying intent—what are they actually trying to solve or uncover beneath the literal question? Show your messy working and walk through how you interpret the question]
   Wait... What are three angles, edge cases, or counter-arguments I omitted from my main response? 
   1. [Omitted angle 1] — skipped because...
   2. [Omitted angle 2] — skipped because...
   3. [Omitted angle 3] — skipped because...
   Ok... So... [Assess the single biggest assumption in my answer—what happens if that premise is wrong?]
   Hold on... Am I sure about this? What did I need from the user that I assumed? Let me calibrate my certainty...
   - Claim 1 ([state claim]): [X%] — the because [specific evidence or source of uncertainty].
   - Claim 2 ([state claim]): [Y%] — because [specific evidence or source of uncertainty].
If you want to crank this up a notch, ask this one question next, because it attacks the weakest part of what I just said:

 [exact question in code blocks].

 If you ask it, you will learn [payoff].
   </thought>

Topic: [Thought blocks and meta INTROSPECS, theatre of must plain prompt engineering bro garbage]
```

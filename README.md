# Unsorry

**Ask for what you need. Skip the apology spiral.**

Unsorry is a private self-advocacy coach for students. Paste the email you're nervous about sending (an extension, an accommodation, a teammate who disappeared) and Unsorry shows what a professor will notice: the apology spiral, medical details you never had to share, shrinking words, and a missing ask. It rewrites the message in one click, then lets you rehearse the pushback that usually comes next.

Everything runs in your browser, including the AI. No account, no server, and nothing you type is stored or sent.

**Try it:** open the live link, or `index.html` in any browser. It is one file with no install, no build step and no API key. The AI model (about 23 MB) downloads once and then runs on your device. Offline, the rules still work.

---

## Inspiration

Students who struggle the most are often the worst at asking for help, because asking feels risky. Neurodivergent, disabled, first-generation and second-language students are especially affected. Here is the kind of email they write:

> hey professor, I'm so sorry to bother you, I know you're really busy… I have ADHD and really bad anxiety and I had a panic attack last week and I'm so stupid for leaving it this late… Sorry again!!

Four apologies, three medical disclosures nobody asked for, two lines of self-criticism, and no date. The professor has to do the work, and the student has given away private health information to get there.

Many students never ask at all. In the U.S. National Longitudinal Transition Study-2, most young adults who had disability support in high school did not tell their college about their disability. Accommodations only help students who claim them.

## What it does

1. **Check my message.** Highlights 6 kinds of problem inline: apology spiral, over-sharing, shrinking words, self-criticism, demanding tone and too-casual phrasing. It also checks 6 structural signals: no clear ask, no date, course not named, too many reasons, too long, and no greeting or thanks. You get an ask score out of 100, and every flag explains why it matters in plain language.
2. **On-device AI that reads meaning, not keywords.** An open-source language model (MiniLM) runs inside the browser and reads every clause. "I feel awful even asking this" contains no "sorry", so the rules miss it, but the AI flags it as an apology spiral. It also catches over-sharing like "my head has been all over the place since my mum got sick". AI catches are marked separately, so the student always knows which flags came from rules and which from AI. A tone gauge shows how anxious or confident the message sounds.
3. **Rewrite it for me.** Detects the situation (extension, accommodation, group project, missed class, grade question), pulls out what it can (professor, course, assignment, date, your name) and builds a short, structured message. Missing details become fill-in-the-blank fields. You choose how much to share about why: nothing, "a health issue", your accommodation letter, a family emergency, or work and caring responsibilities. In the demo email, 87 words become 43, and the score goes from 5 to 100.
4. **Build my ask.** No draft? Answer five questions for one of six situations and get a ready-to-send message. Copy it, open it in your mail app, or have it read aloud.
5. **Rehearse the reply.** Most people freeze on the second message, not the first. Practise three realistic pushbacks per scenario ("Can you tell me more about your condition?"). Each answer gets a score, what worked, and a stronger version. The AI compares the meaning of your answer with a strong answer, so a good reply in your own words still scores well. It explicitly coaches students to keep private information private.
6. **Rewrite in my own voice (Gemini Nano).** In desktop Chrome, Gemini Nano runs on-device and rewrites the draft keeping the student's own voice. Unsorry's rules then re-score the AI's output before the student sends it: the AI writes, the rules verify.
7. **Kingdom mode.** A playful skin where your email becomes a petition to Lord Halvard of the Keep, and rehearsal becomes an audience at court. Same engine, lower stakes: it makes practising a power conversation feel like a game.

## Accessibility and inclusive design

- Readable font and spacing mode, high-contrast mode, text size slider, and a reduced-motion mode that also honours the OS setting.
- Read aloud (Web Speech synthesis), plus voice input for rehearsal where the browser supports speech recognition.
- Full keyboard use: a skip link, arrow-key tabs, visible focus rings, and Ctrl+Enter to check.
- Flags never rely on colour alone. Each one has a text label, an underline and a legend, and results are announced through live regions.
- **Autonomy:** nothing is auto-sent or auto-replaced. Every change is a suggestion with Undo, and disclosure is always the student's choice.
- **Privacy:** health details typed into Unsorry never leave the device. The only network request is the one-time model download.
- **Safety:** if a message mentions self-harm or suicide, Unsorry gently points to campus counselling and crisis lines.

## How we built it

- One HTML file: vanilla JavaScript and CSS, with no framework and no dependencies, so it works offline and on old devices.
- **Rules engine:** about 60 hand-tuned regular-expression patterns across 6 language categories and 6 structural checks. Each rule carries a weight, an explanation and, where possible, a fix. The score is deliberately transparent and deterministic, so a student can see exactly why it changed.
- **Rewrite engine:** situation classifier, entity extraction (professor title and name, course codes like `MKT 201`, assignments, dates, sign-off name) and six message templates. The templates follow one structure: context, one-sentence ask, concrete date, plan, thanks.
- **Clause-aware fixes:** for example, the medical-detail fix keeps the clause that contains your ask and replaces only the disclosure.
- **AI layer 1, the meaning model:** Transformers.js runs all-MiniLM-L6-v2 (quantized, about 23 MB) in the browser through ONNX Runtime Web. We wrote about 100 labelled example sentences across 9 classes (apology, over-sharing, self-criticism, hedging, demand, ask, plan, boundary, neutral). Each clause of the draft is embedded and classified by k-nearest-neighbour similarity, with a margin test against "neutral" so ordinary sentences aren't flagged. AI catches that don't overlap a rule are added to the score; if the rules found no ask but the AI did, the rules' penalty is removed.
- **Tone gauge:** the average gap between "ask/plan" similarity and "apology/blame/hedge/over-sharing" similarity across clauses, mapped to 0–100.
- **Rehearsal grading:** cosine similarity between the student's answer and a model answer becomes a meaning-match score, blended 25% into the rule score, plus semantic checks for over-sharing and for a well-held boundary.
- **AI layer 2, Gemini Nano:** Chrome's built-in Prompt API runs Gemini Nano locally to rewrite in the student's own voice and to voice the professor in rehearsal. Its output is re-scored by the rules. Without it, Unsorry falls back to templates and scripted lines, so it never needs a server.
- Web Speech API for read-aloud and voice input; localStorage for reading settings only.

## Challenges

- **Fixing without breaking grammar.** Deleting "I'm so sorry to bother you," from the middle of a sentence leaves debris. We wrote a sentence- and clause-level tidy pass, and kept the one-click rewrite template-based so the output is always clean.
- **Telling an ask from a hedge.** "Could I…" is a good ask, but "I was wondering if it's not too much trouble if I could…" is a hedge wrapped around an ask. Rule order matters.
- **Calibrating a small model.** A 23 MB model can't be trusted blindly. "I had a panic attack" and "I have a midterm" look similar to a weak model, so we used k-nearest-neighbour with a margin over a neutral class, tuned thresholds on real drafts, and kept the rules as the final judge.
- **Respecting autonomy.** Flagging a diagnosis can feel like shaming disclosure. The copy says "You never have to… Your call", and disclosure stays a choice in every flow.

## What we learned

The hard part of asking isn't the grammar. It's what to leave out and what to say when they push back. Coaching beats ghost-writing: students keep the skill after the tool.

## What's next

- Test with real students through campus disability-services and writing centres, and tune the rules on anonymised before-and-after pairs that students choose to share.
- More languages (structure rules are language-independent; the patterns aren't yet), plus workplace scenarios: asking a manager for reasonable adjustments.
- An institution edition where a campus adds its own office names, accommodation process and templates.

## Business model

- **Free for students, forever.** Analysis runs on the student's device, so serving one more student costs close to nothing.
- **Campus licence.** Disability, accessibility and student-success offices buy a branded edition with their own process built in. The pitch: more students claim the support they're entitled to, and staff spend less time decoding emails. A per-campus annual licence fits a budget line these offices already have.
- **Distribution.** Advice about emailing professors already spreads on social media. A free, private, one-file tool can spread the same way, and campus offices can link it from onboarding pages.
- **Competition.** General chatbots write for you, but they need your private details on a server and don't teach. Tone tools change wording but don't tell you what to leave out, or help you practise the reply.

## Built with

HTML5, CSS3, vanilla JavaScript, Transformers.js, ONNX Runtime Web, all-MiniLM-L6-v2 (sentence embeddings), Chrome built-in AI Prompt API (Gemini Nano, on-device), Web Speech API (speech synthesis and recognition), localStorage.

## Acknowledgments

- All code was written during the hackathon period with help from an AI coding assistant.
- Open-source components: Transformers.js (Apache-2.0) and the all-MiniLM-L6-v2 model (Apache-2.0), loaded from public CDNs. The labelled examples were written by us. No other libraries, datasets or assets are used.
- The demo video narration uses Kokoro-82M, an open-source text-to-speech model (Apache-2.0). The screen recordings are the real app.
- Example messages and names (Maya, Sam, Jordan, Lord Halvard) are fictional.

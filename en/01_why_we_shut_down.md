# 1. Why we shut down ippocrate.ai

Some decisions ripen for months and are then made in a few hours. The one to shut down ippocrate.ai was like that:
eight months of work, and in the end one day in late November was enough.

To understand what happened that day, though, we need to take a step back and explain what IP was, and who it had been
designed for.

## A library for the doctor

Let's put ourselves in the shoes of a GP (general practitioner). There's a patient in front of them, a few minutes, and
a doubt. Can I prescribe them this drug at the national health service's expense? Is it safe with what they're
already taking? At what dose?

The answers exist, and they are written down. They are written by AIFA, the Italian Medicines Agency. For every medicine
there is a document called the SmPC, Summary of Product Characteristics: a sort of identity card of the drug, written
for the doctor, with the doses, the contraindications, the interactions. Then there are the reimbursement classes, which
say who pays, and the AIFA Notes, small sets of rules that fix the conditions under which the state pays for a drug.

The trouble is that all of this is scattered across thousands of pages, and it keeps changing. A medicine goes off the
market, a Note is rewritten, a price is updated.

ippocrate.ai, IP to its friends, was born for this: to gather those documents, keep them up to date and answer the
doctor's questions in natural language, citing the source every time. Inside there was an AI model, Google's Gemini,
but kept on a leash: it had to report what the documents say, not add anything of its own. It's a detail to keep in
mind, because at the end of this story that very leash will be what decides.

I worked on it in the evenings and at night, for eight months, starting in mid-March. In unusual company: two AIs, two
Claudes, one that designed with me in a chat and the other that got its hands on the code and the server. But that's a
story that deserves a chapter of its own.

And in those eight months we did build something concrete. A public showcase with a page for every authorized medicine.
A page that tracked drug shortages by comparing AIFA's lists week by week. A newsletter for doctors. A natural-language
consultation that cited the source of every sentence. And, inside the consultation, a search for studies on PubMed done
on the spot, with one line in Italian for each article. By the end there were almost three thousand saved changes, half
to the code and half to the documents, and more than five hundred decisions written down in black and white.

## Three days in November

The end begins on a Saturday.

For some time the doubts had been getting insistent. The product was there, the public showcase had been open for a
month, but the doctors weren't coming. And all around us the competition was racing: companies with many more people and
far more resources were already offering doctors similar tools, some of them free.

That Saturday I had shared with the chat an article I had read on Substack. In it, Luca Cazzaniga described a scene from
a few months earlier: Andrej Karpathy, one of the founders of OpenAI, had explained on stage that a single request had
been enough for Gemini, a general-purpose AI, to do the work of an app that he himself had built. And he had concluded,
without mincing words, that that app shouldn't have existed. Shortly after, writing to the chat, I asked myself:
"Under what conditions can an artisanal ice cream cart succeed against an ice cream multinational?"

That same day I wanted to run a check anyway. There is a collection of questions on Italian SmPCs, PharmaQA.IT,
published this year to put systems like ours to the test. Without bringing AI into it, we checked a simple thing: when
IP got a question about a drug, did the text it retrieved contain the right answer? It did, nine times out of
ten, and almost never by chance. The library, in short, was in order: the right books were on the right shelves. It was
a real success, and we had earned it.

On Sunday I opened the chat with a title that already said a lot: "Scattered thoughts before 'throwing it all away.'" IP
looked to me like a cathedral in the desert: grand, and empty. At the end of that conversation I made a cautious
decision: IP would stay on at a minimum until the end of February, with no new features, and at the end of February we
would count. At least thirty doctors signed up, and at least ten who came back regularly; otherwise, we shut it down.

It was an honest question: will the doctors come? But it left another one open, a more uncomfortable one. And when they
do come, what will they find?

On Tuesday, I asked that question.

## The Tuesday question

I opened the chat like this: "Does Claude or ChatGPT with a basic subscription do better than IP? I think so." And with
the thought that Saturday's article had left me, translated for IP, which, looking back, could have guided the whole
project from day one: "if it's something a general-purpose AI already does now or will soon, there's no point in
trying."

It was a hypothesis, not a verdict. And in this project, hypotheses got tested.

## The sealed envelope

The chat proposed a simple experiment: ten hard questions, asked the same way of IP and of a general-purpose AI.

Five were regulatory questions, IP's bread and butter: who pays for a drug, under what conditions, how much it costs.
These were exactly the things that a system built on AIFA's lists should know better than anyone, picked from the year's
changes: a very well-known painkiller that patients now had to pay for themselves, a Note on gastroprotective drugs rewritten
from scratch, a diabetes drug going off the market and giving way to a version with a different dose, a rule on
anticoagulants simplified in June. The fifth asked how much someone who wants the brand-name drug rather than the
generic pays out of pocket.

The other five were clinical questions, the kind that come up in a doctor's office: a diabetes drug in a patient whose
kidneys are working at less than half capacity, an anticoagulant in an elderly person who needs an antibiotic, an
anti-inflammatory in pregnancy, an antibiotic for cystitis, two drugs that become dangerous together.

The chat also wrote the answer key, checking it against AIFA's documents. For each question it said what an answer
needs in order to be right and which error makes it wrong: not just any inaccuracy, but a serious error, the kind that
can lead to a wrong prescription.

And then came the part I consider the most important: the decision rule, written before seeing a single answer. It works
like a sealed envelope before the match. If you write your prediction after the final whistle, it's no longer a
prediction. The rule said that, to deserve to exist, IP had to beat the best general-purpose AI on the regulatory
questions by at least two right answers, and without getting more wrong than it did. A gap of a single answer out of
five can be chance, and chance doesn't justify months of work.

I asked the questions myself, one by one, in the ChatGPT and IP apps. A couple of hours later I had twenty answers in
front of me.

## The score, and what it didn't say

The score was clear-cut. On the regulatory questions ChatGPT, with a plain free account, did better than IP almost
across the board; the sealed envelope had already spoken.

It wasn't a lab experiment, and it didn't claim to be: a single run per question, ChatGPT in its free version, scores
proposed by the same chat that had written the key. But it was enough to decide. The margin was wide, and the rule was
in the envelope before the match began.

IP had also stumbled on two pieces of data: a painkiller it still listed as paid by the state, and a Note on
gastroprotective drugs that it didn't know about. Data errors, the kind that, I'm convinced, we would have fixed in a
few hours of work. And in any case, even after fixing them all, IP would at best have tied.

But it wasn't our mistakes that made me give up. It was reading ChatGPT's answers, one after another.

## A colleague, not an archive

IP's answers were what we had wanted them to be: the right passages from the SmPC, reported word for word, each with its
source. IP behaved like a meticulous librarian, who hands you the right book open to the right page. And at this it was
good. On the diabetes drug it reported the entire table of doses by kidney function; on the anti-inflammatory in
pregnancy, the complete paragraph of the SmPC, trimester by trimester. On both, the key gave full marks to IP, and not
to ChatGPT. On the diabetes drug going off the market, IP found the withdrawal date, which ChatGPT didn't see. And it
cited the source almost every time, as often as its rival.

But on the diabetes drug IP added, honestly, a sentence I find striking to reread today: "The
patient value written in the question was not used to choose the passages."

ChatGPT, by contrast, answered like an experienced colleague.

To the same question it said that yes, you can start, with caution. It indicated what dose to start from and how high to
go, how often to recheck the kidneys, and suggested also considering another type of drug that protects them. Then it
asked for two more pieces of information about the patient, to refine the choice.

On the pregnant woman with back pain, it advised against the anti-inflammatory and proposed an alternative and a few
drug-free remedies. And it did something no one had asked it to do: before blaming the back, it suggested ruling out
threatened preterm labor or a kidney infection.

Then there was the eighty-two-year-old patient: under sixty kilos, on an anticoagulant, apixaban, and down with
pneumonia, for which the doctor would like to prescribe an antibiotic. Question: how should I handle the anticoagulant?

IP answered well on the antibiotic: according to the SmPC there is no need to change the dose. But it didn't see the
elephant in the room. ChatGPT did. It lined up the three criteria the SmPC uses to decide the dose, compared them with
that patient's age, weight and test results, and concluded that the dose should be halved, antibiotic or not: that
patient was taking twice the proper dose. Then it estimated on its own how well the patient's kidneys were working, and
asked whether the patient was a man or a woman, and what other drugs they were taking.

Finally, on the two drugs that become dangerous together, it explained the reason for the risk, said how to reduce the
dose if the combination is essential, but only in agreement with the specialist, and closed with three questions for the
doctor, each with its possible answers ready to pick from.

Where faithfulness to the document counted, IP was up to the task. The problem is that the doctor isn't asking only for
the document. And if I were a doctor, I know which of the two answers I would want in front of me.

## The fence

Let's line up the things ChatGPT did and IP didn't. Starting from that dose. Ruling out preterm labor. Halving that
patient's anticoagulant. They all have one trait in common: they take the data of a specific patient and draw a
conclusion. That is exactly the step IP had been built never to take.

The limit, at least as I see it, wasn't technical. It was legal.

To understand why, an example helps. A medical encyclopedia can write that, above eighty years of age and below sixty
kilos, the dose of a drug is halved. It remains an encyclopedia. But if a piece of software writes "for this patient
the right dose is half," it has taken one more step: it isn't reporting, it's concluding. And whoever draws conclusions
about the individual patient takes part in the clinical decision.

Under European law, at least as we read it, the purpose declared by whoever manufactures the software counts for a lot.
A program that presents itself as a tool for doctors and takes that step becomes a medical device. For those who love
details: it's Rule 11 of the EU Medical Device Regulation (MDR), and the class would be at least IIa, the one that
requires an examination by a notified body and surveillance that lasts as long as the product stays on the market. A
general-purpose artificial intelligence that writes the same sentence doesn't declare that purpose.

So the same sentence weighs differently depending on who says it. IP could quickly learn to find the right Note. To get
to saying "for this patient, this is what I would do," however, it would have had to become a medical device. And a
certification like that isn't a one-time thing: it's a load you carry forever, too heavy for a one-person business.

I say this without the comfort of a legal opinion: we had put it off until IP was earning enough to pay for it, and
that day never came. What the law asks of people who make software, and what it costs to find out, is the subject of
chapter 7.

That day, after reading the scores, I told the chat in my own words: bringing IP up to ChatGPT's level would have
exposed us legally. A few minutes later I wrote two words: "Ok spegniamo" ("OK, let's shut it down").

## The library and the colleague

Remember Saturday's check? It said the library was in order. Tuesday showed that a library, however orderly, isn't
enough for the doctor: what the doctor needs is a colleague who has read the book, who knows which rules changed
yesterday and who looks at the patient in front of them.

Our librarian could become more up to date. A colleague, given the way we had built it and the way we read the law, it
could not become.

Still, there is a success even in this ending, and not a small one: we knew how to stop. A rule written beforehand let
us close eight months of work in one day, without dragging along for more months a product that couldn't win.

## What gets shut down

That same evening we took the drug pages and the shortages page offline. On November 26, ippocrate.ai closed to the
public: in place of the site there is a page pointing to AIFA's sources. The data stopped that day; the server, for now,
stays on as a lab. One rule held to the end: whatever stays online must stay true, for as long as it stays online.

## "But didn't you know that eight months ago?"

It's the question I asked myself too, and that readers will ask. The honest answer is no. And not because I hadn't
thought about it.

Let's go back one year. At that time I had tried using ChatGPT to develop software, and for me it was more effort than
help: I switched to Claude. The tools that let me build IP almost by myself, in the evenings, are very young. The models
that changed things for me arrived in 2024; Claude Code, the assistant that works directly on the code, has been
available to everyone for a little over a year and a half. In a field this young, eight months are a geological era.

And in these eight months the ground moved under our feet, from two sides.

The first side is the general-purpose AIs. For months our argument was simple: general-purpose chatbots don't see the
Italian documents, IP does. But in the November test ChatGPT, on the free account, cited the Official Gazette, AIFA's
answers on the new Note published in June, the list of reference prices: it went and read them on its own, on the web,
while it was answering. And in August OpenAI had opened up to non-paying users, with no message limits, a model from the
generation that had just come out.

The second side is the market. In July a foreign app, already very widespread among Italian doctors, added its own AI on
drugs, with a sales pitch almost identical to ours: answers based on the Italian documents, which general-purpose
chatbots don't see.

So no: in March I didn't know, and I couldn't have known. Maybe in March the Tuesday test would have had a different
outcome; we'll never know. But for exactly this reason the lesson isn't "we should have figured it out earlier." It's
another, more useful one: in a field moving this fast, a test like that isn't something you do just once. You do it on
day one, and you do it again every time a general-purpose AI changes model. It costs a few hours. We'll come back to
this in the last chapter.

## For builders

If you're building something with AI, here's what I would take home from this chapter.

- **Write the rule before looking at the results.** Deciding in advance what will make you stop is what allowed us to
  close eight months of work in one day, with no regrets and no endless discussions.
- **Measure your material with an external test.** The check on a published benchmark told us the library was in order,
  and moved the question to the right place: not "does it work?" but "is it more useful than the free alternative?"
- **Be wary of advantages made of public data.** If your value is reading documents that anyone can read, sooner or
  later a general-purpose AI will read them on its own, and for free. Data that only you have is a different case.
- **Knowing where the fence is isn't enough.** We had studied our legal boundary. Also ask yourselves whether the value
  the customer is looking for lies inside that boundary or outside it. In our case it lay outside.
- **Run the test against the general-purpose AI again at every model change.** It costs a few hours, and it tells you in
  time whether the ground has moved.

---

### Box — The general-purpose AI test, so you can run it again

*For the technical reader who wants to run the test again on their own product, with our numbers as an example.*

1. **Ten hard questions**, half on your own ground (for us: reimbursement, AIFA Notes, shortages, prices) and half on
   the borderline ground (for us: clinical questions about the individual patient).
2. **A key written beforehand**, saying for each question what makes the answer right and which error makes it wrong.
3. **A decision rule in an envelope.** Ours: IP goes on only if it beats the best general-purpose AI by at least 2 right
   answers on its own ground, with no more serious errors than it across the 10.
4. **The apps, not the APIs**: the questions are asked the way the customer would ask them, each in a new chat.
5. **Run it again at every model change.**

Our results, November 24, 2026:

| | Right | Incomplete | Wrong |
|---|---|---|---|
| IP, 5 regulatory | 0 | 3 | 2 |
| ChatGPT (free account), 5 regulatory | 4 | 1 | 0 |
| IP, all 10 | 3 | 4 | 3 |
| ChatGPT, all 10 | 7 | 3 | 0 |

- **Limitations, for those who want to know them**: a single run per question; ChatGPT on the free account, which since
  August 6, 2026 has used GPT-5.6 Luna, the smallest model in the GPT-5.6 family (OpenAI announcement); Claude not
  tested; scores proposed by the chat that had written the key, not rechecked one by one; the key was not changed after
  reading the answers. ChatGPT's additions beyond the key were not verified.
- **Apixaban**: with at least two criteria among age ≥ 80 years, weight ≤ 60 kg and creatinine ≥ 1.5 mg/dl, the SmPC
  indicates 2.5 mg twice a day; the patient in the question (82 years old, 58 kg, creatinine 1.2 mg/dl) was taking 5 mg
  twice a day.
- **PharmaQA.IT check**, without AI: on the questions with an answer of at least 4 words, present word for word in the
  benchmark's SmPC, the answer appeared in the text served by IP 179 times out of 194; in the text of another drug,
  5 times. The benchmark: K. Zeinalipour, A. Zugarini, A. Zanollo, L. Rigutini, "PharmaQA.IT: an Italian dataset for
  Q&A in the pharmaceutical domain," proceedings of EACL 2026, Industry Track
  (aclanthology.org/2026.eacl-industry.70): 861 question-answer pairs drawn from AIFA's SmPCs, controlled-access
  dataset.
- **Regulation**: Regulation (EU) 2017/745 on medical devices, Annex VIII, Rule 11.
- **The thought and its source**: Andrej Karpathy at Sequoia AI Ascent, April 20, 2026, on his app MenuGen: "That
  app shouldn't exist"; picked up by Luca Cazzaniga, "285 billion evaporated in 48 hours, here's why building an app is
  already an old idea!", Substack, May 14, 2026.
- **Tool dates**: Claude 3 family, March 4, 2024; Claude Code available to everyone since May 22, 2025; GPT-5.6
  available since July 9, 2026, Luna for free accounts since August 6, 2026, with web search.

---

*Written together with Claude. The choices, and the responsibility for what is written here, are mine.*

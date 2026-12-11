# I shut down my product after eight months. Here's why, and what I learned

On November 24 I shut down ippocrate.ai, the product I had been working on for eight months.

It wasn't a bug that stopped it, or a lack of money: all in all it had cost less than two thousand euros. What stopped
it was a test of a few hours against a general-purpose AI, used with a free account, and a decision rule that had been
written before looking at the results.

This series tells how I got there. I'm writing it for people who build software with AI, especially alone or nearly so:
so that they can avoid my mistakes and reuse, if they need them, the things that worked. Because there were some of
those too.

It's also the story of an idea that today seems within reach: that a single person, with an AI, can take a product from
idea to launch. It can be done, I found out, on one condition: that the decisions remain that person's, and that the AI
works inside a net of checks and alongside people who know what it doesn't. We had the AI and the checks. We had put
off getting a lawyer's opinion, and the doctors didn't come: that is exactly where IP stopped.

## A library for the GP

ippocrate.ai, IP to its friends, was an assistant for Italian GPs (general practitioners). It answered their questions
about drugs, in plain language, citing the source of every sentence: the official documents of AIFA, the Italian
Medicines Agency (the drug sheet written for the doctor, who pays, under what conditions, which medicines are in
shortage), the Italian guidelines and the scientific studies on PubMed.

Inside there was an AI model, but kept on a leash: it had to report what the documents say, not add anything of its own.

I worked on it in the evenings and at night, starting in mid-March, in unusual company: two AIs. One Claude designed
with me in a chat; another, Claude Code, got its hands on the code and the server. I decided. By the end there were
almost three thousand saved changes, half to the code and half to the documents, and more than five hundred decisions
written down in black and white.

This series, too, I wrote together with Claude: I chose what to tell, wrote some parts and approved every version;
Claude read the project's sources and wrote the drafts.

## The sealed envelope

In late November I asked myself an uncomfortable question: does a general-purpose AI, the kind everyone has on their
phone, do better than my product?

To answer it we prepared ten hard questions, half on our own ground and half clinical, with a key of the right answers.
And, before seeing a single answer, we wrote the decision rule: to deserve to exist, IP had to beat the general-purpose
AI on its own ground by a clear margin. It works like a sealed envelope before the match. If you write your prediction
after the final whistle, it's no longer a prediction.

ChatGPT did better almost across the board. But what made me give up wasn't IP's mistakes: they were data errors, the
kind you fix in a few hours. It was reading its rival's answers. IP answered like a meticulous librarian, who hands
you the right book open to the right page. ChatGPT answered like a colleague: it looked at the patient described in the
question and drew a conclusion about that patient.

And that is exactly where our fence ran. Under European law, at least as we read it, software that presents itself as a
tool for doctors and draws conclusions about the individual patient becomes a medical device, with a certification that
isn't a one-time thing: it's a load you carry forever. Too much, for a one-person business. A general-purpose AI, which
doesn't declare that purpose, can write the same sentence.

After reading the scores, I wrote two words: "Ok spegniamo" ("OK, let's shut it down").

## If you're in a hurry: three lessons in three lines

1. **Before the code, look at the fence.** Knowing where the legal boundary runs isn't enough: ask yourselves whether
   the value the customer is looking for lies inside it or outside. We understood this in the eighth month; it could
   have been understood in the first.
2. **Run the general-purpose AI test on day one, and run it again with every new model.** It costs a few hours. In a
   field moving this fast, eight months are a geological era.
3. **Start building your audience in the first month, not the eighth.** It's the most fixable of the three mistakes,
   but it is a mistake.

## What you'll find in the series

Ten chapters, one per article.

1. **Why we shut down ippocrate.ai**: the test against the general-purpose AI, in full, and how to run it on your own
   product.
2. **A one-person company and two Claudes**: the method, a chat that designs, Claude Code that executes and a person
   who decides, with a decision log in which an entry, once written, is never touched again.
3. **From PDFs to answers**: how nine thousand official documents become an answer, and how you measure whether it's
   right.
4. **Invented citations**: why a model that invents a source can only be stopped by a check in the code.
5. **Report, don't interpret**: the boundary between a reference work and a medical device, and how we built to stay
   on this side of it.
6. **The regulatory asymmetry**: the same sentence weighing differently depending on who writes it.
7. **What the law asks of people who make software, today**: data protection, rules on AI, medical devices, liability
   for damages; the documents we wrote in-house and how much a lawyer's opinion would have cost.
8. **What it costs**: the real bill, item by item, from the invoices. The smallest item was the model that answered
   the doctors.
9. **First the product, then the doctors**: the channel to customers, sought too late.
10. **What I would do again, and what we leave behind**: the three questions to ask before the first line of code, and
    the tools we are publishing.

## Where to read it all

The full study is in a public repository on GitHub, [github.com/Zaky63/ippocrate-ai-postmortem](https://github.com/Zaky63/ippocrate-ai-postmortem),
with the tools the method produced: the generator of the decision indexes, the scripts that make commits in the right
order, the instructions for Claude Code on how to write a decision, and the bridge that lets the chat hand a job to
Claude Code on the computer and follow its outcome. The text can be reused with attribution; the code can be used
freely.

A product that has been shut down can still teach something, if what remains of it is available to everyone. See you in
the first chapter.

---

*Written together with Claude. The choices, and the responsibility for what is written here, are mine.*

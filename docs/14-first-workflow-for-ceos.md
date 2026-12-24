# 14 — What a CEO learns from running agents on their own mail and meetings — our lessons

One owner, a few agents with access to the calendar, the meeting transcripts and the mailbox, and
one rule: the agents prepare, the owner sends. Below are seven lessons from things that went wrong
in that setup, anonymised, and what we changed. Each lesson ends with one sentence you
can copy into your own agent's instructions; all seven are collected in
[templates/first-workflow-checklist.md](../templates/first-workflow-checklist.md).

## 1 · The agent drafts, you send — so a draft must be sendable as it is

**What we run.** Every email an agent prepares for the owner is a draft in the owner's own
mailbox, not a file somewhere. The owner opens it on any device, checks it and presses "Send";
no agent sends on its own. Once sent, the same message sits in sent mail, so
whether it went out is never a separate question.

**What went wrong.** A reply went out with an unfinished placeholder still in the text. The highlighted placeholder was overlooked. A placeholder is a task that exists only in the
head of whoever wrote the draft.

**What we changed.** Links and facts are fetched before the draft is written. If that is not
possible, the sentence is left out and the missing piece becomes a separate step — for a meeting
link, a calendar invitation that sends itself.

> **The rule you can copy:** Never put a placeholder in a draft: get the link or fact first, or leave the sentence out and tell me what is missing.

## 2 · Only promises you actually made

**What went wrong.** A draft for a meeting contained an unbacked promise: under "what I will
deliver by the next meeting" it listed something the owner had never promised. The other points
in the list had a source; this one did not. A promise in a sent email is a
commitment to third parties: the owner would have had to keep it or take it back. Facts get
checked; nobody checks promises unless the agent does.

**What we changed.** Every "I will deliver / take over / provide" in a draft carries its source —
an email, a transcript, a written goal. Without one, it is phrased as a proposal or left out, and
the sign-off note asks about it explicitly.

> **The rule you can copy:** A promise in my name needs a source where I made it; without one, write it as a proposal or leave it out, and ask me.

## 3 · The calendar decides who was invited — not the transcript, not a first name

**What went wrong.** A follow-up draft was written without checking who had attended, and
reported a participant's own conversation back to them. Meeting records also contained incorrect
participant assignments.

**Another case.** The transcription app writes a bare first name as a full name it has seen
elsewhere. A first name was linked to the wrong known person; it was caught during the capture
and not taken over.

**What we changed.** The participant list is now a step that does not continue without an answer.
The calendar is authoritative for who was invited; the app's list is a quick hint. Who actually took
part is checked against the meeting itself: more voices in the recording than invitees means the
list is incomplete, and a silent invitee may still have listened — so "invited" is never written
as "attended". Every capture starts with this
block, and an empty field is not allowed:

```text
Meeting:     <subject from the calendar>
Time:        <local time> (calendar time in UTC: <…>Z — calendars store UTC)
Organiser:   <name> <address>
Attendees:   <name> <address>  [response]
Source:      calendar (<date>)
Transcript:  <id>
```

No calendar entry: the block says "no calendar entry found — participant list unconfirmed". People
who were there get "on what we discussed …", never a report of their own meeting. Names are not
derived from an email address, and the calendar's display name is no proof of spelling. A name the
app linked is trusted only if the person fits the call's context.

> **The rule you can copy:** Take the list of invitees from my calendar, not from the note-taker or a first name; mark attendance as unconfirmed unless the meeting itself shows it; write "participant list unconfirmed" when there is no entry, and never report a meeting back to someone who was in it.

## 4 · One contact, two matters, two checks

**What went wrong.** One contact was active in two separate matters. A tick in one was read as
done in both; a reply in the other stayed open for days.

**What we changed.** A contact in two matters gets a separate next action per matter. After a call,
the mailbox is searched by the company's domain, not only the person — replies often come from
someone else at the company.

> **The rule you can copy:** When a contact appears in more than one matter, check each matter separately for an open reply, and search my mailbox by their company's domain, not only by their name.

## 5 · Measure, do not estimate: dates, times, "not found"

**What went wrong.** A date was accepted without looking at the calendar of that day; it collided
with travel. The collision surfaced only when the calendar block was created and cost a
correction message with a new proposal. A withdrawn acceptance looks worse than a question.

**Another case.** A log of a live run, meant to be shown with times, carried
estimated times and, once, a UTC time shown as local time. The real times were shorter.

**A third case.** The agent called a document unreachable: its listing had been cut off, and the
folder came alphabetically right after the last entry shown.

**What we changed.** Before accepting a date: the whole day in the calendar, including all-day
blockers and the local time zone of the place. Times come from the clock at the moment of writing
or from a file or system timestamp; UTC is converted and labelled. Before "does not exist": search
again without a limit, or filter instead of truncating.

> **The rule you can copy:** Before you accept a date, state a time or say something cannot be found, check it: read my whole day in the calendar, take times from the clock or a timestamp, and search without a limit.

## 6 · Sessions end, knowledge does not

**What we run.** A thread of work outlives any single agent session. When its working memory is
nearly full, the agent starts nothing new: it updates the notes, writes the thread's state file
and ends with exactly one copy-ready start prompt. The prompt is a copy of a section at the top of the state file, and it points to files instead of
copying them.

**What went wrong.** Before this, the checkpoint saved the state, but a start prompt appeared
only on one machine and in a file the owner never saw. At every context limit the owner
typed the same request for a new start prompt by hand.

**What we changed.** Now every interactive session on every machine ends its checkpoint with the
block; the agent fills in only the next step. The cleaned form:

```text
Thread <thread> (one line of work): pull first (fetch the latest shared notes), then read <assignment> (goal, tasks, rules) and <state file> (where we are).
Next step: <next step>.
Thread rules: <the thread's own rules, verbatim>
Human gates (sending, money, deleting) stay with the owner.
Stop when the goal is reached.
```

Mechanics: [03](03-memory-layers.md#the-context-checkpoint-sessions-end-knowledge-does-not).

> **The rule you can copy:** When your working memory is nearly full, start nothing new: update the notes and the thread's state file, and end with one start prompt that names the assignment and state file, says "pull first", gives the next step and stops at the goal.

## 7 · Instructions age — two sentences

**What we run.** Our agents' instruction files carry the two sentences below.
The owner's gates and decisions apply whatever the agent observes. An agent that runs unattended
cannot ask; for it, "ask" means leave the change alone and report it.

**What went wrong.** An automated night run wrote into a shared note and then hung. Later another
session committed its own section into the same note. The night
run's rule — on failure, restore the backup copy — would have deleted that section. Since then
only one's own lines are taken back, never the whole file.

**What we do not know.** The trigger was not an incident of ours but two **research papers by
others** (preprints, not yet peer-reviewed); we checked both against the full text. **Not measured
in our setup** — read the numbers as a hint, not a promise:

| Study | Without the sentence | With the sentence | Limits |
|---|---|---|---|
| arXiv 2610.30571 (sentence 1) | 4.2 % of decisions followed the code, 90.1 % the outdated file | 91.4 % followed the code | 40 synthetic Python projects, 320 runs, two agent tools, no follow-up questions |
| arXiv 2612.05904 (sentence 2) | 96 % of other people's changes reverted | 27 % (interval 5–53) | 1,080 single-turn runs, three notebooks, only 7 earlier requests, effect varies by model |

> **The rule you can copy:** When instructions and what is actually in place disagree, follow what is in place and name every contradiction; never silently undo a change someone else made that nobody confirmed or withdrew — ask, and change only your own lines.

## Where to go next

[03 — Memory layers](03-memory-layers.md) for the checkpoint and state files ·
[08 — Quality gates](08-quality-gates.md) for fact-gates on outbound messages ·
[13 — AI-native organisation](13-ai-native-organisation.md) for gates at the action.
